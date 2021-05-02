# 读取英雄技能

```python
from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.9.1'
languages = ['zh_CN', 'zh_TW', 'en_US']

champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")

from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.9.1'
languages = ['en_US', 'zh_CN', 'zh_TW','zh_MY', 'ja_JP']

champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")
spells_list = []

for x in range(4):
    spells_list = []
    champion = [e for e in champion_list['data']][x]
    for lang in languages:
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

用 [json-to-markdown-table](https://kdelmonte.github.io/json-to-markdown-table/) 转换成表格：  

### Aatrox 

| id      | en_US            | zh_CN    | zh_TW    | zh_MY    | ja_JP    |
|:--------|:-----------------|:---------|:---------|:---------|:---------|
| AatroxQ | The Darkin Blade | 暗裔利刃 | 冥血邪劍 | 冥血邪剑 | ダーキンブレード |
| AatroxW | Infernal Chains  | 恶火束链 | 冥府血鏈 | 冥府血链 | 炎獄の鎖  |
| AatroxE | Umbral Dash      | 暗影冲决 | 冥影衝鋒 | 冥影冲锋 | 影進撃   |
| AatroxR | World Ender      | 大灭     | 劍魔滅世 | 剑魔灭世 | ワールドエンダー |

### Ahri  
| id                 | en_US            | zh_CN    | zh_TW | zh_MY | ja_JP     |
|:-------------------|:-----------------|:---------|:------|:------|:----------|
| AhriOrbofDeception | Orb of Deception | 欺诈宝珠 | 幻玉  | 幻玉  | 幻惑のオーブ  |
| AhriFoxFire        | Fox-Fire         | 妖异狐火 | 魅火  | 魅火  | フォックスファイア |
| AhriSeduce         | Charm            | 魅惑妖术 | 傾城  | 倾城  | チャーム      |
| AhriTumble         | Spirit Rush      | 灵魄突袭 | 飛仙  | 飞仙  | スピリットラッシュ |

### Akali  

| id     | en_US             | zh_CN                 | zh_TW      | zh_MY      | ja_JP      |
|:-------|:------------------|:----------------------|:-----------|:-----------|:-----------|
| AkaliQ | Five Point Strike | 我流奥义！寒影         | 落擲苦無   | 落掷苦无   | 五連苦無   |
| AkaliW | Twilight Shroud   | 我流奥义！霞阵         | 暮光朦影   | 暮光朦影   | 黄昏の帳    |
| AkaliE | Shuriken Flip     | 我流奥义！隼舞         | 離群手裡劍 | 离群手里剑 | 翻身手裏剣 |
| AkaliR | Perfect Execution | 我流秘奥义！表里杀缭乱 | 無瑕追擊   | 无瑕追击   | 完遂       |


