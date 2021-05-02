# 读取英雄技能

```python
from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.9.1'
languages = ['zh_CN', 'zh_TW', 'en_US']

champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")

for x in range(4):
    for lang in languages:
        champion = [e for e in champion_list['data']][x]
        champion_data = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{lang}/champion/{champion}.json")
        spells_data = champion_data['data'][champion]['spells']

        for i in range(len(spells_data)):
            if len(spells_list) < len(spells_data): 
                spells_list.append({"id": spells_data[i]['id']}) 
            spells_list[i][f"{lang}"] = spells_data[i]['name']

        filename = f"D:\\WindowsTemp\\USER\\XHXIAIEIN\\Desktop\\spells_{champion}.txt"
        with open(filename, 'w') as f:
            json.dump(spells_list, f)

```

### Aatrox 
| id      | zh_CN    | zh_TW    | en_US            |  
| :------ | :------- | :------- | :--------------- |  
| AatroxQ | 暗裔利刃 | 冥血邪劍 | The Darkin Blade |  
| AatroxW | 恶火束链 | 冥府血鏈 | Infernal Chains  |  
| AatroxE | 暗影冲决 | 冥影衝鋒 | Umbral Dash      |  
| AatroxR | 大灭     | 劍魔滅世 | World Ender      |  

### Ahri  
| id                 | zh_CN    |  zh_TW  | en_US            |
| :----------------- | :------- |  :----- | :--------------- |
| AhriOrbofDeception | 欺诈宝珠 |  幻玉   | Orb of Deception |
| AhriFoxFire        | 妖异狐火 |  魅火   | Fox-Fire         |
| AhriSeduce         | 魅惑妖术 |  傾城   | Charm            |
| AhriTumble         | 灵魄突袭 |  飛仙   | Spirit Rush      |

### Akali
| id     | zh_CN                 | zh_TW      | en_US             |
|:-------|:----------------------|:-----------|:------------------|
| AkaliQ | 我流奥义！寒影         | 落擲苦無   | Five Point Strike |
| AkaliW | 我流奥义！霞阵         | 暮光朦影   | Twilight Shroud   |
| AkaliE | 我流奥义！隼舞         | 離群手裡劍 | Shuriken Flip     |
| AkaliR | 我流秘奥义！表里杀缭乱 | 無瑕追擊   | Perfect Execution |