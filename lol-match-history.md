# lol-match-history

获取最近匹配的对局记录。

---

补充：为什么查不了战绩了？  
1. Riot官方更新了一部分端口，现在 `lol-match-history` 需要 http2 才可以访问，现有的连接器是不支持的。
2. 现在 LCU API 这边查战绩的端口似乎已经关闭了，只能在[Riot API](https://developer.riotgames.com/apis#match-v5/GET_getMatchIdsByPUUID)去获取，需先申请开发者密钥，仅限部分国际服。鹅国服这边，掌盟应该不会开放这个接口的吧？
3. 如果哪天又可以用了，当我没说。


## 获取某召唤师最近对局
```
await connection.request('GET', '/lol-match-history/v1/products/lol/{puuid}/matches')
```

## 最近对局记录

这里先指定最近的3场
```
/lol-match-history/v1/products/lol/current-summoner/matches?begIndex=0&endIndex=2`
```

拿到返回的JSON数据，进到这个路径里
```
history['games']['games']
```

这里就是英雄对局内的数据
```
participants[0]
```

对局时间 
```
['gameCreationDate']
```

英雄ID：根据ID再获取英雄名称 `/lol-champ-select/v1/grid-champions/{championId}` 然后获取 `name` 
```
['participants'][0]['championId']
```

胜负 "Win" or "Fail"
```
['participants'][0]['stats']['win']
```

KDA
```
['participants'][0]['stats']['kills']
['participants'][0]['stats']['deaths']
['participants'][0]['stats']['assists']
```

## 最近10场对局的金币经济
```
summoner = await connection.request('GET', '/lol-summoner/v1/current-summoner')
summoner = await summoner.json()

history = await connection.request('GET', f"/lol-match-history/v1/products/lol/{summoner['puuid']}/matches")
history = await history.json()

goldEarned = []

for x in range(10):
    goldEarned.append(history['games']['games'][x]['participants'][0]['stats']['goldEarned'])

print(goldEarned)
```

## 获取近期游戏的玩家

```
await connection.request('GET', '/lol-match-history/v1/recently-played-summoners')
```

