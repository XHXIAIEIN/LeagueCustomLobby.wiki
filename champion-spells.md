# 读取英雄技能

```python
from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.9.1'
languages = ['en_US', 'zh_CN', 'zh_TW','zh_MY', 'ja_JP']

champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")

# len(champion_list['data'])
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
     
    # 其实我是放在自己的文件夹里 建议你先改个路径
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


### DrMundo
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                    | Adrenaline Rush  | 肾上腺激素 | 腎上腺素  | 肾上腺素  | アドレナリンラッシュ |
| InfectedCleaverMissileCast | Infected Cleaver | 病毒屠刀  | 病毒屠刀  | 病毒屠刀  | ホウチョウ      |
| BurningAgony               | Burning Agony    | 痛苦燃烧  | 痛苦燃燒  | 痛苦燃烧  | バーニングペイン   |
| Masochism                  | Masochism        | 潜能激发  | 潛能激發  | 潜能激发  | マゾヒズム      |
| Sadism                     | Sadism           | 背水一战  | 背水一戰  | 背水一战  | サディズム      |


### Ekko
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Z-Drive Resonance    | Z型驱动共振 | 共振驅動-Z | 共振驱动 Z | ゼロ・ドライブ  |
| EkkoQ   | Timewinder           | 时间卷曲器  | 時光樞紐   | 时光枢纽   | タイムワインダー |
| EkkoW   | Parallel Convergence | 时光交错   | 時空攔截   | 时空拦截   | パラレルトラップ |
| EkkoE   | Phase Dive           | 相位俯冲   | 相位轉移   | 相位转移   | フェイズダイブ  |
| EkkoR   | Chronobreak          | 时空断裂   | 計時開始   | 计时开始   | クロノブレイク  |


### Elise
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Spider Queen                            | 蜘蛛女皇        | 蜘蛛女王          | 蜘蛛女王          | 蜘蛛の女帝    |
| EliseHumanQ | Neurotoxin / Venomous Bite              | 神经毒素 / 剧毒之蜇 | 神經毒素 / 毒咬     | 神经毒素 / 毒咬     | 神経毒/毒牙   |
| EliseHumanW | Volatile Spiderling / Skittering Frenzy | 自爆蜘蛛 / 掠行狂暴 | 爆裂毒蛛 / 掠食者的狂喜 | 爆裂毒蛛 / 掠食者的狂喜 | 子蜘蛛爆弾/猛食 |
| EliseHumanE | Cocoon / Rappel                         | 结茧 / 盘丝     | 盤纏蛛絲 / 韌絲飛躍   | 盘缠蛛丝 / 韧丝飞跃   | 繭化/蜘蛛の糸  |
| EliseR      | Spider Form                             | 蜘蛛形态        | 蜘蛛型態          | 蜘蛛型态          | 蜘蛛形態     |


### Evelynn
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Demon Shade | 恶魔魅影  | 魔魅之影  | 魔魅之影  | 妖魔の影     |
| EvelynnQ | Hate Spike  | 憎恨之刺  | 憎恨尖刺  | 憎恨尖刺  | ヘイトスパイク  |
| EvelynnW | Allure      | 引诱    | 咒慾迷塵  | 咒欲迷尘  | アリュール    |
| EvelynnE | Whiplash    | 鞭笞    | 奪魂鞭索  | 夺魂鞭索  | ウィップラッシュ |
| EvelynnR | Last Caress | 最终抚慰  | 殘戮收割  | 残戮收割  | ラストカレス   |


### Ezreal
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Rising Spell Force | 咒能高涨  | 咒能高漲  | 咒能高涨  | ライジングスペルフォース |
| EzrealQ | Mystic Shot        | 秘术射击  | 秘術射擊  | 秘术射击  | ミスティックショット   |
| EzrealW | Essence Flux       | 精华跃动  | 精華躍動  | 精华跃动  | エッセンスフラックス   |
| EzrealE | Arcane Shift       | 奥术跃迁  | 奧術躍遷  | 奥术跃迁  | アーケインシフト     |
| EzrealR | Trueshot Barrage   | 精准弹幕  | 精準彈幕  | 精准弹幕  | トゥルーショットバラージ |


### Fiddlesticks
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | A Harmless Scarecrow | 巫骇草人  | 無害稻草人 | 无害稻草人 | 無害なカカシ  |
| FiddleSticksQ | Terrify              | 恐惧    | 恐懼    | 恐惧    | テラー     |
| FiddleSticksW | Bountiful Harvest    | 五骨丰登  | 豐收之魘  | 丰收之魇  | 豊かな収穫   |
| FiddleSticksE | Reap                 | 夜割    | 駭懼收割  | 骇惧收割  | 刈り取り    |
| FiddleSticksR | Crowstorm            | 群鸦风暴  | 群鴉風暴  | 群鸦风暴  | クロウストーム |


### Fiora
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Duelist's Dance | 决斗之舞   | 不屈鬥魂  | 不屈斗魂  | デュエリスト・ダンス |
| FioraQ  | Lunge           | 破空斩    | 移形之體  | 移形之体  | ファント       |
| FioraW  | Riposte         | 劳伦特心眼刀 | 斗轉之力  | 斗转之力  | リポスト       |
| FioraE  | Bladework       | 夺命连刺   | 迅雷之技  | 迅雷之技  | ブレードワーク    |
| FioraR  | Grand Challenge | 无双挑战   | 頂尖對決  | 顶尖对决  | グランドチャレンジ  |


### Fizz
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Nimble Fighter      | 伶俐斗士  | 靈巧海族        | 灵巧海族        | シーファイター     |
| FizzQ   | Urchin Strike       | 淘气打击  | 現撈海膽        | 现捞海胆        | ウニトゲストライク   |
| FizzW   | Seastone Trident    | 海石三叉戟 | 海神三叉戟       | 海神三叉戟       | シートライデント    |
| FizzE   | Playful / Trickster | 古灵/精怪 | 愛玩小飛 / 調皮小飛 | 爱玩小飞 / 调皮小飞 | プレイ/トリックスター |
| FizzR   | Chum the Waters     | 巨鲨强袭  | 海之霸主        | 海之霸主        | フィッシング      |


### Galio
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Colossal Smash   | 巨像重击  | 護國意志  | 护国意志  | 巨像の一撃    |
| GalioQ  | Winds of War     | 战争罡风  | 征戰風暴  | 征战风暴  | 戦の旋風     |
| GalioW  | Shield of Durand | 杜朗护盾  | 杜蘭德之盾 | 杜兰德之盾 | デュランドの守り |
| GalioE  | Justice Punch    | 正义冲拳  | 光榮制裁  | 光荣制裁  | 正義の鉄拳    |
| GalioR  | Hero's Entrance  | 英雄登场  | 英靈之門  | 英灵之门  | 英雄降臨     |


### Gangplank
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Trial by Fire  | 烈火审讯  | 烈火審判  | 烈火审判  | 背水の銃剣 |
| GangplankQWrapper | Parrrley       | 枪火谈判  | 槍火談判  | 枪火谈判  | 偽りの発砲 |
| GangplankW        | Remove Scurvy  | 坏血病疗法 | 壞血症療法 | 坏血症疗法 | 壊血病治癒 |
| GangplankE        | Powder Keg     | 火药桶   | 火藥桶   | 火药桶   | 火薬樽   |
| GangplankR        | Cannon Barrage | 加农炮幕  | 加農炮幕  | 加农炮幕  | 一斉砲撃  |


### Garen
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Perseverance     | 坚韧     | 堅韌     | 坚韧     | タフガイ     |
| GarenQ  | Decisive Strike  | 致命打击   | 致命打擊   | 致命打击   | 断固たる一撃   |
| GarenW  | Courage          | 勇气     | 勇氣     | 勇气     | 勇気の護り    |
| GarenE  | Judgment         | 审判     | 審判     | 审判     | ジャッジメント  |
| GarenR  | Demacian Justice | 德玛西亚正义 | 蒂瑪西亞制裁 | 蒂玛西亚制裁 | デマーシアの正義 |


### Gnar
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Rage Gene                      | 狂怒基因         | 狂怒基因       | 狂怒基因       | ぷんすこ        |
| GnarQ   | Boomerang Throw / Boulder Toss | 投掷回力标 / 投掷顽石 | 骨頭迴力鏢／巨岩拋擲 | 骨头回力镖／巨岩抛掷 | ブーメラン/ぽいっ   |
| GnarW   | Hyper / Wallop                 | 亢奋 /  痛殴     | 野獸本能／原始衝撞  | 野兽本能／原始冲撞  | ごきげん/こてんぱん  |
| GnarE   | Hop / Crunch                   | 轻跳 / 猛踏      | 吶兒跳跳／重磅輾壓  | 呐儿跳跳／重磅辗压  | ぴょんぴょん/ドーン！ |
| GnarR   | GNAR!                          | 呐啊！          | 狂嘯猛擊！      | 狂啸猛击！      | ナー！         |


### Gragas
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Happy Hour     | 欢乐时光  | 歡樂時光  | 欢乐时光  | ハッピーアワー  |
| GragasQ | Barrel Roll    | 滚动酒桶  | 滾動酒桶  | 滚动酒桶  | タル転がし    |
| GragasW | Drunken Rage   | 醉酒狂暴  | 醉酒狂暴  | 醉酒狂暴  | 飲みすぎ注意   |
| GragasE | Body Slam      | 肉弹冲击  | 肉彈衝擊  | 肉弹冲击  | ボディスラム   |
| GragasR | Explosive Cask | 爆破酒桶  | 爆破酒桶  | 爆破酒桶  | ワシの奢りじゃ！ |


### Graves
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive            | New Destiny       | 新命运   | 命運    | 命运    | ニュー・デスティニー |
| GravesQLineSpell   | End of the Line   | 穷途末路  | 人在江湖  | 人在江湖  | エンドライン     |
| GravesSmokeGrenade | Smoke Screen      | 烟幕弹   | 隻手遮天  | 只手遮天  | スモークスクリーン  |
| GravesMove         | Quickdraw         | 快速拔枪  | 猛龍過江  | 猛龙过江  | クイックドロー    |
| GravesChargeShot   | Collateral Damage | 终极爆弹  | 龍爭虎鬥  | 龙争虎斗  | コラテラルダメージ  |


### Gwen
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | A Thousand Cuts | 千穿百孔  | 千刀萬剮  | 千刀万剐  | 裁断        |
| GwenQ   | Snip Snip!      | 快刀剪乱  | 剪剪！   | 剪剪！   | チョキチョキッ！  |
| GwenW   | Hallowed Mist   | 丝缕缠流  | 聖霧絲縷  | 圣雾丝缕  | 聖なる霧      |
| GwenE   | Skip 'n Slash   | 断续疾走  | 剪步如飛  | 剪步如飞  | スキップスラッシュ |
| GwenR   | Needlework      | 引针簇射  | 飛針走線  | 飞针走线  | 針仕事       |


### Hecarim
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Warpath              | 征战之路  | 刃馬合一  | 刃马合一  | ウォーパス         |
| HecarimRapidSlash | Rampage              | 暴走    | 逸騎刃擊  | 逸骑刃击  | ランページ         |
| HecarimW          | Spirit of Dread      | 恐惧之灵  | 靈魂恐懼  | 灵魂恐惧  | ソウルドレイン       |
| HecarimRamp       | Devastating Charge   | 毁灭冲锋  | 毀滅衝刺  | 毁灭冲刺  | チャージ          |
| HecarimUlt        | Onslaught of Shadows | 暗影冲击  | 暗影的逆襲 | 暗影的逆袭 | スペクターズ・オンスロート |


### Heimerdinger
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | Hextech Affinity            | 海克斯科技亲和     | 海克斯親合性      | 海克斯亲合性      | ヘクステックの親和性   |
| HeimerdingerQ | H-28 G Evolution Turret     | H-28 G 进化炮台 | H-28 G 進化砲臺 | H-28 G 进化炮台 | H-28G革新砲     |
| HeimerdingerW | Hextech Micro-Rockets       | 海克斯科技微型导弹   | 高科技微型火箭     | 高科技微型火箭     | ヘクステック小型ロケット |
| HeimerdingerE | CH-2 Electron Storm Grenade | CH-2电子风暴手雷  | CH-2 暴風手雷   | CH-2 暴风手雷   | CH-2超電磁グレネード |
| HeimerdingerR | UPGRADE!!!                  | 升级！！！       | 升級！！！       | 升级！！！       | アップグレード！！！   |


### Illaoi
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Prophet of an Elder God | 古神先知  | 遠古預言  | 远古预言  | 旧神の預言者 |
| IllaoiQ | Tentacle Smash          | 触手猛击  | 鞭笞觸手  | 鞭笞触手  | 触手の鉄槌  |
| IllaoiW | Harsh Lesson            | 严酷训诫  | 嚴酷考驗  | 严酷考验  | 過酷なる教訓 |
| IllaoiE | Test of Spirit          | 灵魂试炼  | 祖靈之試  | 祖灵之试  | 魂の試練   |
| IllaoiR | Leap of Faith           | 过界信仰  | 虔信一躍  | 虔信一跃  | 信仰震    |


### Irelia
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Ionian Fervor   | 艾欧尼亚热诚 | 愛歐尼亞狂熱 | 爱欧尼亚狂热 | アイオニアの熱情 |
| IreliaQ | Bladesurge      | 利刃冲击   | 利刃衝擊   | 利刃冲击   | 瞬刃       |
| IreliaW | Defiant Dance   | 距破之舞   | 不屈秘舞   | 不屈秘舞   | 不屈の舞     |
| IreliaE | Flawless Duet   | 比翼双刃   | 無瑕重刃   | 无瑕重刃   | 無欠の連舞    |
| IreliaR | Vanguard's Edge | 先锋之刃   | 護劍化形   | 护剑化形   | 先陣の刃     |


### Ivern
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Friend of the Forest | 森林之友  | 森林之友  | 森林之友  | モリノトモダチ |
| IvernQ  | Rootcaller           | 根深敌固  | 盤根束縛  | 盘根束缚  | ネッコナゲ   |
| IvernW  | Brushmaker           | 揠苗助攻  | 茂林春生  | 茂林春生  | シゲミヅクリ  |
| IvernE  | Triggerseed          | 种豆得瓜  | 守護種子  | 守护种子  | タネバクダン  |
| IvernR  | Daisy!               | 小菊！   | 黛西！   | 黛西！   | デイジー！   |


### Janna
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive          | Tailwind         | 顺风而行  | 順風而行  | 顺风而行  | テイルウィンド  |
| HowlingGale      | Howling Gale     | 飓风呼啸  | 颶風呼嘯  | 飓风呼啸  | ハウリングゲイル |
| SowTheWind       | Zephyr           | 和风守护  | 和風守護  | 和风守护  | ゼファー     |
| EyeOfTheStorm    | Eye Of The Storm | 风暴之眼  | 風暴之眼  | 风暴之眼  | ストームブレス  |
| ReapTheWhirlwind | Monsoon          | 复苏季风  | 復甦季風  | 复苏季风  | モンスーン    |


### JarvanIV
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                  | Martial Cadence   | 战争律动  | 戰爭律動  | 战争律动  | 武魂の律動     |
| JarvanIVDragonStrike     | Dragon Strike     | 巨龙撞击  | 滅龍一擊  | 灭龙一击  | ドラゴンストライク |
| JarvanIVGoldenAegis      | Golden Aegis      | 黄金圣盾  | 光盾庇護  | 光盾庇护  | ゴールデンイージス |
| JarvanIVDemacianStandard | Demacian Standard | 德邦军旗  | 帝國戰旗  | 帝国战旗  | デマーシアの旗印  |
| JarvanIVCataclysm        | Cataclysm         | 天崩地裂  | 浩劫降臨  | 浩劫降临  | 決戦場       |


### Jax
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive              | Relentless Assault  | 无情连打  | 無情突擊  | 无情突击  | アサルトアタック   |
| JaxLeapStrike        | Leap Strike         | 跳斩    | 跳斬    | 跳斩    | リープストライク   |
| JaxEmpowerTwo        | Empower             | 蓄力一击  | 蓄力一擊  | 蓄力一击  | パワーバッシュ    |
| JaxCounterStrike     | Counter Strike      | 反击风暴  | 反擊風暴  | 反击风暴  | カウンターストライク |
| JaxRelentlessAssault | Grandmaster's Might | 宗师之威  | 武器專精  | 武器专精  | グランドマスター   |


### Jayce
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Hextech Capacitor                   | 海克斯科技电容       | 海克斯電容器      | 海克斯电容器      | ヘクステック・コンデンサー         |
| JayceToTheSkies     | To the Skies! / Shock Blast         | 苍穹之跃 / 电能震荡   | 浩瀚無垠／電磁脈衝   | 浩瀚无垠／电磁脉冲   | スカイバスター/ショックブラスト      |
| JayceStaticField    | Lightning Field / Hyper Charge      | 闪电领域 / 超能电荷   | 離子領域／超頻導體   | 离子领域／超频导体   | ライトニング/ハイパーチャージ       |
| JayceThunderingBlow | Thundering Blow / Acceleration Gate | 雷霆一击 / 加速之门   | 風馳電掣／中子加速裝置 | 风驰电掣／中子加速装置 | サンダーブロー/アクセルゲート       |
| JayceStanceHtG      | Mercury Cannon / Mercury Hammer     | 墨丘利之炮 / 墨丘利之锤 | 水星加農／水星戰鎚   | 水星加农／水星战锤   | マーキュリーキャノン/マーキュリーハンマー |


### Jhin
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Whisper          | 低语    | 低語    | 低语    | この銃の名は｢囁き｣   |
| JhinQ   | Dancing Grenade  | 曼舞手雷  | 狂舞手雷  | 狂舞手雷  | ｢爆ぜ狂う果実｣     |
| JhinW   | Deadly Flourish  | 致命华彩  | 致命伏筆  | 致命伏笔  | ｢死者への狂奏曲｣    |
| JhinE   | Captive Audience | 万众倾倒  | 魔幻時刻  | 魔幻时刻  | ｢女神の抱擁｣      |
| JhinR   | Curtain Call     | 完美谢幕  | 華麗謝幕  | 华丽谢幕  | ｢終演 -フィナーレ-｣ |


### Jinx
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Get Excited!             | 罪恶快感     | 狂躁！      | 狂躁！      | 超エキサイティン！     |
| JinxQ   | Switcheroo!              | 枪炮交响曲！   | 鬼靈精怪！    | 鬼灵精怪！    | スイッチング！       |
| JinxW   | Zap!                     | 震荡电磁波！   | 咻咻！      | 咻咻！      | シビレーザー！       |
| JinxE   | Flame Chompers!          | 嚼火者手雷！   | 咬咬手榴彈！   | 咬咬手榴弹！   | パックンチョッパー！    |
| JinxR   | Super Mega Death Rocket! | 超究极死神飞弹！ | 超威能死亡火箭！ | 超威能死亡火箭！ | スーパーメガデスロケット！ |


### Kaisa
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Second Skin     | 体表活肤   | 二階蟲甲   | 二阶虫甲   | ヴォイドスキン  |
| KaisaQ  | Icathian Rain   | 艾卡西亚暴雨 | 伊卡西亞魔雨 | 伊卡西亚魔雨 | イカシアの雨   |
| KaisaW  | Void Seeker     | 虚空索敌   | 虛空探索者  | 虚空探索者  | ヴォイドシーカー |
| KaisaE  | Supercharge     | 极限超载   | 極速充能   | 极速充能   | スーパーチャージ |
| KaisaR  | Killer Instinct | 猎手本能   | 殺手本能   | 杀手本能   | キラーヴォイド  |


### Kalista
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive               | Martial Poise | 武术姿态  | 好戰突進  | 好战突进  | 戦の所作   |
| KalistaMysticShot     | Pierce        | 穿刺    | 赦罪穿刺  | 赦罪穿刺  | 貫魂の一投  |
| KalistaW              | Sentinel      | 哨兵    | 憎靈守衛  | 憎灵守卫  | 執念の霊魂  |
| KalistaExpungeWrapper | Rend          | 撕裂    | 痛苦撕扯  | 痛苦撕扯  | 引き裂く遺恨 |
| KalistaRx             | Fate's Call   | 命运的召唤 | 命運呼喚  | 命运呼唤  | 宿命の呼び声 |


### Karma
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Gathering Fire  | 聚能之炎  | 炎靈融合  | 炎灵融合  | 寄せ火   |
| KarmaQ            | Inner Flame     | 心灵烈焰  | 輪迴怒火  | 轮回怒火  | 心炎    |
| KarmaSpiritBind   | Focused Resolve | 坚定不移  | 特化鏈結  | 特化链结  | 魂縛    |
| KarmaSolKimShield | Inspire         | 鼓舞    | 靈能啟示  | 灵能启示  | 激励    |
| KarmaMantra       | Mantra          | 梵咒    | 真言符印  | 真言符印  | マントラ  |


### Karthus
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Death Defied | 死亡契约  | 無視死亡！ | 无视死亡！ | 怨嗟の叫び |
| KarthusLayWasteA1 | Lay Waste    | 荒芜    | 荒蕪    | 荒芜    | 根絶やし  |
| KarthusWallOfPain | Wall of Pain | 痛苦之墙  | 痛苦之牆  | 痛苦之墙  | 嘆きの壁  |
| KarthusDefile     | Defile       | 亵渎    | 汙染    | 污染    | 冒涜    |
| KarthusFallenOne  | Requiem      | 安魂曲   | 安魂曲   | 安魂曲   | 鎮魂歌   |


### Kassadin
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Void Stone   | 虚空之石  | 虛空之石  | 虚空之石  | ヴォイドストーン |
| NullLance   | Null Sphere  | 虚无法球  | 虛無法球  | 虚无法球  | ヴォイドスフィア |
| NetherBlade | Nether Blade | 虚空之刃  | 虛空之刃  | 虚空之刃  | ネザーブレード  |
| ForcePulse  | Force Pulse  | 能量脉冲  | 能量脈衝  | 能量脉冲  | ヴォイドパルス  |
| RiftWalk    | Riftwalk     | 虚空行走  | 虛空行走  | 虚空行走  | リフトウォーク  |


### Katarina
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive          | Voracity       | 贪婪    | 貪婪    | 贪婪    | 貪欲なる暗殺者  |
| KatarinaQ        | Bouncing Blade | 弹射之刃  | 彈射利刃  | 弹射利刃  | バウンドナイフ  |
| KatarinaW        | Preparation    | 伺机待发  | 備戰    | 备战    | プリペレーション |
| KatarinaEWrapper | Shunpo         | 瞬步    | 瞬步    | 瞬步    | 瞬歩       |
| KatarinaR        | Death Lotus    | 死亡莲华  | 死亡蓮花  | 死亡莲花  | デスロータス   |


### Kayle
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Divine Ascent       | 登神长阶  | 聖域之梯  | 圣域之梯  | 聖なる上昇 |
| KayleQ  | Radiant Blast       | 耀焰冲击  | 聖光衝擊波 | 圣光冲击波 | 裁きの射光 |
| KayleW  | Celestial Blessing  | 星界恩典  | 天賜聖典  | 天赐圣典  | 天の祝福  |
| KayleE  | Starfire Spellblade | 星火符刃  | 星火熾刃  | 星火炽刃  | 星炎の刃  |
| KayleR  | Divine Judgment     | 圣裁之刻  | 聖劍審判  | 圣剑审判  | 聖なる審判 |


### Kayn
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | The Darkin Scythe | 暗裔魔镰  | 冥血罪鐮  | 冥血罪鐮  | 緋眼の大鎌 |
| KaynQ   | Reaping Slash     | 巨镰横扫  | 獵魂斬   | 猎魂斩   | 飛影斬   |
| KaynW   | Blade's Reach     | 利刃纵贯  | 散華刃   | 散华刃   | 刃影襲   |
| KaynE   | Shadow Step       | 掠影步   | 夜叉行   | 夜叉行   | 影抜き   |
| KaynR   | Umbral Trespass   | 裂舍影   | 伏影滅   | 伏影灭   | 真影侵壊  |


### Kennen
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                    | Mark of the Storm   | 【忍法！雷缚印】  | 風暴印記  | 风暴印记  | 嵐の刻印  |
| KennenShurikenHurlMissile1 | Thundering Shuriken | 奥义！千鸟     | 雷電手裡劍 | 雷电手里剑 | 雷遁手裏剣 |
| KennenBringTheLight        | Electrical Surge    | 奥义！电刃     | 電能釋放  | 电能释放  | 稲妻の奔流 |
| KennenLightningRush        | Lightning Rush      | 奥义！雷铠     | 閃電衝擊  | 闪电冲击  | 疾風迅雷  |
| KennenShurikenStorm        | Slicing Maelstrom   | 秘奥义！万雷天牢引 | 雷霆風暴  | 雷霆风暴  | 雷撃の大嵐 |


### Khazix
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Unseen Threat    | 无形威胁  | 暗影殺機  | 暗影杀机  | 見えざる脅威  |
| KhazixQ | Taste Their Fear | 品尝恐惧  | 孤獨的恐懼 | 孤独的恐惧 | 甘美なる恐怖  |
| KhazixW | Void Spike       | 虚空突刺  | 虛空尖刺  | 虚空尖刺  | ヴォイドの刺棘 |
| KhazixE | Leap             | 跃击    | 掠翅飛躍  | 掠翅飞跃  | リープ     |
| KhazixR | Void Assault     | 虚空来袭  | 虛空突襲  | 虚空突袭  | 捕食の本能   |


### Kindred
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive         | Mark of the Kindred | 千珏之印  | 鏡爪印記  | 镜爪印记  | キンドレッドの刻印 |
| KindredQ        | Dance of Arrows     | 乱箭之舞  | 舞動箭矢  | 舞动箭矢  | 矢の輪舞      |
| KindredW        | Wolf's Frenzy       | 狼灵狂热  | 魔狼狂熱  | 魔狼狂热  | 狼の激昂      |
| KindredEWrapper | Mounting Dread      | 横生惧意  | 恐懼蔓延  | 恐惧蔓延  | 忍び寄る恐怖    |
| KindredR        | Lamb's Respite      | 羊灵生息  | 神羊喘息  | 神羊喘息  | 羊の執行猶予    |


### Kled
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Skaarl, the Cowardly Lizard | 怯战蜥蜴斯嘎尔 | 膽小的小嘎 | 胆小的小嘎 | 弱虫トカゲ「スカール」   |
| KledQ   | Bear Trap on a Rope         | 飞索捕熊器   | 飛射夾夾  | 飞射夹夹  | トラバサミロープ      |
| KledW   | Violent Tendencies          | 暴烈秉性    | 生性暴戾  | 生性暴戾  | 狂暴の宴          |
| KledE   | Jousting                    | 比武      | 比武角逐  | 比武角逐  | ジャウスト         |
| KledR   | Chaaaaaaaarge!!!            | 冲啊——！！  | 衝啊！！！ | 冲啊！！！ | チャァァァァァァァジ！！！ |


### KogMaw
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                | Icathian Surprise  | 来自艾卡西亚的惊喜 | 來自伊卡西亞的驚喜 | 来自伊卡西亚的惊喜 | イカシアの自爆 |
| KogMawQ                | Caustic Spittle    | 腐蚀唾液      | 腐蝕唾液      | 腐蚀唾液      | 腐食粘液    |
| KogMawBioArcaneBarrage | Bio-Arcane Barrage | 生化弹幕      | 生化彈幕      | 生化弹幕      | 有機性魔力砲  |
| KogMawVoidOoze         | Void Ooze          | 虚空淤泥      | 虛空淤泥      | 虚空淤泥      | ヴォイド分泌液 |
| KogMawLivingArtillery  | Living Artillery   | 活体大炮      | 生化巨炮      | 生化巨炮      | 生体空撃砲   |


### Leblanc
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Mirror Image    | 镜花水月  | 鏡像    | 镜像    | 鏡像       |
| LeblancQ | Sigil of Malice | 恶意魔印  | 惡意印記  | 恶意印记  | シジルマリス   |
| LeblancW | Distortion      | 魔影迷踪  | 移行瞬影  | 移行瞬影  | ディストーション |
| LeblancE | Ethereal Chains | 幻影锁链  | 幻影鎖鍊  | 幻影锁链  | エーテルチェイン |
| LeblancR | Mimic           | 故技重施  | 模仿    | 模仿    | 再演       |


### LeeSin
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Flurry                         | 疾风骤雨     | 亂舞          | 乱舞          | 練気        |
| BlindMonkQOne  | Sonic Wave / Resonating Strike | 天音波/回音击  | 虎嘯龍吟 ／ 震驚百里 | 虎啸龙吟 ／ 震惊百里 | 響掌/共鳴撃    |
| BlindMonkWOne  | Safeguard / Iron Will          | 金钟罩/铁布衫  | 鐵璧金身 ／ 易筋洗髓 | 铁璧金身 ／ 易筋洗髓 | 守りの型/鉄の意志 |
| BlindMonkEOne  | Tempest / Cripple              | 天雷破/摧筋断骨 | 狂風暴雨 ／ 分筋錯骨 | 狂风暴雨 ／ 分筋错骨 | 破風/縛脚     |
| BlindMonkRKick | Dragon's Rage                  | 猛龙摆尾     | 神龍擺尾        | 神龙摆尾        | 龍の怒り      |


### Leona
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive               | Sunlight           | 日光    | 烈陽之力  | 烈阳之力  | サンライト          |
| LeonaShieldOfDaybreak | Shield of Daybreak | 破晓之盾  | 拂曉盾擊  | 拂晓盾击  | シールド・オブ・デイブレイク |
| LeonaSolarBarrier     | Eclipse            | 日蚀    | 日蝕    | 日蚀    | エクリプス          |
| LeonaZenithBlade      | Zenith Blade       | 天顶之刃  | 太陽聖劍  | 太阳圣剑  | ゼニスブレード        |
| LeonaSolarFlare       | Solar Flare        | 日炎耀斑  | 日輪聖芒  | 日轮圣芒  | ソーラーフレア        |


### Lillia
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Dream-Laden Bough | 梦满枝   | 夢沉枝枒  | 梦沉枝枒  | 夢を集める大枝   |
| LilliaQ | Blooming Blows    | 飞花挞   | 盛綻之舞  | 盛绽之舞  | 花開く風      |
| LilliaW | Watch Out! Eep!   | 惊惶木   | 拽柯之擊  | 拽柯之击  | ひゃっ、あぶない！ |
| LilliaE | Swirlseed         | 流涡种   | 飛旋種籽  | 飞旋种籽  | コロコロの種    |
| LilliaR | Lilting Lullaby   | 夜阑谣   | 柔沉夢謠  | 柔沉梦谣  | 夢見の子守唄    |


### Lissandra
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive    | Iceborn Subjugation | 冰脉驱役  | 寒霜霸權  | 寒霜霸权  | アイスボーンへの服従  |
| LissandraQ | Ice Shard           | 寒冰碎片  | 幽影碎冰  | 幽影碎冰  | アイスシャード     |
| LissandraW | Ring of Frost       | 冰霜之环  | 暴雪結界  | 暴雪结界  | リング・オブ・フロスト |
| LissandraE | Glacial Path        | 冰川之径  | 急速冰刺  | 急速冰刺  | グラシアルパス     |
| LissandraR | Frozen Tomb         | 冰封陵墓  | 永凍墳地  | 永冻坟地  | フローズングレイブ   |


### Lucian
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Lightslinger       | 圣光银弹  | 光之獵手  | 光之猎手  | 二挺拳銃      |
| LucianQ | Piercing Light     | 透体圣光  | 鋒芒貫穿  | 锋芒贯穿  | ピアシングライト  |
| LucianW | Ardent Blaze       | 热诚烈弹  | 烈炎鐵血  | 烈炎铁血  | アーデントブレイズ |
| LucianE | Relentless Pursuit | 冷酷追击  | 冷酷進擊  | 冷酷进击  | スライド      |
| LucianR | The Culling        | 圣枪洗礼  | 赤色屠戮  | 赤色屠戮  | 二挺掃射      |


### Lulu
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Pix, Faerie Companion | 皮克斯，仙灵伙伴 | 皮克斯, 守護妖精 | 皮克斯, 守护妖精 | 仲良し妖精ピックス  |
| LuluQ   | Glitterlance          | 闪耀长枪     | 閃耀雙重奏     | 闪耀双重奏     | ぴかぴかビーム    |
| LuluW   | Whimsy                | 奇思妙想     | 幻想曲       | 幻想曲       | イタズラ       |
| LuluE   | Help, Pix!            | 帮忙，皮克斯！  | 帥啊小皮！     | 帅啊小皮！     | ピックス、おねがい！ |
| LuluR   | Wild Growth           | 狂野生长     | 究極鍊化      | 究极炼化      | おおきくなぁれ！   |


### Lux
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Illumination       | 光芒四射  | 光芒四射  | 光芒四射  | イルミネーション  |
| LuxLightBinding     | Light Binding      | 光之束缚  | 光明束縛  | 光明束缚  | ライトバインド   |
| LuxPrismaticWave    | Prismatic Barrier  | 曲光屏障  | 稜光障壁  | 棱光障壁  | プリズムバリア   |
| LuxLightStrikeKugel | Lucent Singularity | 透光奇点  | 光明異點  | 光明异点  | シンギュラリティ  |
| LuxMaliceCannon     | Final Spark        | 终极闪光  | 終極閃光  | 终极闪光  | ファイナルスパーク |


### Malphite
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Granite Shield    | 花岗岩护盾 | 花崗岩護盾 | 花岗岩护盾 | グラナイトシールド     |
| SeismicShard | Seismic Shard     | 地震碎片  | 地震碎片  | 地震碎片  | サイズミックシャード    |
| Obduracy     | Thunderclap       | 雷霆拍击  | 震雷之擊  | 震雷之击  | サンダークラップ      |
| Landslide    | Ground Slam       | 大地震颤  | 大地震顫  | 大地震颤  | グラウンドスラム      |
| UFSlash      | Unstoppable Force | 势不可挡  | 勢不可擋  | 势不可挡  | アンストッパブル・フォース |


### Malzahar
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive   | Void Shift       | 虚空穿越  | 虛空象限   | 虚空象限  | ヴォイドシフト  |
| MalzaharQ | Call of the Void | 虚空召唤  | 虛空召喚   | 虚空召唤  | ヴォイドコール  |
| MalzaharW | Void Swarm       | 虚空虫群  | 召喚虛靈   | 召唤虚灵  | ヴォイドスワーム |
| MalzaharE | Malefic Visions  | 煞星幻象  | 煞星幻象   | 煞星幻象  | 虚性侵蝕     |
| MalzaharR | Nether Grasp     | 冥府之握  | 冥府之握   | 冥府之握  | ネザーグラスプ  |


### Maokai
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Sap Magic       | 吸元秘术  | 魔法樹液  | 魔法树液  | 魔樹液   |
| MaokaiQ | Bramble Smash   | 荆棘重击  | 荊棘摧殘  | 荆棘摧残  | 茨打ち   |
| MaokaiW | Twisted Advance | 扭曲突刺  | 飛葉遁影  | 飞叶遁影  | 樹人の進撃 |
| MaokaiE | Sapling Toss    | 树苗投掷  | 扭曲樹精  | 扭曲树精  | 苗木投げ  |
| MaokaiR | Nature's Grasp  | 自然之握  | 詭林之握  | 诡林之握  | 大地の捕縛 |


### MasterYi
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Double Strike | 双重打击  | 雙重打擊  | 双重打击  | ダブルストライク  |
| AlphaStrike | Alpha Strike  | 阿尔法突袭 | 先聲奪人  | 先声夺人  | アルファストライク |
| Meditate    | Meditate      | 冥想    | 冥想    | 冥想    | 明鏡止水      |
| WujuStyle   | Wuju Style    | 无极剑道  | 無極劍道  | 无极剑道  | ウージュースタイル |
| Highlander  | Highlander    | 高原血统  | 高原血統  | 高原血统  | ハイランダー    |


### MissFortune
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                   | Love Tap     | 厄运的眷顾 | 愛的拍拍  | 爱的拍拍  | ラブタップ     |
| MissFortuneRicochetShot   | Double Up    | 一箭双雕  | 彈射    | 弹射    | ダブルアップ    |
| MissFortuneViciousStrikes | Strut        | 大步流星  | 趾高氣揚  | 趾高气扬  | ストラット     |
| MissFortuneScattershot    | Make It Rain | 枪林弹雨  | 槍林彈雨  | 枪林弹雨  | レイニングバレット |
| MissFortuneBulletTime     | Bullet Time  | 弹幕时间  | 彈幕    | 弹幕    | バレットタイム   |


### MonkeyKing
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                | Stone Skin        | 金刚不坏  | 仙山石猴  | 仙山石猴  | 岩の皮膚  |
| MonkeyKingDoubleAttack | Crushing Blow     | 粉碎打击  | 定海神兵  | 定海神兵  | 強棒打   |
| MonkeyKingDecoy        | Warrior Trickster | 真假猴王  | 分身術   | 分身术   | 戦士の幻惑 |
| MonkeyKingNimbus       | Nimbus Strike     | 腾云突击  | 筋斗突擊  | 筋斗突击  | 乱像猿技  |
| MonkeyKingSpinToWin    | Cyclone           | 大闹天宫  | 無極風暴  | 无极风暴  | 旋風猿舞  |


### Mordekaiser
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Darkness Rise  | 黑暗起兮  | 暗崛    | 暗崛    | 無窮の闇  |
| MordekaiserQ | Obliterate     | 破灭之锤  | 泯殺    | 泯杀    | 滅魂の一撃 |
| MordekaiserW | Indestructible | 不坏之身  | 不滅之軀  | 不灭之躯  | 不滅の鎧  |
| MordekaiserE | Death's Grasp  | 断魂一扼  | 死之爪   | 死之爪   | 死の呪縛  |
| MordekaiserR | Realm of Death | 轮回绝境  | 死亡領域  | 死亡领域  | 死の国   |

  
### Morgana
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Soul Siphon      | 灵魂吸取  | 靈魂虹吸  | 灵魂虹吸  | ソウルサイフォン |
| MorganaQ | Dark Binding     | 暗之禁锢  | 暗影禁錮  | 暗影禁锢  | ダークバインド  |
| MorganaW | Tormented Shadow | 折磨之影  | 痛苦腐蝕  | 痛苦腐蚀  | 苦悶の影     |
| MorganaE | Black Shield     | 黑暗之盾  | 黑暗之盾  | 黑暗之盾  | ブラックシールド |
| MorganaR | Soul Shackles    | 灵魂镣铐  | 靈魂枷鎖  | 灵魂枷锁  | 魂の足枷     |

  
### Nami
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Surging Tides         | 踏浪之行  | 疾速波濤  | 疾速波涛  | さざなみの後押し |
| NamiQ   | Aqua Prison           | 碧波之牢  | 禁錮水牢  | 禁锢水牢  | 水の牢獄     |
| NamiW   | Ebb and Flow          | 冲击之潮  | 跳躍水柱  | 跳跃水柱  | 潮の流れ     |
| NamiE   | Tidecaller's Blessing | 唤潮之佑  | 深海恩賜  | 深海恩赐  | 潮使いの祝福   |
| NamiR   | Tidal Wave            | 怒涛之啸  | 驚滔駭浪  | 惊滔骇浪  | 海神の舞     |


### Nasus
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Soul Eater        | 吞噬灵魂  | 食魂者   | 食魂者   | ソウルイーター    |
| NasusQ  | Siphoning Strike  | 汲魂痛击  | 虹吸打擊  | 虹吸打击  | サイフォンストライク |
| NasusW  | Wither            | 枯萎    | 枯萎    | 枯萎    | ウィザー       |
| NasusE  | Spirit Fire       | 灵魂烈焰  | 靈魂烈焰  | 灵魂烈焰  | スピリットファイア  |
| NasusR  | Fury of the Sands | 死神降临  | 死神降臨  | 死神降临  | アヌビスの怒り    |


### Nautilus
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive              | Staggering Blow | 排山倒海  | 沉重打擊  | 沉重打击  | 鉄の錨   |
| NautilusAnchorDrag   | Dredge Line     | 疏通航道  | 深淵鐵錨  | 深渊铁锚  | 錨投げ   |
| NautilusPiercingGaze | Titan's Wrath   | 泰坦之怒  | 巨人之怒  | 巨人之怒  | 大海の激憤 |
| NautilusSplashZone   | Riptide         | 暗流涌动  | 鋼鐵怒濤  | 钢铁怒涛  | 粉砕水   |
| NautilusGrandLine    | Depth Charge    | 深海冲击  | 潛航衝擊  | 潜航冲击  | 爆雷発射  |


### Neeko
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Inherent Glamour | 天生幻魅  | 原生模影  | 原生模影  | 駆け巡る色彩     |
| NeekoQ  | Blooming Burst   | 盛开花种  | 爆裂艷花  | 爆裂艳花  | 弾ける花弁      |
| NeekoW  | Shapesplitter    | 两生花影  | 擬態分裂  | 拟态分裂  | シェイプスプリッター |
| NeekoE  | Tangle-Barbs     | 缠结倒刺  | 螺旋刺花  | 螺旋刺花  | からまれ！      |
| NeekoR  | Pop Blossom      | 怒放    | 萬紫千紅  | 万紫千红  | ポップブロッサム   |


### Nidalee
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Prowl                   | 寻觅        | 穿梭        | 穿梭        | 品定め        |
| JavelinToss       | Javelin Toss / Takedown | 标枪投掷 / 推倒 | 標槍投擲 ／ 擊倒 | 标枪投掷 ／ 击倒 | 槍投げ/テイクダウン |
| Bushwhack         | Bushwhack / Pounce      | 丛林伏击 / 猛扑 | 叢林伏擊 ／ 猛撲 | 丛林伏击 ／ 猛扑 | 虎挟み/ジャンプ   |
| PrimalSurge       | Primal Surge / Swipe    | 野性奔腾 / 挥击 | 野性奔騰 ／ 揮擊 | 野性奔腾 ／ 挥击 | 高揚/クロウ     |
| AspectOfTheCougar | Aspect Of The Cougar    | 美洲狮形态     | 美洲獅       | 美洲狮       | クーガーの心     |


### Nocturne
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                   | Umbra Blades       | 暗影之刃  | 闇影幽刃  | 闇影幽刃  | 夢幻斬    |
| NocturneDuskbringer       | Duskbringer        | 梦魇之径  | 黃昏渠道  | 黄昏渠道  | 闇の手    |
| NocturneShroudofDarkness  | Shroud of Darkness | 黑暗庇护  | 夜幕庇護  | 夜幕庇护  | 漆黒の帳   |
| NocturneUnspeakableHorror | Unspeakable Horror | 无言恐惧  | 深宵斷魂  | 深宵断魂  | 底知れぬ恐怖 |
| NocturneParanoia          | Paranoia           | 鬼影重重  | 無盡夢魘  | 无尽梦魇  | パラノイア  |


### Nunu
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Call of the Freljord   | 弗雷尔卓德的召唤 | 弗雷爾卓德之喚 | 弗雷尔卓德之唤 | フレヨルドの呼び声  |
| NunuQ   | Consume                | 吞噬       | 吞噬      | 吞噬      | 丸かじり       |
| NunuW   | Biggest Snowball Ever! | 史上最大雪球！  | 巨無霸雪球！  | 巨无霸雪球！  | 超特大の雪玉！    |
| NunuE   | Snowball Barrage       | 雪球飞射     | 雪球連擊    | 雪球连击    | 雪玉連射       |
| NunuR   | Absolute Zero          | 绝对零度     | 絕對零度    | 绝对零度    | アブソリュート・ゼロ |



### Olaf
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Berserker Rage  | 狂战之怒  | 狂戰之怒  | 狂战之怒  | 狂戦士の怒り |
| OlafAxeThrowCast    | Undertow        | 逆流投掷  | 逆流投擲  | 逆流投掷  | 斧投げ    |
| OlafFrenziedStrikes | Vicious Strikes | 残暴打击  | 殘暴打擊  | 残暴打击  | 残忍な斧   |
| OlafRecklessStrike  | Reckless Swing  | 鲁莽挥击  | 魯莽揮擊  | 鲁莽挥击  | 捨て身切り  |
| OlafRagnarok        | Ragnarok        | 诸神黄昏  | 諸神黃昏  | 诸神黄昏  | ラグナロク  |


### Orianna
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                 | Clockwork Windup    | 发条协奏   | 魔法發條    | 魔法发条    | ぜんまい仕掛け        |
| OrianaIzunaCommand      | Command: Attack     | 指令：攻击  | 指令：貫穿   | 指令：贯穿   | オーダー: 攻撃       |
| OrianaDissonanceCommand | Command: Dissonance | 指令：杂音  | 指令：失衡   | 指令：失衡   | オーダー: 乱磁場      |
| OrianaRedactCommand     | Command: Protect    | 指令：防卫  | 指令：守護   | 指令：守护   | オーダー: 防御       |
| OrianaDetonateCommand   | Command: Shockwave  | 指令：冲击波 | 終極指令：脈衝 | 终极指令：脉冲 | オーダー: ショックウェーブ |


### Ornn
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Living Forge          | 活体锻炉    | 活火爐    | 活火炉    | 歩く鍛冶場   |
| OrnnQ   | Volcanic Rupture      | 火山突堑    | 火山脈動   | 火山脉动   | 溶岩隆起    |
| OrnnW   | Bellows Breath        | 风箱炎息    | 熾焰吹息   | 炽焰吹息   | ふいごの息   |
| OrnnE   | Searing Charge        | 炽烈冲锋    | 熔岩俯衝   | 熔岩俯冲   | 灼熱の突撃   |
| OrnnR   | Call of the Forge God | 熔铸之神的召唤 | 鑄火者的呼喚 | 铸火者的呼唤 | 鍛冶神の呼び声 |

  
### Pantheon
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive   | Mortal Will    | 矢志不退  | 凡人堅志  | 凡人坚志  | 定命の意志   |
| PantheonQ | Comet Spear    | 贯星长枪  | 彗星戰矛  | 彗星战矛  | 彗星の槍    |
| PantheonW | Shield Vault   | 斗盾跃击  | 盾之躍擊  | 盾之跃击  | 跳撃の盾    |
| PantheonE | Aegis Assault  | 神佑枪阵  | 聖盾猛襲  | 圣盾猛袭  | イージスの猛攻 |
| PantheonR | Grand Starfall | 大荒星陨  | 星殞衝擊  | 星殒冲击  | 偉大なる星路  |


### Poppy
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Iron Ambassador    | 钢铁大使  | 鋼鐵使者  | 钢铁使者  | 鋼鉄の大使     |
| PoppyQ  | Hammer Shock       | 圣锤猛击  | 戰槌衝擊  | 战槌冲击  | ハンマーショック  |
| PoppyW  | Steadfast Presence | 坚定风采  | 堅定不移  | 坚定不移  | ステッドファスト  |
| PoppyE  | Heroic Charge      | 英勇冲锋  | 英勇衝鋒  | 英勇冲锋  | ヒロイックチャージ |
| PoppyR  | Keeper's Verdict   | 持卫的裁决 | 守護者裁決 | 守护者裁决 | 守護者の鉄鎚    


### Pyke
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Gift of the Drowned Ones | 溺水之幸  | 血港淹禮  | 血港淹礼  | 沈みし者の力    |
| PykeQ   | Bone Skewer              | 透骨尖钉  | 刺骨串叉  | 刺骨串叉  | ボーンスキューア  |
| PykeW   | Ghostwater Dive          | 幽潭潜行  | 幽海深潛  | 幽海深潜  | ゴーストウォーター |
| PykeE   | Phantom Undertow         | 魅影浪洄  | 溺流鬼影  | 溺流鬼影  | 亡者の引き波    |
| PykeR   | Death From Below         | 涌泉之恨  | 汪洋死域  | 汪洋死域  | 水底の急襲     |


### Qiyana
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Royal Privilege                 | 凌人贵气          | 皇家特權            | 皇家特权            | 女帝の威風             |
| QiyanaQ | Elemental Wrath / Edge of Ixtal | 元素之怒 / 以绪塔尔之锋 | 元素之怒 / 伊克斯塔爾迴旋刀 | 元素之怒 / 伊克斯塔尔回旋刀 | エレメントの怒り/イシュタルの切先 |
| QiyanaW | Terrashape                      | 方圆塑令          | 元素之形            | 元素之形            | 大地の力              |
| QiyanaE | Audacity                        | 天纵之勇          | 勇往直前            | 勇往直前            | 俊烈                |
| QiyanaR | Supreme Display of Talent       | 惊才绝景          | 大顯身手            | 大显身手            | 天賦絢爛              |


### Quinn
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Harrier            | 侵扰    | 追獵印記  | 追猎印记  | 鷲匠    |
| QuinnQ  | Blinding Assault   | 炫目攻势  | 飛鷹突擊  | 飞鹰突击  | 暗闇の強襲 |
| QuinnW  | Heightened Senses  | 敏锐感知  | 強化感知  | 强化感知  | 鷲の眼   |
| QuinnE  | Vault              | 旋翔掠杀  | 完美奇襲  | 完美奇袭  | 飛翔撃   |
| QuinnR  | Behind Enemy Lines | 深入敌后  | 絕命殺戮  | 绝命杀戮  | 相棒    |


### Rakan
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Fey Feathers   | 异色羽裳  | 奇異羽篷  | 奇异羽篷  | 神秘の翼     |
| RakanQ  | Gleaming Quill | 微光飞翎  | 癒光飛翎  | 愈光飞翎  | キラリ羽根    |
| RakanW  | Grand Entrance | 盛大登场  | 盛大登場  | 盛大登场  | 華麗なる登場   |
| RakanE  | Battle Dance   | 轻舞成双  | 戰鬥舞踊  | 战斗舞踊  | バトルダンス   |
| RakanR  | The Quickness  | 惊鸿过隙  | 迷心迅步  | 迷心迅步  | みんなオレに夢中 |


### Rammus
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Spiked Shell        | 锥刺甲壳  | 錐刺甲殼  | 锥刺甲壳  | トゲトゲ   |
| PowerBall         | Powerball           | 动力冲刺  | 動力衝刺  | 动力冲刺  | ころころ   |
| DefensiveBallCurl | Defensive Ball Curl | 尖刺防御  | 尖刺防禦  | 尖刺防御  | かたくなる  |
| PuncturingTaunt   | Frenzying Taunt     | 狂乱嘲讽  | 披甲怒嘲  | 披甲怒嘲  | ぴりぴり   |
| Tremors2          | Soaring Slam        | 冲天猛撞  | 飛天動地  | 飞天动地  | どーんどーん |


### RekSai
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Fury of the Xer'Sai         | 艾克塞之怒       | 憤怒沙蟲      | 愤怒沙虫      | ゼル＝サイの怒り   |
| RekSaiQ        | Queen's Wrath / Prey Seeker | 女王之怒 / 猎物搜寻 | 女王之怒/尋找獵物 | 女王之怒/寻找猎物 | 女王の怒り/獲物定め |
| RekSaiW        | Burrow / Un-burrow          | 遁地 / 破土而出   | 深掘/猛襲     | 深掘/猛袭     | 潜伏/襲撃      |
| RekSaiE        | Furious Bite / Tunnel       | 狂野之噬 / 挖掘隧道 | 狂食/翻山     | 狂食/翻山     | 激情の牙/掘削    |
| RekSaiRWrapper | Void Rush                   | 虚空猛冲        | 虛空疾行      | 虚空疾行      | ヴォイドラッシュ   |


### Rell
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Break the Mold         | 溃敌沉力   | 破鑄者     | 破铸者     | 革新の鬨        |
| RellQ          | Shattering Strike      | 裂阵     | 鐵碎之擊    | 铁碎之击    | 破鋼撃         |
| RellW_Dismount | Ferromancy: Crash Down | 驭铁术：轰落 | 馭鐵之術：解構 | 驭铁之术：解构 | フェロマンシー: 装着 |
| RellE          | Attract and Repel      | 挥斥     | 相吸相斥    | 相吸相斥    | 鋼の絆/排撃      |
| RellR          | Magnet Storm           | 极涌     | 磁能風暴    | 磁能风暴    | 磁気嵐流        |


### Renekton
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                  | Reign of Anger    | 怒之领域  | 怒不可遏  | 怒不可遏  | 激情の支配        |
| RenektonCleave           | Cull the Meek     | 暴君狂击  | 弱肉強食  | 弱肉强食  | ミートカット       |
| RenektonPreExecute       | Ruthless Predator | 冷酷捕猎  | 庖丁解牛  | 庖丁解牛  | メッタ斬り        |
| RenektonSliceAndDice     | Slice and Dice    | 横冲直撞  | 大切八塊  | 大切八块  | スライス・アンド・ダイス |
| RenektonReignOfTheTyrant | Dominus           | 终极统治  | 君臨天下  | 君临天下  | セベクの怒り       |


### Rengar
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Unseen Predator    | 无形掠食者 | 潛行怒獅  | 潜行怒狮  | 見えざる襲撃者 |
| RengarQ | Savagery           | 残忍无情  | 兇殘打擊  | 凶残打击  | 逆上      |
| RengarW | Battle Roar        | 战争咆哮  | 怒獅戰吼  | 怒狮战吼  | 狩りの雄叫び  |
| RengarE | Bola Strike        | 套索打击  | 狩獵拋繩  | 狩猎抛绳  | 鉄球の投げ縄  |
| RengarR | Thrill of the Hunt | 狩猎律动  | 血性獵殺  | 血性猎杀  | 狩猟本能    |


### Riven
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Runic Blade        | 符文之刃  | 符文破刃  | 符文破刃  | ルーンブレード |
| RivenTriCleave      | Broken Wings       | 折翼之舞  | 斷罪之翼  | 断罪之翼  | 折れた翼    |
| RivenMartyr         | Ki Burst           | 震魂怒吼  | 符文衝擊  | 符文冲击  | 気功破     |
| RivenFeint          | Valor              | 勇往直前  | 勇者無敵  | 勇者无敌  | 勇躍      |
| RivenFengShuiEngine | Blade of the Exile | 放逐之锋  | 放逐之刃  | 放逐之刃  | 追放者の剣   |


### Rumble
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive            | Junkyard Titan  | 机械重组  | 泰坦熱能  | 泰坦热能  | ポンコツタイタン   |
| RumbleFlameThrower | Flamespitter    | 纵火盛宴  | 火焰噴射器 | 火焰喷射器 | スピットファイア   |
| RumbleShield       | Scrap Shield    | 破碎护盾  | 鐵屑電磁盾 | 铁屑电磁盾 | ジャンクシールド   |
| RumbleGrenade      | Electro Harpoon | 电子鱼叉  | 高壓電魚叉 | 高压电鱼叉 | エレクトロハープーン |
| RumbleCarpetBomb   | The Equalizer   | 恒温灼烧  | 等離子飛彈 | 等离子飞弹 | イコライザー     |


### Ryze
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Arcane Mastery | 奥术专精  | 奧術專精  | 奥术专精  | 古代の呪術    |
| RyzeQWrapper | Overload       | 超负荷   | 超負荷   | 超负荷   | オーバーロード  |
| RyzeW        | Rune Prison    | 符文禁锢  | 符文禁錮  | 符文禁锢  | ルーンプリズン  |
| RyzeE        | Spell Flux     | 法术涌动  | 法術湧動  | 法术涌动  | スペルフラックス |
| RyzeR        | Realm Warp     | 曲境折跃  | 扭轉之境  | 扭转之境  | ポータルワープ  |


### Samira
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Daredevil Impulse | 悍勇本色  | 敢死風采  | 敢死风采  | デアデビルインパルス |
| SamiraQ | Flair             | 交火    | 狂戰本能  | 狂战本能  | フレア        |
| SamiraW | Blade Whirl       | 锋旋    | 劍刃風暴  | 剑刃风暴  | ブレードワール    |
| SamiraE | Wild Rush         | 狂飙    | 狂野突進  | 狂野突进  | ワイルドラッシュ   |
| SamiraR | Inferno Trigger   | 炼狱扳机  | 地獄火狂襲 | 地狱火狂袭 | インフェルノトリガー |


### Sejuani
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Fury of the North | 北地之怒  | 北境之怒  | 北境之怒  | 極北の激憤      |
| SejuaniQ | Arctic Assault    | 极寒突袭  | 極地衝刺  | 极地冲刺  | 猪突凍進       |
| SejuaniW | Winter's Wrath    | 凛冬之怒  | 凜冬狂怒  | 凛冬狂怒  | 氷河の怒り      |
| SejuaniE | Permafrost        | 永冻领域  | 永恆凍土  | 永恒冻土  | 永久凍土       |
| SejuaniR | Glacial Prison    | 极冰寒狱  | 冰河籠牢  | 冰河笼牢  | グレイシャルプリズン |


### Senna
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Absolution              | 赦除    | 赦罪    | 赦罪    | 魂の赦し       |
| SennaQ  | Piercing Darkness       | 黑暗洞灭  | 刺骨幽闇  | 刺骨幽闇  | ピアシングダークネス |
| SennaW  | Last Embrace            | 无尽厮守  | 終末之擁  | 终末之拥  | 最期の抱擁      |
| SennaE  | Curse of the Black Mist | 黑雾咒附  | 黯霧詛咒  | 黯雾诅咒  | 黒き霧の呪い     |
| SennaR  | Dawning Shadow          | 暗影燎原  | 黎明之影  | 黎明之影  | ドーニングシャドウ  |


### Seraphine
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive    | Stage Presence | 星光漫射  | 耀眼星光     | 耀眼星光     | ステージプレゼンス |
| SeraphineQ | High Note      | 清籁穿云  | 樂音高亢     | 乐音高亢     | ハイノート     |
| SeraphineW | Surround Sound | 聚和心声  | 繞樑歌聲     | 绕梁歌声     | サラウンドサウンド |
| SeraphineE | Beat Drop      | 增幅节拍  | 迷人節奏     | 迷人节奏     | ビートドロップ   |
| SeraphineR | Encore         | 炫音返场  | 要不要來首安可曲 | 要不要来首安可曲 | アンコール     |


### Sett
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Pit Grit         | 沙场豪情  | 恆毅之泉  | 恒毅之泉  | ファイティングスピリット |
| SettQ   | Knuckle Down     | 屈人之威  | 懾人猛拳  | 慑人猛拳  | ナックルダウン      |
| SettW   | Haymaker         | 蓄意轰拳  | 獸魂轟拳  | 兽魂轰拳  | ヘイメイカー       |
| SettE   | Facebreaker      | 强手裂颅  | 碎顱猛擊  | 碎颅猛击  | フェイスブレイカー    |
| SettR   | The Show Stopper | 叹为观止  | 嘆為觀止  | 叹为观止  | ショーストッパー     |


### Shaco
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive         | Backstab        | 背刺    | 背刺    | 背刺    | バックスタブ  |
| Deceive         | Deceive         | 欺诈魔术  | 欺詐魔術  | 欺诈魔术  | 幻惑      |
| JackInTheBox    | Jack In The Box | 惊吓魔盒  | 驚嚇魔盒  | 惊吓魔盒  | びっくり箱   |
| TwoShivPoison   | Two-Shiv Poison | 双面毒刃  | 雙面毒刃  | 双面毒刃  | ポイズンダガー |
| HallucinateFull | Hallucinate     | 幻像    | 幻象    | 幻象    | ハルシネイト  |


### Shen
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Ki Barrier       | 忍法！气合盾    | 凝氣盾   | 凝气盾   | 内気功   |
| ShenQ   | Twilight Assault | 奥义！暮临     | 暮光強襲  | 暮光强袭  | 護刃招来  |
| ShenW   | Spirit's Refuge  | 奥义！魂佑     | 靈氣庇護  | 灵气庇护  | 防人の帳  |
| ShenE   | Shadow Dash      | 奥义！影缚     | 影襲    | 影袭    | 殺気駆け  |
| ShenR   | Stand United     | 秘奥义！慈悲度魂落 | 並肩作戰  | 并肩作战  | 瞬身護法  |


### Shyvana
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive               | Fury of the Dragonborn | 龙族之怒  | 龍裔之怒  | 龙裔之怒  | 龍血の憤怒   |
| ShyvanaDoubleAttack   | Twin Bite              | 龙牙突刺  | 雙龍聚首  | 双龙聚首  | ツインバイト  |
| ShyvanaImmolationAura | Burnout                | 烈火燎原  | 聖龍怒火  | 圣龙怒火  | バーンアウト  |
| ShyvanaFireball       | Flame Breath           | 烈焰吐息  | 龍之吐息  | 龙之吐息  | フレイムブレス |
| ShyvanaTransformCast  | Dragon's Descent       | 魔龙降世  | 真龍轉生  | 真龙转生  | 龍族の血統   |


### Singed
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Noxious Slipstream | 剧毒冲流  | 毒氣推進  | 毒气推进  | スリップストリーム |
| PoisonTrail    | Poison Trail       | 剧毒踪迹  | 劇毒蹤跡  | 剧毒踪迹  | 毒の軌跡      |
| MegaAdhesive   | Mega Adhesive      | 强力粘胶  | 強力粘膠  | 强力粘胶  | 強力粘着剤     |
| Fling          | Fling              | 过肩摔   | 過肩摔   | 过肩摔   | すくい投げ     |
| InsanityPotion | Insanity Potion    | 疯狂药剂  | 瘋狂藥劑  | 疯狂药剂  | 狂人のポーション  |


### Sion
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Glory in Death        | 死亡荣耀  | 光榮戰死  | 光荣战死  | 名誉ある死  |
| SionQ   | Decimating Smash      | 残虐猛击  | 巨幅毀滅  | 巨幅毁灭  | 破滅の斧   |
| SionW   | Soul Furnace          | 灵魂熔炉  | 魂魄熔爐  | 魂魄熔炉  | 魂の炉心   |
| SionE   | Roar of the Slayer    | 杀手怒吼  | 殺戮怒吼  | 杀戮怒吼  | 殺意の雄叫び |
| SionR   | Unstoppable Onslaught | 蛮横冲撞  | 猛烈狂擊  | 猛烈狂击  | 猪突猛進   |


### Sivir
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Fleet of Foot   | 敏锐疾行  | 戰鬥動能  | 战斗动能  | 戦駆け       |
| SivirQ  | Boomerang Blade | 回旋之刃  | 迴旋之刃  | 回旋之刃  | ブーメランブレード |
| SivirW  | Ricochet        | 弹射    | 十字彈射  | 十字弹射  | 跳刃        |
| SivirE  | Spell Shield    | 法术护盾  | 法術護盾  | 法术护盾  | スペルシールド   |
| SivirR  | On The Hunt     | 狩猎    | 狩獵    | 狩猎    | 戦姫の号令     |


### Skarner
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive              | Crystal Spires          | 水晶尖塔  | 水晶尖塔  | 水晶尖塔  | クリスタルスピア   |
| SkarnerVirulentSlash | Crystal Slash           | 水晶横扫  | 水晶斬擊  | 水晶斩击  | クリスタルスラッシュ |
| SkarnerExoskeleton   | Crystalline Exoskeleton | 水晶蝎甲  | 結晶骨骼  | 结晶骨骼  | クリスタリング    |
| SkarnerFracture      | Fracture                | 晶体破碎  | 水晶塵爆  | 水晶尘爆  | フラクチャー     |
| SkarnerImpale        | Impale                  | 晶状毒刺  | 蠍尾穿刺  | 蝎尾穿刺  | インペイル      |


### Sona
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Power Chord          | 能量和弦  | 力量和絃  | 力量和弦  | パワーコード     |
| SonaQ   | Hymn of Valor        | 英勇赞美诗 | 英勇讚美詩 | 英勇赞美诗 | ヒム・オブ・ヴァロー |
| SonaW   | Aria of Perseverance | 坚毅咏叹调 | 堅毅詠嘆調 | 坚毅咏叹调 | パーセヴァランス   |
| SonaE   | Song of Celerity     | 迅捷奏鸣曲 | 迅捷奏鳴曲 | 迅捷奏鸣曲 | セレリティ      |
| SonaR   | Crescendo            | 狂舞终乐章 | 狂舞終樂章 | 狂舞终乐章 | クレッシェンド    |


### Soraka
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Salvation       | 拯救    | 群星指路  | 群星指路  | 救済の足音  |
| SorakaQ | Starcall        | 流星坠落  | 殞星召喚  | 殒星召唤  | 星のささやき |
| SorakaW | Astral Infusion | 星之灌注  | 星之祝福  | 星之祝福  | 星霊の癒し  |
| SorakaE | Equinox         | 星体结界  | 寂靜星河  | 寂静星河  | 星の静寂   |
| SorakaR | Wish            | 祈愿    | 祈願    | 祈愿    | 星に願いを  |


### Swain
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Ravenous Flock    | 狂食鸦群  | 群鴉盛宴  | 群鸦盛宴  | 恐襲の魔鴉 |
| SwainQ  | Death's Hand      | 解脱之触  | 靈魂拷問  | 灵魂拷问  | 死の手   |
| SwainW  | Vision of Empire  | 帝国视界  | 真知魔眼  | 真知魔眼  | 帝国の眼  |
| SwainE  | Nevermove         | 永不复行  | 影之爪   | 影之爪   | 束縛の爪  |
| SwainR  | Demonic Ascension | 恶魔升华  | 魔君降生  | 魔君降生  | 魔帝戴冠  |


### Sylas
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Petricite Burst  | 破敌禁法  | 反魔法英石衝擊     | 反魔法英石冲击     | ペトリサイトバースト |
| SylasQ  | Chain Lash       | 锁链鞭击  | 鍊斬          | 链斩          | 鎖の鞭        |
| SylasW  | Kingslayer       | 弑君突刺  | 弒君之道        | 弑君之道        | 王殺し        |
| SylasE  | Abscond / Abduct | 潜掠/强掳 | 逆罪突進 / 罪獄鍊罰 | 逆罪突进 / 罪狱链罚 | 逃亡/拉致      |
| SylasR  | Hijack           | 其人之道  | 盜技禁鍊        | 盗技禁链        | 乗っ取り       |


### Syndra
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Transcendent     | 卓尔不凡  | 卓越    | 卓越    | 絶大なる魔力  |
| SyndraQ | Dark Sphere      | 暗黑法球  | 黑暗星體  | 黑暗星体  | ダークスフィア |
| SyndraW | Force of Will    | 驱使念力  | 意志之力  | 意志之力  | ダークフォース |
| SyndraE | Scatter the Weak | 弱者退散  | 虛弱潰散  | 虚弱溃散  | 闇の波導    |
| SyndraR | Unleashed Power  | 能量倾泻  | 超能解放  | 超能解放  | 魔力の奔流   |

### TahmKench
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive       | An Acquired Taste | 培养品味  | 品味獨到  | 品味独到  | 舌慣らし   |
| TahmKenchQ    | Tongue Lash       | 巨舌鞭笞  | 毒舌    | 毒舌    | 味見     |
| TahmKenchW    | Devour            | 大快朵颐  | 大快朵頤  | 大快朵颐  | 丸呑み    |
| TahmKenchE    | Thick Skin        | 厚实表皮  | 血多皮厚  | 血多皮厚  | ゆるゆる皮膜 |
| TahmKenchNewR | Abyssal Voyage    | 深渊潜航  | 遨遊深淵  | 遨游深渊  | 船旅     |


### Taliyah
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive    | Rock Surfing    | 浮石冲   | 馭石之術  | 驭石之术  | ロックサーフィン   |
| TaliyahQ   | Threaded Volley | 石穿    | 旋舞飛岩  | 旋舞飞岩  | スレッドボレー    |
| TaliyahWVC | Seismic Shove   | 岩突    | 震地之擊  | 震地之击  | サイズミックシャーブ |
| TaliyahE   | Unraveled Earth | 撒石阵   | 碎裂地表  | 碎裂地表  | アンレイベルアース  |
| TaliyahR   | Weaver's Wall   | 墙幔    | 編織者之牆 | 编织者之墙 | ウィーバーウォール  |


### Talon
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Blade's End      | 刀锋之末    | 終焉殘刃  | 终焉残刃  | 血塗られし慈悲  |
| TalonQ  | Noxian Diplomacy | 诺克萨斯式外交 | 諾城王道  | 诺城王道  | ノクサスの刃   |
| TalonW  | Rake             | 斩草除根    | 迴力匕首  | 回力匕首  | 飛燕手裏剣    |
| TalonE  | Assassin's Path  | 刺客之道    | 刺客身法  | 刺客身法  | 暗殺者の跳躍   |
| TalonR  | Shadow Assault   | 暗影突袭    | 暗影突襲  | 暗影突袭  | シャドウアサルト |

  
### Taric
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Bravado           | 正气凌人  | 智勇雙全  | 智勇双全  | ブラバド        |
| TaricQ  | Starlight's Touch | 星光之触  | 星光之觸  | 星光之触  | スターライトタッチ   |
| TaricW  | Bastion           | 坚毅壁垒  | 雙星壁壘  | 双星壁垒  | バスティオン      |
| TaricE  | Dazzle            | 炫光    | 失能眩光  | 失能眩光  | ダズル         |
| TaricR  | Cosmic Radiance   | 宇宙之辉  | 宇宙光彩  | 宇宙光彩  | コズミックレディアンス |


### Teemo
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Guerrilla Warfare | 游击队军备 | 約德爾游擊隊 | 约德尔游击队 | やぶからヨードル |
| BlindingDart | Blinding Dart     | 致盲吹箭  | 致盲吹箭   | 致盲吹箭   | 目つぶしダーツ  |
| MoveQuick    | Move Quick        | 小莫快跑  | 衝刺     | 冲刺     | 駆け足！     |
| ToxicShot    | Toxic Shot        | 毒性射击  | 劇毒射擊   | 剧毒射击   | 毒たっぷり吹き矢 |
| TeemoRCast   | Noxious Trap      | 种蘑菇   | 毒性陷阱   | 毒性陷阱   | 毒キノコ     |


### Thresh
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive      | Damnation      | 地狱诅咒  | 靈魂饗宴  | 灵魂飨宴  | 魂の束縛  |
| ThreshQ      | Death Sentence | 死亡判决  | 死亡宣告  | 死亡宣告  | 死の宣告  |
| ThreshW      | Dark Passage   | 魂引之灯  | 鬼影燈籠  | 鬼影灯笼  | 嘆きの魂灯 |
| ThreshE      | Flay           | 厄运钟摆  | 懾魂掃蕩  | 慑魂扫荡  | 絶望の鎖  |
| ThreshRPenta | The Box        | 幽冥监牢  | 惡靈領域  | 恶灵领域  | 魂の牢獄  |


### Tristana
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive   | Draw a Bead      | 瞄准    | 校準射擊  | 校准射击  | ドロー＆グロー   |
| TristanaQ | Rapid Fire       | 急速射击  | 急速射擊  | 急速射击  | ラピッドファイア  |
| TristanaW | Rocket Jump      | 火箭跳跃  | 火箭跳躍  | 火箭跳跃  | ロケットジャンプ  |
| TristanaE | Explosive Charge | 爆炸火花  | 爆炸射擊  | 爆炸射击  | ヨードルグレネード |
| TristanaR | Buster Shot      | 毁灭射击  | 毀滅射擊  | 毁灭射击  | バスターショット  |


### Trundle
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | King's Tribute | 国王的贡品 | 帝王獻祭  | 帝王献祭  | 王への貢物  |
| TrundleTrollSmash | Chomp          | 利齿撕咬  | 狂野撕咬  | 狂野撕咬  | 咬み付き   |
| trundledesecrate  | Frozen Domain  | 冰封领域  | 極凍領地  | 极冻领地  | 凍てつく大地 |
| TrundleCircle     | Pillar of Ice  | 寒冰之柱  | 狡詰冰柱  | 狡诘冰柱  | 氷冷の柱   |
| TrundlePain       | Subjugate      | 强权至上  | 盛怒霸體  | 盛怒霸体  | 暴虐なる搾取 |


### Tryndamere
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Battle Fury    | 战斗狂怒  | 戰鬥狂怒  | 战斗狂怒  | 戦場の咆哮    |
| TryndamereQ | Bloodlust      | 嗜血杀戮  | 嗜血殺戮  | 嗜血杀戮  | 血の欲望     |
| TryndamereW | Mocking Shout  | 蔑视    | 嘲諷    | 嘲讽    | 嘲りの叫び    |
| TryndamereE | Spinning Slash | 旋风斩   | 旋風斬   | 旋风斩   | スピンスラッシュ |
| UndyingRage | Undying Rage   | 无尽怒火  | 無盡怒火  | 无尽怒火  | 不死の憤激    |


### TwistedFate
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive         | Loaded Dice  | 灌铅骰子  | 灌鉛骰子  | 灌铅骰子  | イカサマダイス |
| WildCards       | Wild Cards   | 万能牌   | 萬能牌   | 万能牌   | ワイルドカード |
| PickACard       | Pick a Card  | 选牌    | 選牌    | 选牌    | ドロー     |
| CardmasterStack | Stacked Deck | 卡牌骗术  | 卡牌騙術  | 卡牌骗术  | スタックデッキ |
| Destiny         | Destiny      | 命运    | 命運    | 命运    | デスティニー  |


### Twitch
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Deadly Venom   | 死亡毒液  | 毒性爆發      | 毒性爆发      | スゴイ毒ダ！   |
| TwitchHideInShadows | Ambush         | 埋伏    | 潛伏        | 潜伏        | オイラだヨ！   |
| TwitchVenomCask     | Venom Cask     | 剧毒之桶  | 虛弱之毒      | 虚弱之毒      | コイツを食らエ！ |
| TwitchExpunge       | Contaminate    | 毒性爆发  | 毒性爆發      | 毒性爆发      | ボーン！     |
| TwitchFullAutomatic | Spray and Pray | 火力全开  | 噴射，然後祈禱吧！ | 喷射，然后祈祷吧！ | ヒャッハー！   |


### Udyr
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive           | Monkey's Agility | 灵猴敏捷  | 靈猴敏捷  | 灵猴敏捷  | 猩々の型  |
| UdyrTigerStance   | Tiger Stance     | 猛虎姿态  | 猛虎姿態  | 猛虎姿态  | 猛虎の型  |
| UdyrTurtleStance  | Turtle Stance    | 灵龟姿态  | 靈龜姿態  | 灵龟姿态  | 亀の型   |
| UdyrBearStance    | Bear Stance      | 巨熊姿态  | 巨熊姿態  | 巨熊姿态  | 熊の型   |
| UdyrPhoenixStance | Phoenix Stance   | 火凤姿态  | 火鳳姿態  | 火凤姿态  | 不死鳥の型 |


### Urgot
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Echoing Flames    | 回响烈焰    | 振盪火砲  | 振荡火炮  | エコーフレイム  |
| UrgotQ  | Corrosive Charge  | 腐蚀电荷    | 酸性榴彈  | 酸性榴弹  | コラプトシェル  |
| UrgotW  | Purge             | 净除      | 殺戮射擊  | 杀戮射击  | パージ      |
| UrgotE  | Disdain           | 鄙弃      | 恐怖襲擊  | 恐怖袭击  | ディスデイン   |
| UrgotR  | Fear Beyond Death | 超越死亡的恐惧 | 索命虐殺  | 索命虐杀  | デスグラインダー |


### Varus
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Living Vengeance    | 复仇之欲  | 復仇怒火  | 复仇怒火  | 復讐の化身 |
| VarusQ  | Piercing Arrow      | 穿刺之箭  | 破甲箭   | 破甲箭   | 乾坤一擲  |
| VarusW  | Blighted Quiver     | 枯萎箭袋  | 荒蕪箭袋  | 荒芜箭袋  | 枯死の矢筒 |
| VarusE  | Hail of Arrows      | 恶灵箭雨  | 腐敗箭雨  | 腐败箭雨  | 滅びの矢雨 |
| VarusR  | Chain of Corruption | 腐败锁链  | 墮落連鎖  | 堕落连锁  | 穢れの連鎖 |


### Vayne
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive            | Night Hunter | 暗夜猎手  | 夜之狩獵  | 夜之狩猎  | ナイトハンター  |
| VayneTumble        | Tumble       | 闪避突袭  | 翻滾瞄準  | 翻滚瞄准  | タンブル     |
| VayneSilveredBolts | Silver Bolts | 圣银弩箭  | 神聖銀箭  | 神圣银箭  | シルバーボルト  |
| VayneCondemn       | Condemn      | 恶魔审判  | 重型弩箭  | 重型弩箭  | パニッシュメント |
| VayneInquisition   | Final Hour   | 终极时刻  | 死亡通緝  | 死亡通缉  | ファイナルアワー |


### Veigar
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Phenomenal Evil Power | 超凡邪力  | 極度邪惡能量 | 极度邪恶能量 | 偉大なる悪の力    |
| VeigarBalefulStrike | Baleful Strike        | 黑暗祭祀  | 黑暗祭祀   | 黑暗祭祀   | イーヴィルストライク |
| VeigarDarkMatter    | Dark Matter           | 黑暗物质  | 黑暗物質   | 黑暗物质   | ダークマター     |
| VeigarEventHorizon  | Event Horizon         | 扭曲空间  | 扭曲空間   | 扭曲空间   | イベントホライズン  |
| VeigarR             | Primordial Burst      | 能量爆裂  | 能量爆裂   | 能量爆裂   | メテオバースト    |


### Velkoz
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Organic Deconstruction       | 有机体解构    | 結構毀滅  | 结构毁灭  | 有機分解    |
| VelkozQ | Plasma Fission               | 等离子裂变    | 分裂電漿  | 分裂电浆  | 電離炸裂弾   |
| VelkozW | Void Rift                    | 虚空裂隙     | 虛空裂痕  | 虚空裂痕  | ヴォイドの裂谷 |
| VelkozE | Tectonic Disruption          | 构造分解     | 反物質瓦解 | 反物质瓦解 | 地殻砕裂    |
| VelkozR | Life Form Disintegration Ray | 生命形态瓦解射线 | 生化射線  | 生化射线  | 生体破壊光線  |


### Vi
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Blast Shield        | 爆裂护盾   | 爆破武裝  | 爆破武装  | ケンカの作法       |
| ViQ     | Vault Breaker       | 强能冲拳   | 蓄能衝擊  | 蓄能冲击  | 真っすぐいってぶっとばす |
| ViW     | Denting Blows       | 爆弹重拳   | 三重極限  | 三重极限  | メッタ打ち        |
| ViE     | Excessive Force     | 透体之劲   | 粉碎震波  | 粉碎震波  | おかわりだ        |
| ViR     | Assault and Battery | 天霸横空烈轰 | 火瀑連擊  | 火瀑连击  | 自慢の拳         |


### Viego
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Sovereign's Domination   | 君命已决  | 王權統御   | 王权统御   | 王の支配     |
| ViegoQ  | Blade of the Ruined King | 破败王剑  | 殞落王者之劍 | 殒落王者之剑 | 滅びの王剣    |
| ViegoW  | Spectral Maw             | 千载幽咽  | 冥魂之噬   | 冥魂之噬   | 亡霊の嘆き    |
| ViegoE  | Harrowed Path            | 茫茫焦土  | 幽影之徑   | 幽影之径   | 彷徨える苦悶   |
| ViegoR  | Heartbreaker             | 痛贯天灵  | 破心者    | 破心者    | ハートブレイカー |


### Viktor
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive             | Glorious Evolution | 光荣进化  | 榮光進化     | 荣光进化     | グロリアス エヴォリューション |
| ViktorPowerTransfer | Siphon Power       | 虹吸能量  | 能量守恆     | 能量守恒     | パワーブラスト         |
| ViktorGravitonField | Gravity Field      | 重力场   | 萬有引力產生裝置 | 万有引力产生装置 | グラビティフィールド      |
| ViktorDeathRay      | Death Ray          | 死亡射线  | 死亡射線     | 死亡射线     | デス・レイ           |
| ViktorChaosStorm    | Chaos Storm        | 混乱风暴  | 渾沌風暴     | 浑沌风暴     | カオスストーム         |


### Vladimir
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive              | Crimson Pact   | 血色契约  | 血色契約  | 血色契约  | 真紅の盟約 |
| VladimirQ            | Transfusion    | 鲜血转换  | 鮮血轉換  | 鲜血转换  | 吸血    |
| VladimirSanguinePool | Sanguine Pool  | 血红之池  | 血紅之池  | 血红之池  | 紅血の沼  |
| VladimirE            | Tides of Blood | 血之潮汐  | 血之潮汐  | 血之潮汐  | 血液奔流  |
| VladimirHemoplague   | Hemoplague     | 血之瘟疫  | 血之瘟疫  | 血之瘟疫  | 呪血の渦  |


### Volibear
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive   | The Relentless Storm | 狂雷渐起  | 無情風暴  | 无情风暴  | 無慈悲の嵐  |
| VolibearQ | Thundering Smash     | 擂首一击  | 雷霆貫擊  | 雷霆贯击  | 稲妻の猛攻  |
| VolibearW | Frenzied Maul        | 暴怒撕咬  | 狂熊撕咬  | 狂熊撕咬  | 激昂の斬撃  |
| VolibearE | Sky Splitter         | 霹天雳地  | 蒼穹裂隙  | 苍穹裂隙  | 天破の一撃  |
| VolibearR | Stormbringer         | 天声震落  | 風暴使者  | 风暴使者  | 嵐を起こす者 |


### Warwick
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Eternal Hunger    | 血之饥渴  | 永恆飢渴  | 永恒饥渴  | 永遠の渇き |
| WarwickQ | Jaws of the Beast | 野兽之口  | 猛獸狂顎  | 猛兽狂颚  | 野獣の牙  |
| WarwickW | Blood Hunt        | 鲜血追猎  | 血跡獵蹤  | 血迹猎踪  | 血の追跡  |
| WarwickE | Primal Howl       | 远祖嗥叫  | 本能怒嚎  | 本能怒嚎  | 怒りの咆哮 |
| WarwickR | Infinite Duress   | 无尽束缚  | 無盡束縛  | 无尽束缚  | 絶狼牙連撃 |


### Xayah
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Clean Cuts     | 锐切    | 一翦兩斷  | 一翦两断  | クリーンカット   |
| XayahQ  | Double Daggers | 双刃    | 赤落連匕  | 赤落连匕  | ダブルダガー    |
| XayahW  | Deadly Plumage | 致死羽衣  | 奪命疾翼  | 夺命疾翼  | デッドリープルーム |
| XayahE  | Bladecaller    | 倒钩    | 漫天血刃  | 漫天血刃  | ブレードコーラー  |
| XayahR  | Featherstorm   | 暴风羽刃  | 驟羽暴風  | 骤羽暴风  | フェザーストーム  |


### Xerath
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive                   | Mana Surge         | 法力澎湃  | 秘術強襲  | 秘术强袭  | マナサージ      |
| XerathArcanopulseChargeUp | Arcanopulse        | 奥能脉冲  | 秘術脈衝  | 秘术脉冲  | アルカノパルス    |
| XerathArcaneBarrage2      | Eye of Destruction | 毁灭之眼  | 毀滅之眼  | 毁灭之眼  | デストラクションアイ |
| XerathMageSpear           | Shocking Orb       | 冲击法球  | 幻魔打擊  | 幻魔打击  | ショックオーブ    |
| XerathLocusOfPower2       | Rite of the Arcane | 奥术仪式  | 魔導祭典  | 魔导祭典  | アーケーンライト   |


### XinZhao
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive  | Determination          | 果决    | 鬥戰決心  | 斗战决心  | 不退転   |
| XinZhaoQ | Three Talon Strike     | 三重爪击  | 三重爪擊  | 三重爪击  | 三槍撃   |
| XinZhaoW | Wind Becomes Lightning | 风斩电刺  | 風雷迅馳  | 风雷迅驰  | 風成雷鳴  |
| XinZhaoE | Audacious Charge       | 无畏冲锋  | 一騎當先  | 一骑当先  | 兵貴神速  |
| XinZhaoR | Crescent Guard         | 新月护卫  | 新月無雙  | 新月无双  | 三日月槍守 |


### Yasuo
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive        | Way of the Wanderer | 浪客之道  | 浪人之道  | 浪人之道  | 浪人道   |
| YasuoQ1Wrapper | Steel Tempest       | 斩钢闪   | 鋼鐵暴雪  | 钢铁暴雪  | 抜刀    |
| YasuoW         | Wind Wall           | 风之障壁  | 風牆鐵壁  | 风墙铁壁  | 風殺の壁  |
| YasuoE         | Sweeping Blade      | 踏前斩   | 刃敵千軍  | 刃敌千军  | 風薙ぎ   |
| YasuoR         | Last Breath         | 狂风绝息斩 | 奪命氣息  | 夺命气息  | 鬼哭啾々  |


### Yone
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Way of the Hunter | 狩人之道  | 獵人之道          | 猎人之道          | 狩鬼道   |
| YoneQ   | Mortal Steel      | 错玉切   | 鋼鐵凡志          | 钢铁凡志          | 斬命刀   |
| YoneW   | Spirit Cleave     | 凛神斩   | 滅魂斬           | 灭魂斩           | 霊断刀   |
| YoneE   | Soul Unbound      | 破障之锋  | 釋魂之刃          | 释魂之刃          | 縛魂の解放 |
| YoneR   | Fate Sealed       | 封尘绝念斩 | 二刀流奧義 ─ 封‧命‧斬 | 二刀流奥义 ─ 封‧命‧斩 | 冥封一閃  |


### Yorick
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Shepherd of Souls   | 牧魂人   | 亡魂牧人  | 亡魂牧人  | 魂の導き手 |
| YorickQ | Last Rites          | 临终仪式  | 臨終葬儀  | 临终葬仪  | 葬送    |
| YorickW | Dark Procession     | 暗灵缠身  | 黯影屍陣  | 黯影尸阵  | 屍の列   |
| YorickE | Mourning Mist       | 哀伤之雾  | 悲鳴瘴霧  | 悲鸣瘴雾  | 悲嘆の霧  |
| YorickR | Eulogy of the Isles | 海屿悼词  | 荒島輓歌  | 荒岛挽歌  | 嘆きの墓標 |


### Yuumi
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Bop 'n' Block       | 连打带挡  | 境界之護  | 境界之护  | たたいてまもって   |
| YuumiQ  | Prowling Projectile | 摸鱼飞弹  | 奇幻圖騰  | 奇幻图腾  | きまぐれミサイル   |
| YuumiW  | You and Me!         | 悠米出动！ | 飛撲抱抱！ | 飞扑抱抱！ | ユー＆ミー！     |
| YuumiE  | Zoomies             | 旺盛精力  | 蹦蹦衝刺  | 蹦蹦冲刺  | バビューン！     |
| YuumiR  | Final Chapter       | 魔典终章  | 最終篇章  | 最终篇章  | ファイナルチャプター |


### Zac
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Cell Division      | 细胞分裂  | 組織分裂  | 组织分裂  | はぐれスライム   |
| ZacQ    | Stretching Strikes | 延伸打击  | 橡膠飛拳  | 橡胶飞拳  | スライムパンチ   |
| ZacW    | Unstable Matter    | 不稳定物质 | 自體爆破  | 自体爆破  | スライムクラッシュ |
| ZacE    | Elastic Slingshot  | 橡筋弹弓  | 必殺黏星  | 必杀黏星  | ブッ飛びスライム  |
| ZacR    | Let's Bounce!      | 动感弹球  | 活蹦亂跳！ | 活蹦乱跳！ | レッツバウンス！  |


### Zed
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Contempt for the Weak | 影忍法！灭魂劫   | 強者特權  | 强者特权  | 弱者必衰  |
| ZedQ    | Razor Shuriken        | 影奥义！诸刃    | 風魔手裡劍 | 风魔手里剑 | 風魔手裏剣 |
| ZedW    | Living Shadow         | 影奥义！分身    | 疾風殘影  | 疾风残影  | 影分身   |
| ZedE    | Shadow Slash          | 影奥义！鬼斩    | 影斬    | 影斩    | 影薙ぎ   |
| ZedR    | Death Mark            | 禁奥义！瞬狱影杀阵 | 死亡印記  | 死亡印记  | 死の刻印  |


### Ziggs
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Short Fuse           | 一触即发    | 即刻爆發  | 即刻爆发  | ショートヒューズ   |
| ZiggsQ  | Bouncing Bomb        | 弹跳炸弹    | 彈跳炸彈  | 弹跳炸弹  | バウンドボム     |
| ZiggsW  | Satchel Charge       | 定点爆破    | 技術性引爆 | 技术性引爆 | エンジニアボム    |
| ZiggsE  | Hexplosive Minefield | 海克斯爆破雷区 | 海克斯詭雷 | 海克斯诡雷 | ヘクステックマイン  |
| ZiggsR  | Mega Inferno Bomb    | 科学的地狱火炮 | 煉獄炸彈  | 炼狱炸弹  | メガインフェルノボム |


### Zilean
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive     | Time In A Bottle | 瓶中时光  | 時光之瓶  | 时光之瓶  | タイムインボトル |
| ZileanQ     | Time Bomb        | 定时炸弹  | 定時炸彈  | 定时炸弹  | タイムボム    |
| ZileanW     | Rewind           | 穿梭未来  | 時光回溯  | 时光回溯  | リワインド    |
| TimeWarp    | Time Warp        | 时光发条  | 時間扭曲  | 时间扭曲  | タイムワープ   |
| ChronoShift | Chronoshift      | 时光倒流  | 時光倒流  | 时光倒流  | クロノシフト   |


### Zoe
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | More Sparkles!        | 烟火四射！ | 閃耀星火  | 闪耀星火  | スパークル！   |
| ZoeQ    | Paddle Star!          | 飞星乱入！ | 星迴百轉  | 星回百转  | パドルスター   |
| ZoeW    | Spell Thief           | 窃法巧手  | 法術竊盜  | 法术窃盗  | スペルシーフ   |
| ZoeE    | Sleepy Trouble Bubble | 催眠气泡  | 沉睡夢域  | 沉睡梦域  | スリープバブル  |
| ZoeR    | Portal Jump           | 折返跃迁  | 星界躍動  | 星界跃动  | ポータルジャンプ |


### Zyra
  
| id                 | en_US               | zh_CN      | zh_TW      | zh_MY      | ja_JP          |
|:-------------------|:--------------------|:-----------|:-----------|:-----------|:---------------|
| passive | Garden of Thorns | 荆棘花园  | 荊棘花園  | 荆棘女王  | 茨の楽園   |
| ZyraQ   | Deadly Spines    | 致命棘刺  | 致死棘刺  | 致死棘刺  | 死華の棘   |
| ZyraW   | Rampant Growth   | 狂野生长  | 狂暴蔓延  | 狂暴蔓延  | 狂い咲き   |
| ZyraE   | Grasping Roots   | 缠绕之根  | 索命棘蔓  | 索命棘蔓  | 捕縛の根   |
| ZyraR   | Stranglethorns   | 绞杀之藤  | 致命綻放  | 致命绽放  | 茨のゆりかご |

  