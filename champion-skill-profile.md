# 读取英雄技能

```python
from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.9.1'
languages = ['en_US', 'zh_CN', 'zh_TW','zh_MY', 'ja_JP']

champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")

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

### Anivia
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Rebirth       | 寒霜涅槃  | 寒霜涅槃  | 寒霜涅槃  | 再誕        |
| FlashFrost   | Flash Frost   | 寒冰闪耀  | 寒冰閃耀  | 寒冰闪耀  | フラッシュフロスト |
| Crystallize  | Crystallize   | 寒冰屏障  | 寒冰屏障  | 寒冰屏障  | アイスウォール   |
| Frostbite    | Frostbite     | 霜寒刺骨  | 霜寒刺骨  | 霜寒刺骨  | フロストバイト   |
| GlacialStorm | Glacial Storm | 冰川风暴  | 冰川風暴  | 冰川风暴  | ブリザード     |


### Annie
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Pyromania       | 嗜火    | 嗜火     | 嗜火     | 火遊びだいすき      |
| AnnieQ  | Disintegrate    | 碎裂之火  | 瓦解怒焰   | 瓦解怒焰   | ファイアボール      |
| AnnieW  | Incinerate      | 焚烧    | 烈焰衝擊   | 烈焰冲击   | バーニングファイア    |
| AnnieE  | Molten Shield   | 熔岩护盾  | 熔炎護盾   | 熔炎护盾   | モルテンシールド     |
| AnnieR  | Summon: Tibbers | 提伯斯之怒 | 召喚：泰貝爾 | 召唤：泰贝尔 | やっちゃえ！ティバーズ！ |


### Aphelios
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                        | The Hitman and the Seer | 传知者与真知者 | 殺手與先知  | 杀手与先知  | 殺す者と導く者   |
| ApheliosQ_ClientTooltipWrapper | Weapon Abilites         | 武器技能    | 武器技能   | 武器技能   | 武器ごとのスキル  |
| ApheliosW                      | Phase                   | 月相轮转    | 月相輪轉   | 月相轮转   | フェーズ      |
| ApheliosE_ClientTooltipWrapper | Weapon Queue System     | 武器队列系统  | 武器佇列系統 | 武器佇列系統 | 武器キューシステム |
| ApheliosR                      | Moonlight Vigil         | 清辉夜凝    | 月夜守護   | 月夜守护   | 月光の祈り     |


### Ashe
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive               | Frost Shot              | 冰霜射击  | 冰霜射擊  | 冰霜射击  | フロストショット   |
| AsheQ                 | Ranger's Focus          | 射手的专注 | 專注射擊  | 专注射击  | レンジャーフォーカス |
| Volley                | Volley                  | 万箭齐发  | 萬箭齊發  | 万箭齐发  | ボレー        |
| AsheSpiritOfTheHawk   | Hawkshot                | 鹰击长空  | 鷹擊長空  | 鹰击长空  | スカウトホーク    |
| EnchantedCrystalArrow | Enchanted Crystal Arrow | 魔法水晶箭 | 魔法水晶箭 | 魔法水晶箭 | クリスタルアロー   |


### AurelionSol
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Center of the Universe | 星原之准  | 宇宙奇點  | 宇宙奇点  | 宇宙の中心 |
| AurelionSolQ | Starsurge              | 星河急涌  | 星湧    | 星涌    | 星の胎動  |
| AurelionSolW | Celestial Expansion    | 星穹暴涨  | 星體擴張  | 星体扩张  | 星域拡大  |
| AurelionSolE | Comet of Legend        | 星流横溢  | 掠日彗星  | 掠日彗星  | 伝説の彗星 |
| AurelionSolR | Voice of Light         | 星弦高落  | 光音    | 光音    | 星炎の息吹 |


### Azir
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Shurima's Legacy | 恕瑞玛的传承 | 蘇瑞瑪遺跡 | 苏瑞玛遗迹 | シュリーマの遺産 |
| AzirQWrapper | Conquering Sands | 狂沙猛攻   | 砂影霸者  | 砂影霸者  | 征服の勅命    |
| AzirW        | Arise!           | 沙兵现身   | 砂漠禁軍  | 砂漠禁军  | 目覚めよ！    |
| AzirEWrapper | Shifting Sands   | 流沙移形   | 護砂瞬身  | 护砂瞬身  | 流砂の衝撃    |
| AzirR        | Emperor's Divide | 禁军之墙   | 空砂防壁  | 空砂防壁  | 皇帝の分砂嶺   |


### Bard
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
 passive | Traveler's Call    | 旅者的召唤 | 旅者引領  | 旅者引领  | 旅人の呼び声 |
| BardQ   | Cosmic Binding     | 星界束缚  | 宇宙制約  | 宇宙制约  | 宇宙の法則  |
| BardW   | Caretaker's Shrine | 游神圣坛  | 守望神龕  | 守望神龛  | 回復の遺物  |
| BardE   | Magical Journey    | 神奇旅程  | 奇幻旅程  | 奇幻旅程  | 精霊の旅路  |
| BardR   | Tempered Fate      | 调和命运  | 凝滯命域  | 凝滞命域  | 運命の調律  |


### Blitzcrank
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Mana Barrier | 法力屏障  | 法力屏障  | 法力屏障  | マナバリア     |
| RocketGrab  | Rocket Grab  | 机械飞爪  | 火箭抓取  | 火箭抓取  | ロケットグラブ   |
| Overdrive   | Overdrive    | 过载运转  | 過載運轉  | 过载运转  | オーバードライブ  |
| PowerFist   | Power Fist   | 能量铁拳  | 充能一擊  | 充能一击  | パワーフィスト   |
| StaticField | Static Field | 静电力场  | 靜電力場  | 静电力场  | イナズマフィールド |


### Brand
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Blaze           | 炽热之焰  | 烈炎鐵血  | 烈炎铁血  | 炎上    |
| BrandQ  | Sear            | 火焰烙印  | 火焰烙印  | 火焰烙印  | 焦炎    |
| BrandW  | Pillar of Flame | 烈焰之柱  | 煉獄風暴  | 炼狱风暴  | 烈火の柱  |
| BrandE  | Conflagration   | 烈火燃烧  | 天火燎原  | 天火燎原  | 焼灼    |
| BrandR  | Pyroclasm       | 烈焰风暴  | 末日熔岩  | 末日熔岩  | 業火    |


### Braum
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | Concussive Blows | 震荡猛击  | 震盪冰封  | 震荡冰封  | 漢の拳      |
| BraumQ        | Winter's Bite    | 寒冬之咬  | 凜冬衝擊  | 凛冬冲击  | 冬の凍瘡     |
| BraumW        | Stand Behind Me  | 挺身而出  | 壁壘守護  | 壁垒守护  | ワシに任せとけ！ |
| BraumE        | Unbreakable      | 坚不可摧  | 雄心重盾  | 雄心重盾  | 不破の盾     |
| BraumRWrapper | Glacial Fissure  | 冰川裂隙  | 冰河裂隙  | 冰河裂隙  | 氷河の裂溝    |


### Caitlyn
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                   | Headshot            | 爆头     | 爆頭    | 爆头    | ヘッドショット      |
| CaitlynPiltoverPeacemaker | Piltover Peacemaker | 和平使者   | 鎮暴射擊  | 镇暴射击  | ピースメーカー      |
| CaitlynYordleTrap         | Yordle Snap Trap    | 约德尔诱捕器 | 捕獲陷阱  | 捕获陷阱  | ヨードルトラップ     |
| CaitlynEntrapment         | 90 Caliber Net      | 90口径绳网 | 九零式獵網 | 九零式猎网 | L-90 カリバーネット |
| CaitlynAceintheHole       | Ace in the Hole     | 让子弹飞   | 王牌射手  | 王牌射手  | ブルズアイ        |


### Camille
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Adaptive Defenses     | 适应性防御   | 適性防禦    | 适性防御    | アダプティブディフェンス    |
| CamilleQ | Precision Protocol    | 精准礼仪    | 精密解剖    | 精密解剖    | プレシジョンプロトコル     |
| CamilleW | Tactical Sweep        | 战术横扫    | 刀光掠影    | 刀光掠影    | タクティカルスイープ      |
| CamilleE | Hookshot              | 钩索      | 鋼鐵鉤射    | 钢铁钩射    | フックショット         |
| CamilleR | The Hextech Ultimatum | 海克斯最后通牒 | 海克斯晶體結界 | 海克斯晶体结界 | ヘクステック・アルティメイタム |


### Cassiopeia
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Serpentine Grace | 优雅蛇行  | 致命節奏  | 致命节奏  | 妖艶な蛇行    |
| CassiopeiaQ | Noxious Blast    | 瘟毒爆炸  | 毒霧爆擊  | 毒雾爆击  | ノクサスブラスト |
| CassiopeiaW | Miasma           | 剧毒迷雾  | 劇毒瘴氣  | 剧毒瘴气  | ミアズマ     |
| CassiopeiaE | Twin Fang        | 双生毒牙  | 雙生毒牙  | 双生毒牙  | ツインファング  |
| CassiopeiaR | Petrifying Gaze  | 石化凝视  | 石化凝視  | 石化凝视  | 石化の魔眼    |


### Chogath
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Carnivore     | 肉食者   | 肉食者   | 肉食者   | 暴食        |
| Rupture      | Rupture       | 破裂    | 破裂    | 破裂    | ラプチャー     |
| FeralScream  | Feral Scream  | 野性尖叫  | 野性尖嘯  | 野性尖啸  | スクリーム     |
| VorpalSpikes | Vorpal Spikes | 恐惧之刺  | 恐懼尖刺  | 恐惧尖刺  | ヴォーパルスパイク |
| Feast        | Feast         | 盛宴    | 饗宴    | 飨宴    | 捕食        |


### Corki
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Hextech Munitions | 海克斯科技军备 | 海克斯軍火 | 海克斯军火 | ヘクステック榴散弾 |
| PhosphorusBomb | Phosphorus Bomb   | 磷光炸弹    | 磷光炸彈  | 磷光炸弹  | 閃光弾       |
| CarpetBomb     | Valkyrie          | 瓦尔基里俯冲  | 女武神特攻 | 女武神特攻 | ワルキューレ機行  |
| GGun           | Gatling Gun       | 格林机枪    | 格林機槍  | 格林机枪  | ガトリングガン   |
| MissileBarrage | Missile Barrage   | 火箭轰击    | 火箭轟擊  | 火箭轰击  | 連発ミサイル    |


### Darius
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                | Hemorrhage        | 出血      | 絞喉      | 绞喉      | 大出血      |
| DariusCleave           | Decimate          | 大杀四方    | 毀滅風暴    | 毁灭风暴    | 皆殺しの斧    |
| DariusNoxianTacticsONH | Crippling Strike  | 致残打击    | 殘廢打擊    | 残废打击    | 脚削ぎ      |
| DariusAxeGrabCone      | Apprehend         | 无情铁手    | 索魂奪命    | 索魂夺命    | 捕縛       |
| DariusExecute          | Noxian Guillotine | 诺克萨斯断头台 | 諾克薩斯斷頭台 | 诺克萨斯断头台 | ノクサスギロチン |


### Diana
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | Moonsilver Blade | 月银之刃  | 銀月之刃  | 银月之刃  | 繊月の刃  |
| DianaQ        | Crescent Strike  | 新月打击  | 月牙衝擊  | 月牙天冲  | 月影    |
| DianaOrbs     | Pale Cascade     | 苍白之瀑  | 蒼白月瀑  | 苍白月瀑  | 朧月の羽衣 |
| DianaTeleport | Lunar Rush       | 月神冲刺  | 朔月幻步  | 朔月幻步  | 月下美刃  |
| DianaR        | Moonfall         | 月之降临  | 月隕    | 月陨    | 崩月    |


### Draven
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive          | League of Draven | 德莱文联盟 | 瑞文聯盟  | 瑞文联盟  | リーグ・オブ・ドレイヴン |
| DravenSpinning   | Spinning Axe     | 旋转飞斧  | 迴旋飛斧  | 回旋飞斧  | 回転斬斧         |
| DravenFury       | Blood Rush       | 血性冲刺  | 好戲上場  | 好戏上场  | 血の疼き         |
| DravenDoubleShot | Stand Aside      | 开道利斧  | 給我閃！  | 给我闪！  | 薙ぎ払い         |
| DravenRCast      | Whirling Death   | 冷血追命  | 迴轉死神  | 回转死神  | 死の車輪         |
