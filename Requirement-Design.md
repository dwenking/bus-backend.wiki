# 需求选择与实现

<br>

## 13.查询两条线路重复的站点名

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

**对初步思路的思考：**
这一方法先找到所有途径站点的所有相关信息，再取这些信息中的ID算交集，最后还要利用ID交集中的ID找出站点的其他信息，实际上中间有些获取的信息没有什么必要，考虑改进的过程中我发现实际上只需要依据cypher就能直接实现这个需求，改进后的实现如下。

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

## 14.查询换乘线路，换乘线路数即线路停靠的所有站台停靠其他线路的数量的总和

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

## 15.根据连接两个相邻站台之间线路数量排序两个相邻站台

<br>

- 输入：无
- 输出：两个**相邻**站台之间线路数量最多的前15组相邻站台

- **实现思路：**

  cypher语句实现即可，station1和station2分别是两个站点，number是这组站点之间线路数量

```cypher
MATCH (n:vStations)-[r]->(m:vStations) with n as station1, m as station2, count(r) as number 
order by number DESC limit 15 return station1,station2,number
```

<br>

## 16.根据站点数量对线路进行排序

<br>

- 输入：无
- 输出：站点数量最多的前15条线路
- **实现思路：**

  cypher语句实现即可，routename是线路名称，number是该线路的站点数量

```cypher
MATCH (n:vStations)-[]->(l:vLines) with l.name as routename, count(n.myId) as number 
order by number DESC limit 15 return routename,number
```

<br>

## 17.根据运行时间对线路进行排序

<br>

- 输入：无
- 输出：运行时间最长的前15条线路，要求**根据班次时间**计算
- **实现思路：**
  1.  在数据库设计时，我们在相邻的两个站点之间设置了关系vNear，并且在这个vNear关系上设置了这组相邻站点间的线路名称name、以及在这条线路上两站之间相隔的时间time；
  2.  cypher语句实现即可，使用sum函数累加线路上所有相邻站点的时间和。

```cypher
MATCH (n:vStations)-[r:vNEAR]->(m:vStations) with r.name as routename, sum(r.time) as runtime 
RETURN routename,runtime order by runtime DESC limit(15)
```

<br>

## 18.计算某条线路(带方向)的非重复系数

<br>

- 输入：区分方向的一条线路名称
- 输出：该线路的非重复系数，一条线路的非重复系数则是线路沿线所有**相邻站台**间的非重复系数的平均。
- **实现思路：**
  1.  根据线路名字找到途径的所有站点，保存在stations中；
  2.  遍历所有相邻站点，用findDirectPathWithDirection函数找出相邻站点之间的线路数量，注意要**根据站点ID**寻找站点间的线路，并且站点间**存在方向**；
  3.  计算所有相邻站点间的非重复系数，用列表nums存储，注意是**相邻站点间**；
  4.  计算所有非重复系数的平均值，结果保存在average中，注意保留两位小数。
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
        //用nums存储每两个站点之间的非重复系数，根据id查找站点间的线路，并且区分方向
        List<Double> nums = new ArrayList<>();
        for (int i = 0; i < cnt - 1; i++) {
            String id1 = stations.get(i).getMyId();
            String id2 = stations.get(i + 1).getMyId();
            int routes = this.findDirectPathWithDirection(id1, id2);
            nums.add(1.0 / routes);
        }
        //用reduce函数求非重复系数和
        Double average = nums.stream().reduce(Double::sum).orElse(0.0);
        //求平均非重复系数并保留两位小数
        average = average / (cnt - 1);
        DecimalFormat df = new DecimalFormat("0.00");
        res.put("lineName", routeName);
        res.put("number", df.format(average));
        return res;
    }

	// 方向从id1到id2，两站点间的线路数量
    public int findDirectPathWithDirection(String id1, String id2) {
        int cnt = 0;
        // 根据id查找途径该站点的线路
        List<String> routesName1 = stationRepository.findLineByStationId(id1);
        List<String> routesName2 = stationRepository.findLineByStationId(id2);
        List<String> commonRoutes = new ArrayList<>(CollectionUtils.intersection(routesName1, routesName2));
        for (String route : commonRoutes) {
            StationLine stationLine = this.findStationOfLineByPreciseName(route);
            List<Station> stationList = stationLine.getStations();
            Integer indx1 = -1;
            Integer indx2 = -1;
            for (int i = 0; i < stationList.size(); i++) {
                if (stationList.get(i).getMyId().equals(id1)) {
                    indx1 = i;
                }
                if (stationList.get(i).getMyId().equals(id2)) {
                    indx2 = i;
                }
            }
            // 从id1到id2，线路数加1
            if (indx1 < indx2) {
                cnt++;
            }
        }
        return cnt;
    }
```

