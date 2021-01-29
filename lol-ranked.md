# lol-ranked

排位数据

#### 当前赛段

```
await connection.request('GET', '/lol-ranked/v1/splits-config')
```

| seasons               |                  | 
| :-------------------- | :--------------- |
| currentSeasonId       |   当前赛季        | 
| currentSplitId        |   当前赛段        | 
| rewardInfoByRewardId  |   赛段奖励        | 


### 当前角色所有排位数据

包括单双排，灵活排，云顶之弈....
```
await connection.request('GET', '/lol-ranked/v1/current-ranked-stats')
```

#### queueMap

| queueMap              |                | 
| :-------------------- | :------------- |
| RANKED_SOLO_5x5       |   单双排        | 
| RANKED_FLEX_SR        |   灵活排        | 
| RANKED_TFT            |   云顶之弈      | 


#### RANKED

| RANKED_FLEX_SR                  |                         | 
| :------------------------------ | :--------------------- |
| previousSeasonAchievedTier      | 上个赛季段位            |
| previousSeasonAchievedDivision  | 上个赛季等级            |
| tier                            | 当前段位                |
| division                        | 当前等级                |
| wins                            | 胜场                    |
| losses                          | 败场                    |
| leaguePoints                    | 胜点                    |
| queueType                       | RANKED_FLEX_SR          |
| isProvisional                   | 是否为临时段位（定位赛）  |
| provisionalGameThreshold        | 定位赛场数阈值           |
| provisionalGamesRemaining       | 定位赛剩余场数           |    
