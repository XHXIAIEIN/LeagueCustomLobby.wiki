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

for x in range(5):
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

    filename = f"D:\\{champion}.txt"
    with open(filename, 'w') as f:
        json.dump(spells_list, f)
```
  
  
用 [json-to-markdown-table](https://kdelmonte.github.io/json-to-markdown-table/) 转换成表格：  
  
  
### Aatrox 

| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Deathbringer Stance | 赐死剑气  | 冥使劍姿  | 冥使剑姿  | 死兆の構え    |
| AatroxQ | The Darkin Blade    | 暗裔利刃  | 冥血邪劍  | 冥血邪剑  | ダーキンブレード |
| AatroxW | Infernal Chains     | 恶火束链  | 冥府血鏈  | 冥府血链  | 炎獄の鎖     |
| AatroxE | Umbral Dash         | 暗影冲决  | 冥影衝鋒  | 冥影冲锋  | 影進撃      |
| AatroxR | World Ender         | 大灭      | 劍魔滅世  | 剑魔灭世  | ワールドエンダー |

### Ahri  

| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive            | Essence Theft    | 摄魂夺魄  | 銷魂    | 销魂    | 生気吸引      |
| AhriOrbofDeception | Orb of Deception | 欺诈宝珠  | 幻玉    | 幻玉    | 幻惑のオーブ    |
| AhriFoxFire        | Fox-Fire         | 妖异狐火  | 魅火    | 魅火    | フォックスファイア |
| AhriSeduce         | Charm            | 魅惑妖术  | 傾城    | 倾城    | チャーム      |
| AhriTumble         | Spirit Rush      | 灵魄突袭  | 飛仙    | 飞仙    | スピリットラッシュ |

### Akali  

| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Assassin's Mark   | 我流忍法！潜龙印    | 刺客印記  | 刺客印记  | 刺客の刻印 |
| AkaliQ  | Five Point Strike | 我流奥义！寒影     | 落擲苦無  | 落掷苦无  | 五連苦無  |
| AkaliW  | Twilight Shroud   | 我流奥义！霞阵     | 暮光朦影  | 暮光朦影  | 黄昏の帳  |
| AkaliE  | Shuriken Flip     | 我流奥义！隼舞     | 離群手裡劍 | 离群手里剑 | 翻身手裏剣 |
| AkaliR  | Perfect Execution | 我流秘奥义！表里杀缭乱 | 無瑕追擊  | 无瑕追击  | 完遂    |

### Alistar

| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | Triumphant Roar  | 凯旋怒吼  | 勝利怒吼  | 胜利怒吼  | 戦士の咆哮 |
| Pulverize     | Pulverize        | 大地粉碎  | 大地粉碎  | 大地粉碎  | 圧砕    |
| Headbutt      | Headbutt         | 野蛮冲撞  | 野蠻衝撞  | 野蛮冲撞  | 頭突き   |
| AlistarE      | Trample          | 践踏    | 蠻牛之力  | 蛮牛之力  | 踏破    |
| FerociousHowl | Unbreakable Will | 坚定意志  | 堅定意志  | 坚定意志  | 不屈の意志 |

### Amumu  

| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive            | Cursed Touch           | 诅咒之触   | 詛咒之觸  | 诅咒之触  | 呪いの手       |
| BandageToss        | Bandage Toss           | 绷带牵引   | 繃帶牽引  | 绷带牵引  | 絡みつく包帯     |
| AuraofDespair      | Despair                | 绝望光环   | 絕望    | 绝望    | めそめそ       |
| Tantrum            | Tantrum                | 阿木木的愤怒 | 憤怒    | 愤怒    | だだっこ       |
| CurseoftheSadMummy | Curse of the Sad Mummy | 木乃伊之咒  | 木乃伊之咒 | 木乃伊之咒 | めそめそミイラの呪い |


