# lol-match-history

获取最近匹配的对局记录。


## 最近对局记录

```
await connection.request('GET', '/lol-match-history/v1/products/lol/{puuid}/matches')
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

