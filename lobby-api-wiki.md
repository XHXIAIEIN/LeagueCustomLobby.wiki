# lol-lobby


## 常规操作

### 切换队伍

换队有什么好解释的。如果你在左边队伍，就会切换到右边。如果你在右边队伍，就会切换到左边。

```
await connection.request('POST', '/lol-lobby/v1/lobby/custom/switch-teams')
```


## bot 电脑玩家

### 是否允许添加电脑玩家

```
/lol-lobby/v2/lobby/custom/bots-enabled
```

### 可添加的电脑玩家列表

```python
/lol-lobby/v2/lobby/custom/available-bots
```

**返回结果**
```
[
  {"active":true,"botDifficulties":["EASY"],"id":1,"name":"黑暗之女"},
  {"active":true,"botDifficulties":["EASY"],"id":3,"name":"正义巨像"},
  {"active":true,"botDifficulties":["EASY"],"id":8,"name":"猩红收割者"},
  {"active":true,"botDifficulties":["EASY"],"id":10,"name":"正义天使"},
  {"active":true,"botDifficulties":["EASY"],"id":11,"name":"无极剑圣"},
  {"active":true,"botDifficulties":["EASY"],"id":12,"name":"牛头酋长"},
  {"active":true,"botDifficulties":["EASY"],"id":13,"name":"符文法师"},
  {"active":true,"botDifficulties":["EASY"],"id":15,"name":"战争女神"},
  {"active":true,"botDifficulties":["EASY"],"id":16,"name":"众星之子"},
  {"active":true,"botDifficulties":["EASY"],"id":18,"name":"麦林炮手"},
  {"active":true,"botDifficulties":["EASY"],"id":19,"name":"祖安怒兽"},
  {"active":true,"botDifficulties":["EASY"],"id":21,"name":"赏金猎人"},
  {"active":true,"botDifficulties":["EASY"],"id":22,"name":"寒冰射手"},
  {"active":true,"botDifficulties":["EASY"],"id":24,"name":"武器大师"},
  {"active":true,"botDifficulties":["EASY"],"id":25,"name":"堕落天使"},
  {"active":true,"botDifficulties":["EASY"],"id":26,"name":"时光守护者"},
  {"active":true,"botDifficulties":["EASY"],"id":30,"name":"死亡颂唱者"},
  {"active":true,"botDifficulties":["EASY"],"id":31,"name":"虚空恐惧"},
  {"active":true,"botDifficulties":["EASY"],"id":32,"name":"殇之木乃伊"},
  {"active":true,"botDifficulties":["EASY"],"id":33,"name":"披甲龙龟"},
  {"active":true,"botDifficulties":["EASY"],"id":36,"name":"祖安狂人"},
  {"active":true,"botDifficulties":["EASY"],"id":44,"name":"瓦洛兰之盾"},
  {"active":true,"botDifficulties":["EASY"],"id":45,"name":"邪恶小法师"},
  {"active":true,"botDifficulties":["EASY"],"id":48,"name":"巨魔之王"},
  {"active":true,"botDifficulties":["EASY"],"id":51,"name":"皮城女警"},
  {"active":true,"botDifficulties":["EASY"],"id":53,"name":"蒸汽机器人"},
  {"active":true,"botDifficulties":["EASY"],"id":54,"name":"熔岩巨兽"},
  {"active":true,"botDifficulties":["EASY"],"id":58,"name":"荒漠屠夫"},
  {"active":true,"botDifficulties":["EASY"],"id":62,"name":"齐天大圣"},
  {"active":true,"botDifficulties":["EASY"],"id":63,"name":"复仇焰魂"},
  {"active":true,"botDifficulties":["EASY"],"id":69,"name":"魔蛇之拥"},
  {"active":true,"botDifficulties":["EASY"],"id":75,"name":"沙漠死神"},
  {"active":true,"botDifficulties":["EASY"],"id":76,"name":"狂野女猎手"},
  {"active":true,"botDifficulties":["EASY"],"id":77,"name":"兽灵行者"},
  {"active":true,"botDifficulties":["EASY"],"id":81,"name":"探险家"},
  {"active":true,"botDifficulties":["EASY"],"id":86,"name":"德玛西亚之力"},
  {"active":true,"botDifficulties":["EASY"],"id":89,"name":"曙光女神"},
  {"active":true,"botDifficulties":["EASY"],"id":96,"name":"深渊巨口"},
  {"active":true,"botDifficulties":["EASY"],"id":98,"name":"暮光之眼"},
  {"active":true,"botDifficulties":["EASY"],"id":99,"name":"光辉女郎"},
  {"active":true,"botDifficulties":["EASY"],"id":102,"name":"龙血武姬"},
  {"active":true,"botDifficulties":["EASY"],"id":104,"name":"法外狂徒"},
  {"active":true,"botDifficulties":["EASY"],"id":115,"name":"爆破鬼才"},
  {"active":true,"botDifficulties":["EASY"],"id":122,"name":"诺克萨斯之手"},
  {"active":true,"botDifficulties":["EASY"],"id":143,"name":"荆棘之兴"},
  {"active":true,"botDifficulties":["EASY"],"id":236,"name":"圣枪游侠"}
]
```

### 添加电脑玩家

```python
bot = { "championId": 25, "botDifficulty": "EASY", "teamId": "200" }
await connection.request('post', '/lol-lobby/v1/lobby/custom/bots', data=bot)
```

**参数解释**

| 参数          | 描述                                  |
|:--------------| :----------------------------------- |
| championId    | 英雄ID，参考上方列表                   |
| botDifficulty | 电脑难度。国服只有EASY                 |
| teamId        | 队伍编号。左边蓝队 100， 右边红队 200   | 


---


## 监听事件

`event_types` 有3种监听模式，分别是监听事件创建、事件状态更新、以及事件关闭的动作。

- CREATE
- UPDATE
- DELETE

以监听 `/lol-lobby/v2/lobby` 简单举例：  

- CREATE 创建房间时触发
- UPDATE 房间状态发生改变时触发，例如添加队友，换位，更改模式，开始游戏，更改邀请权限等..   
- DELETE 房间被关闭时触发


### 创建房间

创建房间时，会触发这个事件

```python
@connector.ws.register('/lol-lobby/v2/lobby', event_types=('CREATE',))
async def icon_changed(connection, event):
    print(f'The summoner {event.data["localMember"]["summonerName"]} created a lobby.')
```



