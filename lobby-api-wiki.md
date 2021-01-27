# lol-lobby

在房间内可以使用的API请求。


## 获取当前房间数据

```
/lol-lobby/v2/lobby
```

## bot 电脑玩家

### 是否允许添加电脑玩家

```
/lol-lobby/v2/lobby/custom/bots-enabled
```

### 可添加的电脑玩家列表

```python
await connection.request('GET', '/lol-lobby/v2/lobby/custom/available-bots')
```

#### championId 
| championId  | CN              | EN		        |	
| :---- | :-------------------- | :-------------------- |	
| 1	| 黑暗之女		| Annie			|	
| 3	| 正义巨像		| Galio			|	
| 8	| 猩红收割者             | Vladimir		|	
| 10	| 正义天使		| Kayle			|	
| 11	| 无极剑圣		| Master Yi		|	
| 12	| 牛头酋长		| Alistar		|	
| 13	| 符文法师		| Ryze			|	
| 15	| 战争女神		| Sivir			|	
| 16	| 众星之子		| Soraka		|	
| 18	| 麦林炮手		| Tristana		|	
| 19	| 祖安怒兽		| Warwick		|	
| 21	| 赏金猎人		| Miss Fortune		|	
| 22	| 寒冰射手		| Ashe			|	
| 24	| 武器大师		| Jax			|	
| 25	| 堕落天使		| Morgana		|	
| 26	| 时光守护者		| Zilean		|	
| 30	| 死亡颂唱者		| Karthus		|	
| 31	| 虚空恐惧		| Cho'Gath		|	
| 32	| 殇之木乃伊		| Amumu			|	
| 33	| 披甲龙龟		| Rammus		|	
| 36	| 祖安狂人		| Dr. Mundo		|	
| 44	| 瓦洛兰之盾		| Taric			|	
| 45	| 邪恶小法师		| Veigar		|	
| 48	| 巨魔之王		| Trundle		|	
| 51	| 皮城女警		| Caitlyn		|	
| 53	| 蒸汽机器人		| Blitzcrank		|	
| 54	| 熔岩巨兽		| Malphite		|	
| 58	| 荒漠屠夫		| Renekton		|	
| 62	| 齐天大圣		| Wukong		|	
| 63	| 复仇焰魂		| Brand			|	
| 69	| 魔蛇之拥		| Cassiopeia		|	
| 75	| 沙漠死神		| Nasus			|	
| 76	| 狂野女猎手		| Nidalee		|	
| 77	| 兽灵行者		| Udyr			|	
| 81	| 探险家		        | Ezreal		|	
| 86	| 德玛西亚之力           | Garen		      |	
| 89	| 曙光女神		| Leona			|	
| 96	| 深渊巨口		| Kog'Maw		|	
| 98	| 暮光之眼		| Shen			|	
| 99	| 光辉女郎		| Lux			|	
| 102	| 龙血武姬		| Shyvana		|	
| 104	| 法外狂徒		| Graves		|	
| 115	| 爆破鬼才		| Ziggs			|	
| 122	| 诺克萨斯之手	        | Darius		|	
| 143	| 荆棘之兴		| Zyra			|	
| 236	| 圣枪游侠		| Lucian		|		

#### botDifficulty

| botDifficulty   |            |
| :-------------- | :--------- |
| NONE            |            |
| INTRO           |            |
| TUTORIAL        |  入门      |
| EASY            |  新手      |
| MEDIUM          |  一般      |
| HARD            |            |
| UBER            |            |

```

### 添加电脑玩家

```python
bots = {"championId": 25, "botDifficulty": "MEDIUM", "teamId": "200"}
await connection.request('POST', '/lol-lobby/v1/lobby/custom/bots', data=bots)
```

**参数解释**

| 参数          | 描述                                  |
|:--------------| :----------------------------------- |
| championId    | 英雄ID，参考上方列表                   |
| botDifficulty | 电脑难度。国服只有EASY                 |
| teamId        | 队伍编号。左边蓝队 100， 右边红队 200   | 


## 切换队伍

如果你在左边队伍，就会加入到右边。如果你在右边队伍，就会加入左边。

```
await connection.request('POST', '/lol-lobby/v1/lobby/custom/switch-teams')
```


### 进入英雄选择阶段

```python
await connection.request('POST', '/lol-lobby/v1/lobby/custom/start-champ-select')
```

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


---


## 获取自定义对局列表

可以读取到目前大厅内所有自定义房间
```
/lol-lobby/v1/custom-games
```

## 当前房间模式
只有匹配模式才能调用此接口，自定义对局无法使用

```
/lol-lobby/v1/parties/gamemode
```

| gamemode            |                  |
| :-----------------  | :--------------- |
| botDifficulty       |                  |
| gameCustomization   | 
| gameType            | 
| maxPartySize        | 
| queueId             | 


## 当前房间模式

