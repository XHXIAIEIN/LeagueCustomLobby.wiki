# lol-statstones​
永恒星碑

## 基础星碑个人最佳记录
```
​/lol-statstones​/v1​/profile-summary​/{puuid}
```

返回数据
```
[
    {
        "name": "摧毁建筑物",
        "category": "Goal_Common",
        "championId": 350,
        "value": "0",
        "imageUrl": "/lol-game-data/assets/ASSETS/Loadouts/StatStones/Categories/LCU/SS_Icon_Goal_Common_1.png"
    },
    {
        "name": "参与击杀",
        "category": "Support_Common",
        "championId": 350,
        "value": "0",
        "imageUrl": "/lol-game-data/assets/ASSETS/Loadouts/StatStones/Categories/LCU/SS_Icon_Support_Common_1.png"
    },
    {
        "name": "击杀史诗级野怪",
        "category": "Goal_Common",
        "championId": 350,
        "value": "0",
        "imageUrl": "/lol-game-data/assets/ASSETS/Loadouts/StatStones/Categories/LCU/SS_Icon_Goal_Common_1.png"
    }
]
```


## 指定英雄星碑数据
具有详细记录的数据，包括基础系列，第一系列，记录时间等
```
/lol-statstones/v1/featured-champion-statstones/{championItemId}
```



## 永恒星碑在哪些地图可生效
```
/lol-statstones/v1/statstones-enabled-queue-ids
```

| queuesId  | queuesName           |
| --------- | :-------------------- |
| 400       | 匹配模式               |
| 430       | 匹配模式               |
| 450       | 极地大乱斗             |
| 420       | 排位赛 单排/双排       |
| 440       | 排位赛 灵活排位	    |
| 700       | 冠军杯赛               |
 



