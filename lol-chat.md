# lol-chat

# 获取房间内最新一条消息
```
/lol-chat/v1/conversations
```

返回数据
```json
[
	{
	    "gameName": "",
	    "gameTag": "",
	    "id": "",
	    "inviterId": "",
	    "isMuted": false,
	    "lastMessage":
	    {
	        "body": "你好",
	        "fromId": "",
	        "fromPid": "",
	        "fromSummonerId": 0,
	        "id": "",
	        "isHistorical": false,
	        "timestamp": "2021-02-01T09:17:17.662Z",
	        "type": "chat"
	    },
	    "name": "",
	    "password": "",
	    "pid": "",
	    "targetRegion": "",
	    "type": "championSelect",
	    "unreadMessageCount": 0
	}
]
```

主要是获取这几个信息
- id  信息的ID，作为其他API的参数。
- lastMessage['body'] 消息主体，就是具体发了什么内容。
- lastMessage['fromSummonerId'] 是哪位召唤师发送的消息，这里获得的是 `SummonerId` ，而不是召唤师名称。
- lastMessage['timestamp'] 发送时间。这个时间戳是已经被格式化的毫秒级时间戳。可以用 `new Date()` 将 `strtime` 转换成 `Unix timestamp`



