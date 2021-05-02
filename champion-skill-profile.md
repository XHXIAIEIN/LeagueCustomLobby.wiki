# 读取英雄技能

```python
from urllib import request
import json

version = '11.9.1'
languages = 'zh_CN'
url = f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{languages}/champion.json"

print(url)

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

champion_data = fetch_data(url)
champion_list = [ e for e in champion_data['data']]

champion = champion_list[0]
data = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{languages}/champion/{champion}.json")

result= [{ 
    'id': spells['id'], 
    'name': spells['name'], 
    'description': spells['description'], 
    } for spells in data['data'][champion]['spells']]

print(result)

# filename = f"D:\\champion_{languages}_{champion}.txt"
# with open(filename, 'w') as f:
#     json.dump(result, f)
```

### Aatrox 

| id      | zh_CN    | zh_TW    | en_US            |  
| :------ | :------- | :------- | :--------------- |  
| AatroxQ | 暗裔利刃 | 冥血邪劍 | The Darkin Blade |  
| AatroxW | 恶火束链 | 冥府血鏈 | Infernal Chains  |  
| AatroxE | 暗影冲决 | 冥影衝鋒 | Umbral Dash      |  
| AatroxR | 大灭     | 劍魔滅世 | World Ender      |  


