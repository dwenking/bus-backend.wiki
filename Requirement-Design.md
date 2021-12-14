# 需求选择与实现

<br>

## 需求选择

<br>

| 需求编号       | 分数    | 达成情况 |
| -------------- | :------ | -------- |
| 1 线路基本信息 | **1**   | **1**    |
| 2 线路站点信息 | **2**   | **2**    |
| 3 站点停靠线路 | **2**   | **2**    |
| 4 起止沿线站点 | **3**   | **3**    |
| 5 最短路径     | **2-6** | **6**    |
| 6 直达路线判断 | **2**   | **2**    |
| 7 线路班次信息 | **2**   | **2**    |
| 8 站点某时线路 | **2**   | **2**    |
| 9 站点某时某线 | **2**   | **2**    |
| 10 统计停靠路线 | **2** | **2** |
| 11 统计站点数量 | **2+2** | **4** |
| 12 统计路线类型 | **2** | **2** |
| 13 查询重复站点 | **2** | **2** |
| 14 查询线路换乘 | **2-4** | **4** |
| 15 统计站台连接 | **2** | **2** |
| 16 统计路线站点 | **2** | **2** |
| 17 统计运行时间 | **2** | **2** |
| 18 计算重复系数 | **4** | **4** |
| 19 线路创建 | **2-4** | **4** |
| 20 线路删除更新 | **2+2** | **4** |
| 总分数|**54**|**54**|

<br>

## 需求实现

<br>

**实体类：**

`vLines`：

```java
@Node(labels = {"vLines"})
public class Line implements Serializable, Comparable {
    @Property(name = "name")
    private String name;

    @Property(name = "directional")
    private Boolean directional;

    @Property(name = "interval")
    private Integer interval;

    @Property(name = "kilometer")
    private Double kilometer;

    @Property(name = "lineNumber")
    private String lineNumber;

    @Property(name = "onewayTime")
    private Integer onewayTime;

    @Property(name = "type")
    private String type;
```



`vStations`：

```java
@Node(labels = {"vStations"})
public class Station implements Serializable {
    @Property(name = "name")
    private String name;

    @Property(name = "englishname")
    private String englishname;

    @Property(name = "type")
    private String type; // Station类型，有bus，train，metro，normal四种

    @Property(name = "myId")
    private String myId; // 真实使用的id
}
```



`Timetable`：

```java
@Document(collection = "timetable")
public class Timetable {
    private String routeName;
    private String passTime;
    private String stationName;
    private String stationID;

    // 当给定时间时，显示还有几分钟到达站点
    private int minutes;
}
```

<br>

### 1.查询某条线路的基本信息

<br>

* **实现思路：** 本需求数据来源于`lines.json`，且我们将`lines.json`中的数据已经存入了`vLines`节点。因此只需要对`vLines`进行查询即可。

* **实现过程：**

首先对输入的数据进行处理，使其符合`vLine`中格式：

```java
if (routeName == null || routeName.equals("")) {
    return null;
}

String regex = "^[a-z0-9A-Z]+$";
if (routeName.endsWith("上行") || routeName.endsWith("下行")) {
    routeName = routeName.substring(0, routeName.length() - 2);
} else if (routeName.matches(regex)) {
    routeName += "路";
}

String routename1 = routeName + "上行";
String routename2 = routeName + "下行";

Line line1 = lineRepository.findLineByPerciseName(routename1);
Line line2 = lineRepository.findLineByPerciseName(routename2);
Line line = lineRepository.findLineByPerciseName(routeName);
```

之后编写`cypher`语句：

```cypher
@Query("MATCH (c:vLines) WHERE $name = c.name RETURN c")
```

<br>

### 2.查询某条线路方向的全部站点信息

<br>

* **需求内容：** 查询某条线路方向的全部站点信息（站点为链状结构，需要有顺序性）。

* **实现思路：** 本需求的难点是需要返回有顺序的结构，因此必须要通过始发站和终点站进行查询。

为此我们设计了一个类，用于封装整条线路的站点信息：

```java
public class StationLine implements Comparable {
    private String name;
    private Boolean directional;
    private List<Station> stations;
    private Integer time;
}
```

首先找到始发站和终点站（仅贴出关键实现代码）：

```java
// 找到begin的node
String cypher = String.format("MATCH (n:vStations)-[r]-(m:vLines) WHERE type(r)='begin' AND m.name='%s' RETURN n", routeName);
Result result = session.run(cypher);


// 找到end的node
cypher = String.format("MATCH (n:vStations)-[r]-(m:vLines) WHERE type(r)='end' AND m.name='%s' RETURN n", routeName);
result = session.run(cypher);
```

根据始发站和终点站进行线路查询，并将得到的数据进行处理：

```java
//根据begin和end找路线
cypher = String.format("MATCH p=(s:vStations)-[r *.. {name:'%s'}]->(e:vStations) WHERE '%s' = s.myId AND '%s'= e.myId RETURN p ORDER BY length(p) DESC", routeName, beginStation.getMyId(), endStation.getMyId());
result = session.run(cypher);// 确定线路
```

数据处理过程：

```java
List<String> mapStrings = Neo4jUtil.getJsonStringFromPathResult(result);
for (String string : mapStrings) {
    //json字符串直接转给java对象
    Station station = JSONObject.parseObject(string, Station.class);
    stations.add(station);
}

stationLine.setStations(stations);
stationLine.setDirectional(lineNode.getDirectional());
```

最后返回封装好的StationLine对象即可。

<br>

* **拓展：** 查询要求根据指明方向的线路名称如“2路上行”进行查询，我们实现了拓展的功能，即不区分方向时，如用“2路”进行查询时能够同时返回上行与下行的线路站点数据。

<br>

### 3.查询某站停靠的所有线路

<br>

* **需求内容：** 查询锦城广场站停靠的所有线路 (同名站点按ID分组)。

* **实现思路：** 本需求的难点主要是需要通过一个`name`属性找到多个同名分组，并且按照ID分组返回。因此我们考虑在原本的`Station`实体类中加入一个属性，该属性用于存储经过一个站点的所有线路。在查询时，首先将数据插入这个List，之后再返回所有`Station`。

```
private List<String> lines;
```

* **实现过程：**

首先查找`vNames`，找到所有该名字对应的`vStation`，将所有`Station`保存在List里：

```java
// 找到stationName对应的id-node
String cypher = String.format("MATCH (m:vNames)-[]-(n:vStations) WHERE m.name='%s' RETURN n", stationName);
Result result = session.run(cypher);

// 在vName表里查询失败，改成在vStation里查询
if (mapStrings.size() == 0 || mapStrings == null) {
    cypher = String.format("MATCH (n:vStations) WHERE n.name='%s' RETURN n", stationName);
    result = session.run(cypher);

    mapStrings = Neo4jUtil.getJsonStringFromNodeResult(result);
    allList = generateLineOfStationFromJson(session, mapStrings);
}
```

对于在List中的每个`Station`，通过查询其与`vLines`之间关系，找到经过它们的Lines：

```java
// 根据id-node查找对应lines, 并存储在station的lines成员变量
cypher = String.format("MATCH (m:vStations)-[]-(n:vLines) WHERE m.myId='%s' RETURN COLLECT(n.name)", station.getMyId());
result = session.run(cypher);

List<Record> records = result.list();
for (Record record : records) {
    Value value = record.get("COLLECT(n.name)");
    // 类型转换
    station.setLines((List<String>) (List) value.asList());
}
```
<br>

### 4.起止沿线站点

<br>

* **需求内容**：查询某条线路从某站到某站，线路的运行方向、沿路站点和运行时长

* **输入**：区分方向的起止的两个站点和公交线路名称
* **输出**：线路的运行方向、沿路站点和运行时长，要求运行时长根据**班次**得出。

* **实现过程**：
  * 根据线路名称模糊查找该路线的上下行路线，并找出所有途径站点的信息；
  * 获取给定线路上的途径站点信息，从路线中查找到`站点1->站点2`的路线
  * 利用`CQL`根据**确切线路名称**（含上下行）和**给定两个站点id**查找沿线时间
  
  需求实现的过程中充分考虑到了需要根据公交车站名称模糊查询同名公交车站，还有考虑到一条公交线路上有对于两个公交车站有多条线路的情况。
* **主要代码**：
  
    ```Java
            //首先根据线路模糊查询到每条线路沿线的站
    List<StationLine> stationLineList = new ArrayList<>();
    List<StationLine> stationLines = this.findStationOfLineByVagueName(routename);
    ```

    遍历每条线路上的站，判断是否存在`name1->name2`的路线，如果有则存入`stationlines`中

    同时，查找一条公交路线中，从站`name1`到站`name2`的路线（防止有多条），并注意站点的模糊名称（可以作为始发站也可以作为终点站）进行处理，找到后直接记录下标以便后续处理时间

    ```Java
    for (int j = 0; j < stationList.size(); j++) {
        String thisStationName = stationList.get(j).getName();
        if (thisStationName.equals(name1) || thisStationName.equals(name1 + "(始发站)") || thisStationName.equals(name1 + "(终点站)")) {
            indx1List.add(j);
        }
        if (thisStationName.equals(name2) || thisStationName.equals(name2 + "(始发站)") || thisStationName.equals(name2 + "(终点站)")) {
            indx2List.add(j);
        }
    }
    ```

    计算给定公交线路上两个站之间时间（函数`findTimebetweenTwoStations`）中的CQL为：

    ```SQL
    MATCH p=(s:vStations)-[ *.. {name:$routename}]->(e:vStations) WHERE s.myId=$id1 AND e.myId=$id2
    with *,relationships(p) as r
    unwind r as x return SUM(x.time)
    ```

    如果根据上述的`indx1List`和`indx2List`查询到合法的路径，使用CQL来查找时间（给定确切的站点`id1`, `id2`, `routename`）

    ```Java  
    //使用上述CQL查询运行时间
    Integer time = lineRepository.findTimebetweenTwoStations(id1, id2, stationLines.get(i).getName());
    //截取相应的起始路径
    List<Station> alongStations = new ArrayList<>(stationList.subList(index1, index2 + 1));
    //将该合法路径放入返回结果stationLineList集合中
    stationLineList.add(new StationLine(stationLines.get(i).getName(), true, alongStations, time));  
    ```

<br>

### 5.最短路径

<br>

* **数据封装处理**：
  * 对于返回数据的处理，新建两个实体类`StationPath`和`StationRelationship`分别存储路径的完整信息和两个公交车站之间的关系实体
    * `StationRelationship`
    ```java
        public class StationRelationship {
        private String name;
        private int weight;
        private int time;
        private String lineNumber;
        }
    ```
    * `StationPath`
    ```java
        public class StationPath{
        private int length;
        private int time;
        private int transferCnt;
        //一条路线上的站信息，例如station[0]和station[1]之间的线路是stationRelationship[0]
        private List<Station> stationList;
        private List<StationRelationship> stationRelationships;
        }
    ```
  * 对于`CQL`中`return node`类型的`Node`返回结果进行封装处理，将数据转换为`JSON`字符串，再转换为实体进行后续处理

  ```java
    //node为Result中返回的节点值
    Map<String, Object> map = node.asMap();//将node转换为Map数据
    String mapString = JSONObject.toJSONString(map);//将Map数据转换为JSON字符串形式
    station = JSONObject.parseObject(mapString, Station.class);//将JSON字符串转换为实体类
  ```
  * 同理，对于`CQL`中`return relationship`类型的`Relationship`返回结果进行封装处理

  ```java
    //relationship为Result中返回的Station之间的关系实体
    Map<String, Object> map = relationship.asMap();//将relationship转换为Map数据
    String mapString = JSONObject.toJSONString(map);//将Map数据转换为JSON字符串形式
    stationRelationship = JSONObject.parseObject(mapString, StationRelationship.class); //将JSON字符串转换为实体类
  ```
    * 利用上述对`node`和`relationship`类型的`Result`结果封装，对`return path`的`Result`结果进行封装处理
    ```java
        //返回Result数组中的records
      List<Record> records = result.list();
    ```
    遍历`records`中的元素`record`，获取`p`。
    ```java
      Record record = records.get(i);
      Value value = record.get("p");
      Path path = value.asPath();
    ```
    对于每一个`path`元素，由一个个`Path.Segment`，表示为`(node1, relationship, node2)`的三元组连接起来组成。因此遍历所有的`Path.Segment`，将`node`和`relationship`转换为实体类，对`length`路径长度，`transferCnt`换乘次数，`time`运行总时间进行计算。
    ```java
      //初始化运行时间、换乘次数
      int sumTime=0;
      int transferCnt=0;
      String preLineName = new String();//记录上一站的路线名，作为计算换乘次数的中间变量
    ```

    遍历每条`path`中的`Path.Segment p`，`Segment`的数量和路线长度是一致的。

    ```java
      //取出每个p中的nstartNode，endNode和relationship转换为实体类
      Station startNode = getStationFromNode(p.start());
      Station endNode = getStationFromNode(p.end());
      StationRelationship stationRelationship = getStationRelationshipFromRelationship(p.relationship());
      //每段线路的运行时间统计
      sumTime+=stationRelationship.getTime();
      //每个segment中需要存储路线的名称，如果该次的线路名称和上一次相同，则不需要换乘；反之需要换乘；
      //如果该路线是第一条线路，则需要记录startNode
      if (thisStations.size() == 0) {
          thisStations.add(startNode);
          thisStations.add(endNode);
          thisStationRelationship.add(stationRelationship);
          preLineName=stationRelationship.getName();
          thisPathString.append(startNode.getMyId()).append(" ").append(endNode.getMyId());
      } 
      //如果是其他线路，则只需要记录endNode
      else {
          if(!preLineName.equals(stationRelationship.getName())){
              preLineName=new String(stationRelationship.getName());
             transferCnt++;
          }
          thisStations.add(endNode);
          thisStationRelationship.add(stationRelationship);
         thisPathString.append(startNode.getMyId()).append(" ").append(endNode.getMyId());
      }
    ```

#### 5.1 根据**站点id**查找**最短路径**

* **需求内容**：输入两个站点的`id`，返回以给定的两个站点为开始和结束站点的最短路径

* **实现思路**：
  1. 使用`neo4j`的`apoc`插件中的`dijkstra`函数，将边权设置为每条线路上的属性`weight`默认1代表长度，直接返回所有从`id1->id2`的最短路径
  2. 将每条路径返回封装为实体`StationPath`，预处理路径的途径时间，线路长度
  3. 将每一条路线封装为上述集合中使用的`StationPath`，返回沿途的站点和最短路径的长度
* **主要代码(CQL)**：

    ``` Java
    match((n1:vStations{myId:'%s'})),((n2:vStations{myId:'%s'}))
    CALL apoc.algo.dijkstra(n1,n2,\"vNEAR>\",\"weight\")yield path as path, weight as weight
    with path as p
    return p, length(p)
    ```

#### 5.2 根据**站点name**查找**最短路径**

* **需求内容**：输入两个站点的站点`name`，输出以给定的两个站点为开始和结束站点的路程最短路径
* **实现思路**：
  * 使用`neo4j`的`apoc`插件中的`dijkstra`函数，将边权设置为每条线路上的属性`weight`为1代表长度，直接返回所有从`name1->name2`的最短路径
  * 对`StationPath`的多条最短路径根据`length`排序，取最短的路线封装为`StationPath`返回，并封装为`JSONObject`返回前端
* **主要代码(CQL)**：

    ``` Java
    match((n1:vStations)-[]->(m:vNames{name:'%s'})),((n2:vStations)-[]->(k:vNames{name:'%s'}))
    CALL apoc.algo.dijkstra(n1,n2,\"vNEAR>\",\"weight\")yield path as path, weight as weight
    with path as p
    return p, length(p)
    ```

#### 5.3A 根据**站点id**查找**用时最少**路径

* **需求内容**：输入两个站点的站点`id`，输出以给定的两个站点为开始和结束站点的全局路程最短公交路径中**花费时间最少的路径**
* **实现思路**：
   和上述根据站点id查找最短路径同理，使用`neo4j`的`apoc`插件中的`dijkstra`函数，将边权设置为每条线路上的属性`time`为1代表长度，直接返回所有从`id1->id2`的用时最短路径
* **主要代码(CQL)**：
  
    ```java
    match((n1:vStations{myId:'%s'})),((n2:vStations{myId:'%s'}))
    CALL apoc.algo.dijkstra(n1,n2,\"vNEAR>\",\"time\")yield path as path,weight as weight
    with path as p ,weight as weight
    order by weight
    return p,weight
    ```

#### 5.3B 根据**站点name**查找**用时最少**路径

* 输入：两个站点的站点`name`
* 输出：以给定的两个站点为开始和结束站点的全局路程最短公交路径中花费时间最少的路径
* 实现思路：
  * 分别使用`neo4j`的`reduce`函数、`apoc`插件和两者结合使用来查询
      *  使用`reduce`函数，根据站点之间返回的所有路径中的`time`使用聚合函数，求出时间花费最少的路径

            ```java
            match((n1:vStations)-[]->(m:vNames{name:'%s'})),((n2:vStations)-[]->(k:vNames{name:'%s'})),\n" +
            "p=((n1)-[r:vNEAR*..10]->(n2))\n" +
            "with p,REDUCE(x=0,r in relationships(p)|x+r.time) as sumtime\n" +
            "order by sumtime\n" +
            "return p,sumtime
            ```

      * 使用`neo4j`的`apoc`插件，直接调用`dijkstra`函数，将边权`weight`设置为站点之间的时间间隔`time`，搜索最短路得出时间花费最少的路径

        ```java
        match((n1:vStations)-[]->(m:vNames{name:'%s'})),((n2:vStations)-[]->(k:vNames{name:'%s'}))
        CALL apoc.algo.dijkstra(n1,n2,\"vNEAR\",\"time\")yield path as path, weight as weight
        with path as p, weight as sumtime
        order by sumtime
        return p, sumtime
        ```

      * 使用组合查询，首先使用`apoc`插件中的`allSimplePaths`函数求出两个站之间的所有简单路径，之后使用`reduce`函数求出这些简单路径中的花费时间最少的路径

        ```java
        match((n1:vStations)-[]->(m:vNames{name:'%s'})),((n2:vStations)-[]->(k:vNames{name:'%s'}))
        CALL apoc.algo.allSimplePaths(n1,n2,\"vNEAR>\",10)yield path
        with reduce(x=0,r in relationships(path)|x+r.time) as sumtime, path as p
        order by sumtime
        return p, sumtime
        ```

  * 使用上述cyper语句，返回以给定的两个站点**名称**为开始和结束站点的全局花费时间最少公交路径数组（根据名称查询会有多条路径），并取出花费时间最少的路径，封装为`JSONObject`返回。
* 扩展：
   考虑利用三种实现方式求出最少花费时间的路径，综合考虑查询效率，有助于系统性能的提升。

    |实现方法|效率|备注|
    |----|----|----|
    |APOC插件|高|考虑了全局所有长度的路径，但是以time为边权导致站点之间的路径以边权为标志去重（即a和b站台之间有两条time都为2的公交线路，则只任意取其中一条返回）|
    |APOC+REDUCE|中|限定范围于全局范围内距离不超过10的所有**简单**路径中，使用REDUCE函数将每条路径中的time进行聚合计算取花费最少的返回|
    |REDUCE函数|低|由于效率，限定范围于全局范围内距离不超过10的所有路径中，将每条路径的time进行聚合计算取花费最少的返回|

#### 5.4 根据**站点name**查找**换乘最少**的路线

* **需求实现**：输入两个站点的站点`name`，返回以给定的两个站点为开始和结束站点的距离不超过10的路径中**换乘次数最少**的路径
* **实现思路**：
  * 使用组合查询，首先使用`apoc`插件中的`allSimplePaths`函数求出两个站之间的所有简单路径并返回
  * 根据返回的所有简单路径，遍历得出每条路径的换乘次数，**排序**后得到换乘次数最少的路径
* **主要代码**：

    ```java
    @Override
        public List<JSONObject> findMinTransferPathByName(String name1, String name2) {
            List<JSONObject> ansJsonObjects = new ArrayList<>();
            List<StationPath> stationPaths = new ArrayList<>();
            try (Session session = neo4jDriver.session()) {
                //cyper语句返回两个站点之间的所有简单路径
                String cypher = String.format("match((n1:vStations)-[]->(m:vNames{name:'%s'})),((n2:vStations)-[]->(k:vNames{name:'%s'}))\n" +
                        "CALL apoc.algo.allSimplePaths(n1,n2,\"vNEAR>\",10)yield path\n" +
                        "with path as p\n" +
                        "return p", name1, name2);
                Result result = session.run(cypher);
                stationPaths = Neo4jUtil.getStationPathFromResult(result);
                if (stationPaths == null || stationPaths.size() == 0) {
                    return null;
                }
                //根据路径中的transferCnt排序
                Comparator<StationPath> compareLen = Comparator.comparing(StationPath::getTransferCnt);
                Collections.sort(stationPaths, compareLen);
                int minTransferCnt = -1;//存储最短的换乘次数
                //取开头最少换乘次数的路线返回
                for (StationPath stationPath : stationPaths) {
                    if (minTransferCnt == -1) {
                        minTransferCnt = stationPath.getTransferCnt();
                    } else if (minTransferCnt != stationPath.getTransferCnt()) {
                        break;
                    }
                    //将每一条路线封装为一个JSONObject
                    JSONObject object = new JSONObject();
                    object.put("routename", new ArrayList<>(stationPath.getStationRelationships()));
                    object.put("stations", new ArrayList<>(stationPath.getStationList()));
                    object.put("transferCount", stationPath.getTransferCnt());
                    object.put("length", stationPath.getLength());
                    ansJsonObjects.add(object);
                }
                return ansJsonObjects;

            } catch (Exception e) {
                System.out.println("没有找到Record, name1:" + name1 + "->" + "name2:" + name2);
                return null;
            }
        }
    ```

* **扩展**：

    * 首先，对于代码实现过程中，筛选出线路之间的**简单路径**和**根据线路换乘次数排序**都相比较于**查询所有路径**和**枚举遍历查询**最短换乘次数的路径都减少了一定时间复杂度，综合考虑了查询的性能和返回数据的传输时间。
    * 其次，将视线移到现实生活，换乘次数过多和路线距离过长都属于出行路线的弊端，因此，在这个需求中将距离限制在一定范围内求出换乘次数最少的路线，**符合现实生活中对路线选择的较优决策**。

<br>

### 6.直达线路判断

<br>

* **需求内容**：输入两个站点的站点名称，返回以给定的两个站点为开始和结束站点的直达路线并**区分方向**
- **实现思路**：
  * 分别找出两个站`name`的同名站点数组`stationList1`和`stationList2`，并找到这些站点相关的路线返回在`station`中的`lines`数组中
  * 将`stationList1`和`stationList2`集合中两两组合找出有重复公交路线的集合，获取这些站点经过的线路信息
  * 对于环线的线路，直接放入答案，不记录方向（在返回数据中采用`name1<->name2`展示）；对于非环线线路，则遍历线路上的站，通过下标的大小区分方向，截取直达的线路部分（在返回数据中采用`name1->name2`或`name2->name1`展示）
  *  在处理返回的线路和两个站点名称中使用集合`directPathStationSet`来去重，其采用存储每条结果`routename+name1+"方向"+name2`的标志字符串（方向的情况如下图返回&显示一列），避免有相同的路线
   
        |实际方向|返回&显示|
        |-----|-----|
        |环线|name1<->name2（环线）|
        |`站点1`到`站点2`|name1->name2|
        |`站点2`到`站点1`|name2->name1|

* **主要代码**：
  
    ```java
    //分别找出两个站name的站的集合，并已找到相关的线路，并返回在station中的lines数组中
    List<Station> stationList1 = stationService.findLineOfStationByVagueName(name1);
    List<Station> stationList2 = stationService.findLineOfStationByVagueName(name2);
    
    List<JSONObject> objects = new ArrayList<>();
    //用来判断是否重复记录线路的集合
    Set<String> directPathStationSet = new HashSet<>();
    ```
    遍历两个同名站点集合中的路线，取交集路线
    ```java 
    //找到两个站的线路重合的线路
    List<String> routenameList = new ArrayList<>(CollectionUtils.intersection(routename1list, routename2list));
    ```
     遍历交集路线，以判断**是否为环线**为标准继续搜索处理是否存在直达路径
    ```java
    for (String routename : routenameList) {
        //查询得到该线路的沿路站点信息和线路基本信息
        StationLine stationLine = this.findStationOfLineByPreciseName(routename);
        List<Station> stationList = stationLine.getStations();

        //判断如果该线路是环线，则直接返回站点
        if (!stationLine.getDirectional()) {
            if (!directPathStationSet.contains(routename + name1 + "<->" + name2 + "（环线）") && !directPathStationSet.contains(routename + name2 + "<->" + name1 + "（环线）")) {
                JSONObject thisPath = new JSONObject();
                thisPath.put("name", routename);
                thisPath.put("directional", name1 + "<->" + name2 + "（环线）");
                objects.add(thisPath);
                directPathStationSet.add(routename + name1 + "<->" + name2 + "（环线）");
                directPathStationSet.add(routename + name2 + "<->" + name1 + "（环线）");
            }
            continue;
        }
    ```
    找出该线路下两个站的下标位置indx1,indx2后，根据下标位置标注合法直达路径的方向（标注方式如上图表格）
    ```java
    //根据下标位置判断是从站name1->name2还是从站name2->name1
    if (indx1 < indx2 && !directPathStationSet.contains(routename + name1 + "->" + name2)) {
        JSONObject thisPath = new JSONObject();
        thisPath.put("name", routename);
        thisPath.put("directional", name1 + "->" + name2);
        directPathStationSet.add(routename + name1 + "->" + name2);
        objects.add(thisPath);
    } else if (indx1 > indx2 && !directPathStationSet.contains(routename + name2 + "->" + name1)) {
        JSONObject thisPath = new JSONObject();
        thisPath.put("name", routename);
        thisPath.put("directional", name2 + "->" + name1);
        directPathStationSet.add(routename + name2 + "->" + name1);
        objects.add(thisPath);
    }
    ```

* **拓展**：
  
  对于直达路线的数据显示，除必要的确切路线名称返回，**增加了该路线两个站点的乘坐方向的显示**，有利于用户获取更加全面和人性化的数据，便利测试的同时也增加了可视化效果。


<br>

### 7.查询某条线路某个方向的全部班次信息

<br>

* **实现思路：** 本需求展示的数据是二维表格形式，使用的数据主要来源于`lines.json`。

  班次信息的特点：

  * 每一个班次的间隔时间是固定的(下例为6分钟一个班次)
  * 两个站台间用时不是固定的(不是固定的2分钟一个站) 

在实现本需求时，我们经过了许多讨论。最后得出的结论为，如果将时间数据全部存放在图数据库中，即使能够使用一定的计算规律，查询的效率也不高，且时间数据分别存放在节点或关系中，可能会产生难以维护的问题。因此我们决定将时间数据经过一定的预处理后，存放在MongoDB中，使用MongoDB中的索引和范围查询机制提高查询效率。

* **实现过程：**

难点之一是数据返回的形式，前端需要呈现表格形式，因此我们希望设计一个便于前端解析的格式，我们设计了两个新的类，其中`StationTimetable`则相当于表格中的一列，包含了一个站点的所有时间，`LineTimetable`将所有列组织起来。

```java
public class StationTimetable implements Comparable {
    private String station;
    private String id;
    private List<Timetable> timetables;
    // 该实例的timetable数目
    private int timetableCount = 0;
    // 该station在整条路线上的顺序
    private Integer stationIndex = -1;
}
```

```java
public class LineTimetable {
    // 线路名字
    private String line;

    // 线路上每个站的时间表
    private List<StationTimetable> timetables;

    // 线路站点数
    private int stationCount = 0;
}
```

首先在MongoDB中根据线路名进行查询，并将返回值根据站点ID和经过时间进行排序：

```java
Query query = new Query();
query.addCriteria(Criteria.where("routeName").is(lineName));
query.with(Sort.by(Sort.Direction.ASC, "stationID"));
query.with(Sort.by(Sort.Direction.ASC, "passTime"));
List<Timetable> find = mongoTemplate.find(query, Timetable.class, "timetable");
```

得到每个站点的时间数据之后，我们还需要得到每个站点在线路上的顺序，因此还需要使用需求2中已经实现的API查询线路上的站点顺序：

```java
StationLine stationLine = lineService.findStationOfLineByPreciseName(lineName);
List<Station> list = stationLine.getStations();
```

得到顺序之后，按照站点顺序进行排序并返回有序结果lineTimetable：

```java
// 存储每个station中timetable的count值和index
for (StationTimetable stationTimetable : stationTimetables) {
    stationTimetable.setStationIndex(stationMap.get(stationTimetable.getId()));
}

// 根据index排序
Collections.sort(stationTimetables);

lineTimetable.setTimetables(stationTimetables);
```

<br>

### 8.查询某个时刻某个站台某个时段内即将停靠的线路

<br>

* **需求内容：** 查询某个时刻某个站台某个时段内即将停靠的线路，每条线路只显示最近的一个班次。站台由ID唯一确定。若刚好在该时刻，显示即将到站。

* **实现过程：** 

首先需要对输入的时间进行处理，计算出时间范围，并在MongoDB中进行范围查找：

```java
SimpleDateFormat formatter = new SimpleDateFormat("HH:mm")
Date date = formatter.parse(time);
String time1 = formatter.format(new Date(date.getTime() + (long) range * 60 * 1000));

Query query = new Query();
query.addCriteria(Criteria.where("stationID").is(stationId));
query.addCriteria(Criteria.where("passTime").gte(time).lte(time1));
query.with(Sort.by(Sort.Direction.ASC, "passTime"));
```

对于得到的查找结果，因为需求中要求“每条线路只显示最近的一个班次”，因此还要进行一次筛选，因此进行一次遍历，并在遍历的同时计算出到站的时间还有多长（因为还考虑了需求20中删除节点后对MongoDB的影响，因此还考虑了删除的情况，也对其做了数据筛查）：

```java
// 删除在neo4j里被删除的line和已经出现过的route
Iterator<Timetable> it = find.iterator();
HashSet<String> map = new HashSet<>();

while (it.hasNext()) {
    Timetable timetable = it.next();

    if (lineService.findLineByPerciseName(timetable.getRouteName()) == null) {
        it.remove();
    }
    else {
        if (map.contains(timetable.getRouteName())) {
            it.remove();
        }
        else {
            map.add(timetable.getRouteName());
        }
    }

    String passTime = timetable.getPassTime();
    Date tmp = formatter.parse(passTime);
    int minutes = (int) (tmp.getTime() - date.getTime()) / 60 / 1000;
    timetable.setMinutes(minutes);
}
```

* **拓展：** 需求要求根据ID进行搜索，在实现时，我们还实现了根据名称进行搜索，同名的站台根据ID进行分组。

  具体实现主要是首先查找所有与该名字属于同一族的站点，再对返回结果中的每一个站点使用ID进行查找，最后返回同名的所有站点的线路时间信息。

```java
List<StationTimetable> stationTimetables = new ArrayList<>();

// 先在neo4j中查找所有符合name的Station
List<Station> stationList = stationService.findStationByVagueName(stationName);

System.out.println(stationList.size());

// 找到每个Station的Timetable
for (Station station : stationList) {
    StationTimetable stationTimetable = findTimetableByIdAndTimeRange(time, range, station.getMyId());
    if (stationTimetable != null && stationTimetable.isValid()) {
        stationTimetables.add(stationTimetable);
    }
}
return stationTimetables;
```

<br>

### 9.查询某个时刻某个站台线路最近的3趟班次信息

<br>

* **实现思路：** 首先需要考虑返回数据不足n趟时的情况。由于我们在数据库的查询过程中使用的是limit去限制返回条数，所以并不存在数据不足n趟时会出错的情况。

* **实现过程**：

首先实现了一个辅助接口：

`findTimetableByIdAndTime`：指定站点ID和线路名称，查找n条该时间之后的班次。

在MongoDB中根据条件进行查找，并将结果排序：

```java
Query query = new Query();
query.addCriteria(Criteria.where("stationID").is(stationId));
query.addCriteria(Criteria.where("routeName").is(lineName));
query.addCriteria(Criteria.where("passTime").gte(time));
query.with(Sort.by(Sort.Direction.ASC, "passTime"));
query.limit(Integer.parseInt(count));
```

得到结果后，还需要进行计算，算出到站时间和当前给定时间的差值：

```java
SimpleDateFormat formatter = new SimpleDateFormat("HH:mm");
Date date = formatter.parse(time);

// Timetable里需要增加一个字段minutes，显示几分钟后到站
for (Timetable timetable : find) {
    String passTime = timetable.getPassTime();
    Date tmp = formatter.parse(passTime);
    int minutes = (int) (tmp.getTime() - date.getTime()) / 60 / 1000;
    timetable.setMinutes(minutes);
}
```

最后包装数据，并进行返回：

```java
StationTimetable stationTimetable = new StationTimetable(find.get(0).getStationName(), stationId, find, find.size(), -1);
```

当实现了指定线路名的搜索之后，查找所有线路的指定n个班次只需要找到站点的所有线路即可：

`findAllTimetableByIdAndTime`：

```java
for (String line : station.getLines()) {
    StationTimetable tmp = findTimetableByIdAndTime(time, stationId, line, count);
}
```


* **拓展：**

  * 指明站台、时间之外，可以指定需要n趟班次（3, 4, 5...）而不仅仅是三趟。

  ```java
  query.limit(Integer.parseInt(count));
  ```

  * 指明站台（站台可以是ID，也可以是名称，若是名称则按照ID分类）、时间之外，还可以指定要查看哪条线路，而不是查看所有线路（只提供了后端接口，前端没有实现），实现见`findTimetableByIdAndTime`。

<br>

### 10.统计停靠路线最多的站点并排序 

<br>

- **需求实现**：根据ID区分站点，停靠线路最多的前15个站点的相关信息

- **实现思路：**

  使用cypher语句实现，根据stationNode的id查询和其相连的Lines节点，id是站点ID，stationNode是站点所有信息，lineList是停靠线路的名称集合，lineNumber是停靠线路的数量

```java
match (n:vStations)-[]->(m:vLines) with n.myId as id,n as stationNode, collect(distinct m.name) as lineList,count(m.name) as lineNumber 
return id, stationNode,lineList,lineNumber order by lineNumber desc limit 15
```


### 11A.统计特殊站台

- **需求内容**：统计地铁站（名称开头含**地铁**两字 ）、起点站（名称末尾标识**始发站** ）、终点站数量（名称末尾标识**终点站**），并返回站点名

- **实现思路：**

  该类特殊站点通过**名字**中是否包含相应的字符串判断，因此使用`contains`字符串函数，通过以下CQL语句实现

```java
地铁站CQL：
@Query("match(n:vStations) where n.type=\"metro\" return distinct n.name")
             
始发站CQL：
@Query("match (n:vStations) where n.name contains \"始发站\" return distinct n.name")

终点站CQL：
@Query("match (n:vStations) where n.name contains \"终点站\" return distinct n.name")
```

<br>

### 11B.统计某条线路单行站

<br>

- **需求内容**：返回给定线路所有单行站的名称（即线路的上下行中名字不相同的站）
- **实现思路：**
  1.  根据线路名称，分别找到该线路上行和下行的所有站点名称，存储在两个集合nameSet1和nameSet2中；
  2.  将两个集合**取并集**allStationName，再**取交集**intersectionStationName，**并集减去交集**就得到线路的上下行名字不相同的站，即单行站thisRouteOneWayStations
- **主要代码：**

```java
Collection<String> allStationName = CollectionUtils.union(nameSet1, nameSet2);
Collection<String> intersectionStationName = CollectionUtils.intersection(nameSet1, nameSet2);
List<String> thisRouteOneWayStations = (List<String>) CollectionUtils.subtract(allStationName, intersectionStationName);
```

- **拓展：** 查询时，对给定线路名称的查询使用模糊查询，无论名称中是否包括方向都能找到该线路的所有单行站。

<br>

### 12.分组统计不同类型的公交数量

<br>

- **需求内容**：分组统计不同类型的公交数量，类型如下：

  - 常规公交(包括干线、支线、城乡线、驳接线、社区线)
  - 快速公交(K字开头)
  - 高峰公交(G字开头)
  - 夜班公交(N字开头)的数量

- **实现思路：**

  我们在数据库设计时，给每条公交线路设置了type属性，用不同字母组合分别对应上述类型：

  | 字母组合 |   类型   |
  | :------: | :------: |
  |    C     |   干线   |
  |    S     |  社区线  |
  |    N     |  夜班线  |
  |    G     |  高峰线  |
  |    K     | 快速公交 |
  |    Z     |   支线   |
  |    B     |  驳接线  |
  |    CC    |  城乡线  |

  因此该需求我们使用以下CQL语句统计各个类型的线路数量，注意将类型的字母组合和对应中文匹配即可：

```java
MATCH (n:vLines) with n.type as type, count(distinct n.lineNumber) as number return type, number order by number desc
```

<br>

### 13.查询两条线路重复的站点名  

<br>

- 输入：区分方向的两条线路名称
- 输出：两条线路的重复站点信息（包括站点中文名、站点ID、站点英文名），要求根据**站点ID**判断是否重复

**初步思路：**

1.  根据线路名称找出所有途径站点的信息，分别存储在lineStation1和lineStation2；
2.  获得两条线路的途径站点ID的交集，存储在dup_ID，即重复站点ID；
3.  根据交集中的每个ID，找出对应的站点名称和站点英文名，返回即可。

**初步思路的主要代码：**

```java
 public List<JSONObject> findDuplicateStations(String lineName1, String lineName2) {
        List<JSONObject> res = new ArrayList<>();
     	// 用两个StationLine分别存储两条区分方向的线路的相关信息
        StationLine lineStation1 = this.findStationOfLineByPreciseName(lineName1);
        StationLine lineStation2 = this.findStationOfLineByPreciseName(lineName2);
     	// 如果查询不存在的线路，就没有必要进行之后的操作，直接返回
        if (lineStation1 == null || lineStation2 == null) {
            JSONObject resLine = new JSONObject();
            resLine.put("stationName", null);
            resLine.put("stationID", null);
            resLine.put("english", null);
            res.add(resLine);
            return res;
        }
        // 重复站点名由ID区分，用两个Set分别存储两条线路所有途径站点的ID
        Set<String> stationID1 = new HashSet<>(lineStation1.returnAllStationMyId());
        Set<String> stationID2 = new HashSet<>(lineStation2.returnAllStationMyId());
     	// 取两条线路途径站点ID的交集
        Collection<String> dup_ID = CollectionUtils.intersection(stationID1, stationID2);
        Station tmp;
        for (String id : dup_ID) {
            JSONObject resLine = new JSONObject();
            tmp = stationService.findStationById(id);
            resLine.put("stationName", tmp.getName());
            resLine.put("stationID", tmp.getMyId());
            resLine.put("english", tmp.getEnglishname());
            res.add(resLine);
        }
        return res;
    }
```

**对初步思路的思考：** 这一方法先找到所有途径站点的所有相关信息，再取这些信息中的ID算交集，最后还要利用ID交集中的ID找出站点的其他信息，实际上中间有些获取的信息没有什么必要，考虑改进的过程中我发现实际上只需要依据cypher就能直接实现这个需求，改进后的实现如下。

**最终思路：**

```cypher
MATCH (m:vStations)-[]->(n:vLines{name:"线路1名称"}) where (m)-[]->(:vLines{name:"线路2名称"}) RETURN m 
```

**最终代码：**

```java
    public List<JSONObject> findDuplicateStations(String lineName1, String lineName2) {
        List<JSONObject> res = new ArrayList<>();
        // 直接利用cypher返回所需数据
        try (Session session = neo4jDriver.session()) {
            String cypher = String.format("MATCH (m:vStations)-[]->(n:vLines{name:'%s'}) " +
                    "where (m)-[]->(:vLines{name:'%s'}) " +
                    "with m.name as stationName, m.myId as stationID, m.englishname as english " +
                    "return stationName,stationID,english", lineName1, lineName2);
            Result result = session.run(cypher);
            List<Record> records = result.list();
            for (Record record : records) {
                Map<String, Object> objectMap = record.asMap();
                JSONObject map = new JSONObject();
                for (String cur : objectMap.keySet()) {
                    map.put(cur, objectMap.get(cur).toString());
                }
                res.add(map);
            }
        }
        return res;
    }
```

可以明显看到代码逻辑简单了不少。

<br>

### 14.查询换乘线路，换乘线路数即线路停靠的所有站台停靠其他线路的数量的总和

<br>

- 输入：区分方向的一条线路名称
- 输出：该线路沿线每个站点对应可以换乘的线路名称，以及可以换乘的线路总数量
- **实现思路：**
  1. 找到该线路的所有途径站点信息，存储在stations中；
  2. 遍历每个站点，根据站点ID查找当前站点可以换乘的线路名称，存储在transferLineList中；
  3. 为了统计可以换乘的线路总数量，额外维护一个totalTransferLine变量，totalTransferLine存储的是所有可以换乘线路的名称，Map这一数据结构本身具有相同Key值只会存储一个的性质，能够自动实现将重复线路去重这一功能。
- **主要代码：**

```java
 public List<JSONObject> findTransferLines(String routeName) {
        List<JSONObject> res = new ArrayList<>();
        Map<String, String> totalTransferLine = new HashMap<>();
        // 先找出该routeName对应线路的所有途径站点
        StationLine lineStation = this.findStationOfLineByPreciseName(routeName);
        List<Station> stations = lineStation.getStations();
        if (stations == null || stations.size() < 1) {
            return null;
        }
        try (Session session = neo4jDriver.session()) {
            // 遍历所有站点的ID，和每个ID相连的线路即为可换乘线路
            for (Station station : stations) {
                String stationid = station.getMyId();
                List<String> transferLineList = new ArrayList<>();
                String cypher = String.format("match (n:vStations{myId:'%s'})-[]->(l:vLines) " +
                        "with l.name as transferLine return distinct transferLine", stationid);
                Result result = session.run(cypher);
                List<Record> records = result.list();
                for (Record record : records) {
                    Map<String, Object> map = record.asMap();
                    // 要去掉routeName自身
                    if (!map.get("transferLine").equals(routeName)) {
                        transferLineList.add(map.get("transferLine").toString());
                        totalTransferLine.put(map.get("transferLine").toString(), "0");
                    }
                }
                if (transferLineList.size() != 0) {
                    JSONObject resLine = new JSONObject();
                    resLine.put("TransferStation", stationRepository.findStationById(stationid).getName());
                    resLine.put("TransferStationID", stationid);
                    resLine.put("TransferLines", transferLineList);
                    res.add(resLine);
                }
            }
        }
        JSONObject resLine = new JSONObject();
        resLine.put("TotalTransLineNumber", totalTransferLine.size());
        res.add(resLine);
        return res;
    }
```

<br>

### 15.根据连接两个相邻站台之间线路数量排序两个相邻站台

<br>

- 输入：无
- 输出：两个**相邻**站台之间线路数量最多的前15组相邻站台
- **实现思路：**

  cypher语句实现即可，station1和station2分别是两个站点，number是这组站点之间线路数量

```cypher
MATCH (n:vStations)-[r]->(m:vStations) with n as station1, m as station2, count(r) as number  order by number DESC limit 15 return station1,station2,number
```

<br>

### 16.根据站点数量对线路进行排序

<br>

- 输入：无
- 输出：站点数量最多的前15条线路
- **实现思路：**

  cypher语句实现即可，routename是线路名称，number是该线路的站点数量

```cypher
MATCH (n:vStations)-[]->(l:vLines) with l.name as routename, count(n.myId) as number order by number DESC limit 15 return routename,number
```

<br>

### 17.根据运行时间对线路进行排序

<br>

- 输入：无
- 输出：运行时间最长的前15条线路，要求**根据班次时间**计算
- **实现思路：**
  1.  在数据库设计时，我们在相邻的两个站点之间设置了关系vNear，并且在这个vNear关系上设置了这组相邻站点间的线路名称name、以及在这条线路上两站之间相隔的时间time；
  2.  cypher语句实现即可，使用sum函数累加线路上所有相邻站点的时间和。

```cypher
MATCH (n:vStations)-[r:vNEAR]->(m:vStations) with r.name as routename, sum(r.time) as runtime RETURN routename,runtime order by runtime DESC limit(15)
```

<br>

### 18.计算某条线路(带方向)的非重复系数

<br>

- 输入：区分方向的一条线路名称
- 输出：该线路的非重复系数，一条线路的非重复系数则是线路沿线所有**相邻站台**间的非重复系数的平均。
- **实现思路：**

  1. 根据线路名字找到途径的所有站点，保存在stations中；

  2. 遍历所有相邻站点，用下列cypher语句找出从id1站点到id2站点之间的线路数量，注意要**根据站点ID**寻找站点间的线路，并且站点间**存在方向**；

     ```cypher
     MATCH (n:vStations {myId: $stationId1})-[r]->(m:vStations {myId: $stationId2}) WITH count(r) as number RETURN number
     ```

  3. 计算所有相邻站点间的非重复系数，并求和；

  4. 计算所有非重复系数的平均值，结果保存在average中，注意保留两位小数。

- **主要代码：**

```java
    public JSONObject findNotRepeating(String routeName) {
        JSONObject res = new JSONObject();
        StationLine stationLine = this.findStationOfLineByPreciseName(routeName);
        List<Station> stations = stationLine.getStations();
        if (stations == null || stations.size() < 1) {
            return null;
        }
        int cnt = stations.size();
        // 根据id查找站点间的线路，并且区分方向，把非重复系数的总和存储在average中
        Double average = 0.0;
        for (int i = 0; i < cnt - 1; i++) {
            String id1 = stations.get(i).getMyId();
            String id2 = stations.get(i + 1).getMyId();
            int routes = lineRepository.findDirectPathWithDirection(id1,id2);
            average += 1.0 / routes;
        }
        //求平均非重复系数并保留两位小数
        average = average / (cnt - 1);
        DecimalFormat df = new DecimalFormat("0.00");
        res.put("lineName", routeName);
        res.put("number", df.format(average));
        return res;
    }
```

<br>

### 19.线路的添加

<br>

- **需求内容**：

  添加一条站点数不少于10的线路。需要设置站点和路线信息，并且加入班次信息。

- **输入**：
  **线路的名字和信息**：包括是否有向、班次间隔、线路里程、单程运行时间、走向、运行时间、线路类型等信息
  
  **站点的信息**：每个站点的名字
  
  **班次信息**：一天的班次总数，以及第一班车经过每个站点的时间

- **实现思路**：

  考虑到前端输入过多班次信息较为复杂，固默认根据第一班次经过每个站点的时间、和班次的总数可以推算出一天所有班次的时间。

  前端传入vLine实体、vStation实体列表和timetable实体列表，后端在数据库进行添加即可。

- **主要代码**：

  - cypher语句添加vLine节点

  ``` java
  CREATE (n:vLines {name:'%s',directional:'%s',kilometer:'%s',lineNumber:'%s', onewayTime:'%s', route:'%s',runTime:'%s', type:'%s',interval:'%s'})return n
  ```

  - cypher语句添加vStation节点

  ```java
  CREATE (n:vStations {name:'%s',englishname:'%s',myId:'%s',type:'normal'})
  return n
  ```

  - 对首尾vStation节点添加begin、end关系，对中间节点添加vNear关系

  ``` java
  MATCH(a:vLines),(b:vStations) WHERE a.name='%s' AND b.name='%s' CREATE (b)-[r:begin]->(a) return r
      
  MATCH(a:vLines),(b:vStations) WHERE a.name='%s' AND b.name='%s' CREATE (b)-[r:end]->(a) return r
      
  MATCH(a:vStations),(b:vStations) WHERE a.name='%s' AND b.name='%s' CREATE (a)-[r:vNear]->(b) return r   
  ```

  - 在MongoDB数据库中添加timetable

  ``` java
  public JSONObject createTimetable(List<Timetable> timetableList){
          Collection<Timetable> ans = mongoTemplate.insert(timetableList, "timetable");
          JSONObject res = new JSONObject();
          res.put("add",ans);
          return res;
      }
  ```


<br>

### 20A.线路的删除

<br>

* **需求内容：** 删除某条线路，若沿途站点为该线路独有，也需要删除该站点。

* **实现思路：** 

  在实现该需求时，我们考虑了删除操作的危险性，并对删除操作是否可恢复进行了思考。我们认为可以借鉴一些数据库设计的思路：**在删除时，并不直接删除**，而是对被删除的元素，删除它们原有的标签，并将它们的标签修改为`deleteLine`和`deleteStation`，分别表示被删除的线路和站点。

  可以通过时间戳属性维护`deleteLine`和`deleteStation`，当被删除一定时间之后，再从数据库中彻底的清除被删除的数据。这样设计的好处主要有：

  * 有效防止误删，删除线路之后，能够通过我们提供的接口进行数据恢复。
  * 当数据积累一段时间后，一次性清除被打上标签的节点，可以减小频繁删除带来的性能负担。

* **实现过程：**

首先将`vLines`中的节点移除：

```java
@Query("MATCH (n:vLines) " +
    "WHERE n.name = $name " +
    "REMOVE n:vLines " +
    "SET n:deleteLine " +
    "RETURN n.name")
String deleteLineByPerciseName(String name);
```

再将该线路独有的站点从`vStations`中移除：

```java
@Query("MATCH (n:vStations) " +
       "WHERE NOT EXISTS((n)-[]->(:vLines)) " +
       "REMOVE n:vStations " +
       "SET n:deleteStation " +
       "RETURN n.name")
List<String> deleteStationWithNoLine();
```

最后返回结果，返回数据包含了被删除线路的名字，已经被连带删除的站点的名字：

```json
{
  "code": "00000",
  "msg": "成功",
  "data": {
    "line": "118路下行",
    "stations": [
      "新南天地(终点站)",
      "和平路口"
    ]
  }
}
```

**注：** 删除了数据之后，我们的其他功能并不会受到影响，只是读取的是删除之后的数据。这是因为我们对线路的访问都是基于`vLines`获取的，而不是在`vStations`中通过关系名查找。数据库的设计为我们的增删提供了便利。

* **拓展：** 我们使用标记删除的一个优势就是，数据不会被马上删除，因此我们可以有效的恢复数据而不造成任何影响。

  恢复数据的实现如下，只需要改变label的设置即可：

```java
@Query("MATCH (n:deleteLine) " +
"WHERE n.name = $name " +
"REMOVE n:deleteLine " +
"SET n:vLines " +
"RETURN n.name")
String restoreLineByPerciseName(String name);
```

```java
@Query("MATCH (n:deleteStation) " +
"WHERE EXISTS((n)-[]->({name: $lineName})) " +
"REMOVE n:deleteStation " +
"SET n:vStations " +
"RETURN n.name")
List<String> restoreStationInLine(String lineName);
```

<br>

### 20B.线路的更新

<br>

* **需求内容：** 将某条线路沿线的某个站点替换为另一个站点，不需要修改班次信息。

* **实现思路：** 替换站点需要考虑以下环节：
  * 找到原站点沿线的前一个站点和后一个站点
  * 将用来替换的站点与线路之间建立关系
  * 将用来替换的站点与前一个站点和后一个站点连接起来
  * 删除原站点与线路之间的关系
  * 删除原站点与前后站点之间的关系

* **实现过程：**

找到前一个站点和后一个站点：

```java
// 找到before的node
cypher = String.format("MATCH (n:vStations)-[r:vNEAR]->(m:vStations) WHERE m.myId='%s' AND r.name='%s' RETURN n", oldId, name);
result = session.run(cypher);

List<String> mapStrings = Neo4jUtil.getJsonStringFromNodeResult(result);
before = JSONObject.parseObject(mapStrings.get(0), Station.class);

// 找到after的node
cypher = String.format("MATCH (m:vStations)-[r:vNEAR]->(n:vStations) WHERE m.myId='%s' AND r.name='%s' RETURN n", oldId, name);
result = session.run(cypher);

List<String> mapStrings = Neo4jUtil.getJsonStringFromNodeResult(result);
after = JSONObject.parseObject(mapStrings.get(0), Station.class);
```

更新站点与线路之间的关系，这里需要对始发站和终点站单独考虑：

```java
// 更新与vLines关系
String type = lineRepository.deleteStationOfLine(oldId, name);
if ("begin".equals(type)) {
    lineRepository.addStationOfBeginLine(newId, name);
} else if ("end".equals(type)) {
    lineRepository.addStationOfEndLine(newId, name);
} else {
    lineRepository.addStationOfInLine(newId, name);
}
```

```java
// 添加与vLines节点的关系
@Query("MATCH (n:vStations {myId: $stationId}), (m:vLines {name: $lineName}) " +
       "WHERE EXISTS(m.directional) " +
       "CREATE (n)-[r:in]->(m) RETURN type(r)")
String addStationOfInLine(String stationId, String lineName);

@Query("MATCH (n:vStations {myId: $stationId}), (m:vLines {name: $lineName}) " +
       "WHERE EXISTS(m.directional) " +
       "CREATE (n)-[r:begin]->(m) RETURN type(r)")
String addStationOfBeginLine(String stationId, String lineName);

@Query("MATCH (n:vStations {myId: $stationId}), (m:vLines {name: $lineName}) " +
       "WHERE EXISTS(m.directional) " +
       "CREATE (n)-[r:end]->(m) RETURN type(r)")
String addStationOfEndLine(String stationId, String lineName);
```

更新站点与前后站点之间的关系，注意如果被替换的站点是始发站或是终点站，则before或after节点可能为空，因此需要特殊判定：

```java
// 更新与before、after关系
if (before != null) {
    stationRepository.addLineBeforeStation(before.getMyId(), newId, oldId, name);
    stationRepository.deleteLineBetweenStation(before.getMyId(), oldId, name);
}
if (after != null) {
    stationRepository.addLineAfterStation(after.getMyId(), newId, oldId, name);
    stationRepository.deleteLineBetweenStation(oldId, after.getMyId(), name);
}
```

```java
@Query("MATCH (n:vStations {myId: $id1})-[r:vNEAR {name: $line}]->(m:vStations {myId: $id2}) DELETE r")
void deleteLineBetweenStation(String id1, String id2, String line);

@Query("MATCH (n:vStations {myId: $before})-[r:vNEAR {name: $line}]->(s:vStations {myId: $oldId}),  (m:vStations {myId: $newId}) " +
       "WHERE EXISTS(m.name) " +
       "CREATE (n)-[r1:vNEAR {name: r.name, lineNumber: r.lineNumber, time: r.time, weight:r.weight}]->(m) " +
       "RETURN r1.name")
List<String> addLineBeforeStation(String before, String newId, String oldId, String line);

@Query("MATCH (s:vStations {myId: $oldId})-[r:vNEAR {name: $line}]->(m:vStations {myId: $after}),  (n:vStations {myId: $newId}) " +
       "WHERE EXISTS(n.name) " +
       "CREATE (n)-[r1:vNEAR {name: r.name, lineNumber: r.lineNumber, time: r.time, weight:r.weight}]->(m) " +
       "RETURN r1.name")
List<String> addLineAfterStation(String after, String newId, String oldId, String line);
```

**注：** 编写cypher语句的时候踩了一个坑，如果将：

```java
@Query("MATCH (s:vStations {myId: $oldId})-[r:vNEAR {name: $line}]->(m:vStations {myId: $after}),  (n:vStations {myId: $newId}) " +
       "WHERE EXISTS(n.name) " +
       "CREATE (n)-[r1:vNEAR {name: r.name, lineNumber: r.lineNumber, time: r.time, weight:r.weight}]->(m) " +
       "RETURN r1.name")
```

改为：

```java
@Query("CREATE (n {myId: $newId})-[r1:vNEAR {name: r.name, lineNumber: r.lineNumber, time: r.time, weight:r.weight}]->(m {myId: $after}) " +
       "RETURN r1.name")
```

则Neo4j会新建一个空结点，因此在create时需要先match才行。

