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

for x in range(2):
    spells_list = []
    champion = [e for e in champion_list['data']][x]
    
    for lang in languages:
        champion_data = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{lang}/champion/{champion}.json")
        spells_data = champion_data['data'][champion]

        if len(spells_list) < 1:
            spells_list.append({'id': 'passive'})
        
        spells_list[0][f"{lang}"] = spells_data['passive']['name']

        for i in range(len(spells_data['spells'])):
            if len(spells_list) <= len(spells_data['spells']): 
                spells_list.append({"id": spells_data['spells'][i]['id']}) 
            spells_list[i+1][f"{lang}"] = spells_data['spells'][i]['name']
    
    result.append(spells_list)

filename = f"D:\\WindowsTemp\\USER\\XHXIAIEIN\\Desktop\\spells.txt"
with open(filename, 'w') as f:
    json.dump(result, f)
```
  
  
用 [json-to-markdown-table](https://kdelmonte.github.io/json-to-markdown-table/) 转换成表格：  
  
  
### Aatrox 

| id      | en_US            | zh_CN    | zh_TW    | zh_MY    | ja_JP    |
|:--------|:-----------------|:---------|:---------|:---------|:---------|
| Deathbringer Stance | passive | 死兆の構え    | 赐死剑气  | 冥使剑姿  | 冥使劍姿  |
| The Darkin Blade    | AatroxQ | ダーキンブレード | 暗裔利刃  | 冥血邪剑  | 冥血邪劍  |
| Infernal Chains     | AatroxW | 炎獄の鎖     | 恶火束链  | 冥府血链  | 冥府血鏈  |
| Umbral Dash         | AatroxE | 影進撃      | 暗影冲决  | 冥影冲锋  | 冥影衝鋒  |
| World Ender         | AatroxR | ワールドエンダー | 大灭    | 剑魔灭世  | 劍魔滅世  |

### Ahri  
| id                 | en_US            | zh_CN    | zh_TW | zh_MY | ja_JP     |
|:-------------------|:-----------------|:---------|:------|:------|:----------|
| Essence Theft    | passive            | 生気吸引      | 摄魂夺魄  | 销魂    | 銷魂    |
| Orb of Deception | AhriOrbofDeception | 幻惑のオーブ    | 欺诈宝珠  | 幻玉    | 幻玉    |
| Fox-Fire         | AhriFoxFire        | フォックスファイア | 妖异狐火  | 魅火    | 魅火    |
| Charm            | AhriSeduce         | チャーム      | 魅惑妖术  | 倾城    | 傾城    |
| Spirit Rush      | AhriTumble         | スピリットラッシュ | 灵魄突袭  | 飞仙    | 飛仙    |

### Akali  

| id     | en_US             | zh_CN                 | zh_TW      | zh_MY      | ja_JP      |
|:-------|:------------------|:----------------------|:-----------|:-----------|:-----------|
| Assassin's Mark   | passive | 刺客の刻印 | 我流忍法！潜龙印    | 刺客印记  | 刺客印記  |
| Five Point Strike | AkaliQ  | 五連苦無  | 我流奥义！寒影     | 落掷苦无  | 落擲苦無  |
| Twilight Shroud   | AkaliW  | 黄昏の帳  | 我流奥义！霞阵     | 暮光朦影  | 暮光朦影  |
| Shuriken Flip     | AkaliE  | 翻身手裏剣 | 我流奥义！隼舞     | 离群手里剑 | 離群手裡劍 |
| Perfect Execution | AkaliR  | 完遂    | 我流秘奥义！表里杀缭乱 | 无瑕追击  | 無瑕追擊  |

### Alistar
| id           | en_US         | zh_CN    | zh_TW    | zh_MY    | ja_JP     |
|:-------------|:--------------|:---------|:---------|:---------|:----------|
| Triumphant Roar  | passive       | 戦士の咆哮 | 凯旋怒吼  | 胜利怒吼  | 勝利怒吼  |
| Pulverize        | Pulverize     | 圧砕    | 大地粉碎  | 大地粉碎  | 大地粉碎  |
| Headbutt         | Headbutt      | 頭突き   | 野蛮冲撞  | 野蛮冲撞  | 野蠻衝撞  |
| Trample          | AlistarE      | 踏破    | 践踏    | 蛮牛之力  | 蠻牛之力  |
| Unbreakable Will | FerociousHowl | 不屈の意志 | 坚定意志  | 坚定意志  | 堅定意志  |

### Amumu  

| id                 | en_US                  | zh_CN        | zh_TW      | zh_MY      | ja_JP       |
|:-------------------|:-----------------------|:-------------|:-----------|:-----------|:------------|
| Cursed Touch           | passive            | 呪いの手       | 诅咒之触   | 诅咒之触  | 詛咒之觸  |
| Bandage Toss           | BandageToss        | 絡みつく包帯     | 绷带牵引   | 绷带牵引  | 繃帶牽引  |
| Despair                | AuraofDespair      | めそめそ       | 绝望光环   | 绝望    | 絕望    |
| Tantrum                | Tantrum            | だだっこ       | 阿木木的愤怒 | 愤怒    | 憤怒    |
| Curse of the Sad Mummy | CurseoftheSadMummy | めそめそミイラの呪い | 木乃伊之咒  | 木乃伊之咒 | 木乃伊之咒 |


