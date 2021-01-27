# ingame API

顾名思义，就是只能在游戏对局运行时，才可以访问的API：


# Swagger

你可以使用 [Swagger](https://inspector.swagger.io/builder) 并导入 API 列表，得到所有客户端的访问接口，这样会非常方便调试。

Swagger v2 
```
https://127.0.0.1:2999/swagger/v2/swagger.json
```

OpenAPI v3
```
https://127.0.0.1:2999/swagger/v3/openapi.json
```


# 游戏数据

获取对局中，所有玩家的英雄数据。等级、属性、技能、装备、符文、事件、地图数据等...

```
https://localhost:2999/liveclientdata/allgamedata
```


# 地图模式

得到当前的地图模式，

```
https://127.0.0.1:2999/liveclientdata/gamestats
```
| 返回参数     | 
| :---------- |
| gameMode    | 
| gameTime    | 
| mapName     |
| mapNumber   |  
| mapTerrain  |
```


