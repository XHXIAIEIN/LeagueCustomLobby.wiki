# lol-lobby

在房间内可以使用的API请求。


## 获取当前房间数据
包括地图模式，双方队伍成员信息。主要用来获取 `summonerId` 
```
await connection.request('GET', '/lol-lobby/v2/lobby')
```

## 获取地图数据
包括地图模式，双方队伍成员信息。主要用来获取 `queueId`   `maxPartySize` 
```
await connection.request('GET', '/lol-lobby/v1/parties/gamemode')
```

## 切换队伍
如果你在左边队伍，就会加入到右边。如果你在右边队伍，就会加入左边。

```
await connection.request('POST', '/lol-lobby/v1/lobby/custom/switch-teams')
```

## 邀请玩家
邀请 `summonerId` 玩家。
```
await connection.request('POST', '​/lol-lobby/v2/lobby/members/{summonerId}/grant-invite')
```

## 取消邀请
取消邀请 `summonerId` 玩家。
```
await connection.request('POST', '/lol-lobby/v2/lobby/members/{summonerId}/revoke-invite')
```

## 踢出玩家
将指定的 `summonerId` 玩家踢出房间。
```
await connection.request('POST', '​/lol-lobby​/v2​/lobby​/members​/{summonerId}​/kick')
```

## 给予权限
给予指定 `summonerId` 的成员，赋予房间权限。
```
await connection.request('POST', '/lol-lobby/v2/lobby/members/{summonerId}/promote')
```

### 进入英雄选择阶段
仅自定义对局
```python
await connection.request('POST', '/lol-lobby/v1/lobby/custom/start-champ-select')
```

### 开始寻找对局
仅匹配模式（包括征召模式）。
```python
await connection.request('POST', '/lol-lobby/v2/lobby/matchmaking/search')
```

### 取消寻找对局
```python
await connection.request('DELETE', '/lol-lobby/v2/lobby/matchmaking/search')
```



---


### 是否允许添加电脑玩家

```
await connection.request('GET', '/lol-lobby/v2/lobby/custom/bots-enabled')
```

### 可添加的电脑玩家列表

```python
await connection.request('GET', '/lol-lobby/v2/lobby/custom/available-bots')
```

#### championId 

| championId    | EN		        | CN                     | 
| :------------ | :-------------------- | :--------------------  | 
| 1  	        | Annie			|  黑暗之女		 | 
| 3	        | Galio			|  正义巨像		 | 
| 8	        | Vladimir		|  猩红收割者             | 
| 10	        | Kayle			|  正义天使		 | 
| 11	        | Master Yi		|  无极剑圣		 | 
| 12	        | Alistar		|  牛头酋长		 | 
| 13	        | Ryze			|  符文法师		 | 
| 15	        | Sivir			|  战争女神		 | 
| 16	        | Soraka		|  众星之子		 | 
| 18	        | Tristana		|  麦林炮手		 | 
| 19	        | Warwick		|  祖安怒兽		 | 
| 21	        | Miss Fortune         	|  赏金猎人		 | 
| 22	        | Ashe			|  寒冰射手		 | 
| 24	        | Jax			|  武器大师		 | 
| 25	        | Morgana		|  堕落天使		 | 
| 26	        | Zilean		|  时光守护者	         | 
| 30	        | Karthus		|  死亡颂唱者	         | 
| 31	        | Cho'Gath		|  虚空恐惧		 | 
| 32	        | Amumu			|  殇之木乃伊	         | 
| 33	        | Rammus		|  披甲龙龟		 | 
| 36	        | Dr. Mundo		|  祖安狂人		 | 
| 44	        | Taric			|  瓦洛兰之盾	         | 
| 45	        | Veigar		|  邪恶小法师	         | 
| 48	        | Trundle		|  巨魔之王		 | 
| 51	        | Caitlyn		|  皮城女警		 | 
| 53	        | Blitzcrank	        |  蒸汽机器人	         | 
| 54	        | Malphite		|  熔岩巨兽		 | 
| 58	        | Renekton		|  荒漠屠夫		 | 
| 62	        | Wukong		|  齐天大圣		 | 
| 63	        | Brand			|  复仇焰魂		 | 
| 69	        | Cassiopeia	        |  魔蛇之拥		 | 
| 75	        | Nasus			|  沙漠死神		 | 
| 76	        | Nidalee		|  狂野女猎手	         | 
| 77	        | Udyr			|  兽灵行者		 | 
| 81	        | Ezreal		|  探险家		 | 
| 86	        | Garen		        |  德玛西亚之力           | 
| 89	        | Leona			|  曙光女神		 | 
| 96	        | Kog'Maw		|  深渊巨口		 | 
| 98	        | Shen			|  暮光之眼		 | 
| 99	        | Lux			|  光辉女郎		 | 
| 102	        | Shyvana		|  龙血武姬		 | 
| 104	        | Graves		|  法外狂徒		 | 
| 115	        | Ziggs			|  爆破鬼才		 | 
| 122	        | Darius		|  诺克萨斯之手           | 
| 143	        | Zyra			|  荆棘之兴		 | 
| 236	        | Lucian		|  圣枪游侠	         | 		


#### botDifficulty

| botDifficulty   |            |
| :-------------- | :--------- |
| NONE            |            |
| TUTORIAL        |            |
| INTRO           |  入门      |
| EASY            |  新手      |
| MEDIUM          |  一般      |
| HARD            |            |
| UBER            |            |


### 添加电脑玩家

```python
bots = {"championId": 25, "botDifficulty": "MEDIUM", "teamId": "200"}
await connection.request('POST', '/lol-lobby/v1/lobby/custom/bots', data=bots)
```

| 参数          | 描述                                  |
|:--------------| :----------------------------------- |
| championId    | 英雄ID，参考上方列表                   |
| botDifficulty | 电脑难度。国服只有EASY                 |
| teamId        | 队伍编号。左边蓝队 100， 右边红队 200   | 


---





### 选位

```python
position = {"firstPreference": "BOTTOM", "secondPreference": "MIDDLE"}
await connection.request('PUT', '/lol-lobby/v2/lobby/members/localMember/position-preferences', data=position)
```

| position preferences   |           |
| :--------------------  | :-------- |
| UNSELECTED             |  未选择   |
| FILL                   |  补位     |
| UTILITY                |  辅助     |
| TOP                    |  上路     |
| JUNGLE                 |  打野     |
| MIDDLE                 |  中路     |
| BOTTOM                 |  下路     |


### 对局匹配状态

```python
await connection.request('GET', '/lol-lobby/v2/lobby/matchmaking/search-state')
```

| search state           |                  |
| :--------------------  | :--------------  |
| Invalid                |  未开始           |
| Searching              |  正在寻找对局     |
| Found                  |  找到对局         |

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

