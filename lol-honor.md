# lol honor

荣誉等级

```python
await connection.request('GET', f'/lol-honor-v2/v1/profile')
```

返回结果:  
你已达到了{honorLevel} 级荣誉前的第 {checkpoint} 个里程点。
```
{
  "checkpoint": 0,
  "honorLevel": 0,
  "rewardsLocked": true
}
```
