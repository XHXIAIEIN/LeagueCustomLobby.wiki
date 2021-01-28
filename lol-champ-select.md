# lol-champ-select

在英雄选择页面中调用的API


## 英雄数据

根据 `championId` 查看指定的英雄选择状态，例如角色定位、是否可选，是否免费轮换，是否已拥有，成就等级...
```
await connection.request('GET', '/lol-champ-select/v1/grid-champions/{championId}')
```

