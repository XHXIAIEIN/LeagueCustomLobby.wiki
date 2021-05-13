# 读取英雄技能


```python
from urllib import request
import json

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

version = '11.10.1'
languages = ['en_US', 'zh_CN', 'zh_TW', 'ja_JP']

# 获取版本号
# https://ddragon.leagueoflegends.com/api/versions.json
# https://ddragon.leagueoflegends.com/realms/tencent.json

# 所有英雄列表
champion_list = fetch_data(f"http://ddragon.leagueoflegends.com/cdn/{version}/data/en_US/champion.json")

# 5 -> len(champion_list['data'])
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

| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Deathbringer Stance                     | 赐死剑气                | 冥使劍姿                                     | 死兆の構え                                |
| The Darkin Blade                        | 暗裔利刃                | 冥血邪劍                                     | ダーキンブレード                          |
| Infernal Chains                         | 恶火束链                | 冥府血鏈                                     | 炎獄の鎖                                  |
| Umbral Dash                             | 暗影冲决                | 冥影衝鋒                                     | 影進撃                                    |
| World Ender                             | 大灭                    | 劍魔滅世                                     | ワールドエンダー                          |

### Ahri  

| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Essence Theft                           | 摄魂夺魄                | 銷魂                                         | 生気吸引                                  |
| Orb of Deception                        | 欺诈宝珠                | 幻玉                                         | 幻惑のオーブ                              |
| Fox-Fire                                | 妖异狐火                | 魅火                                         | フォックスファイア                        |
| Charm                                   | 魅惑妖术                | 傾城                                         | チャーム                                  |
| Spirit Rush                             | 灵魄突袭                | 飛仙                                         | スピリットラッシュ                        |

### Akali  

| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Assassin's Mark                         | 我流忍法！潜龙印        | 刺客印記                                     | 刺客の刻印                                |
| Five Point Strike                       | 我流奥义！寒影          | 落擲苦無                                     | 五連苦無                                  |
| Twilight Shroud                         | 我流奥义！霞阵          | 暮光朦影                                     | 黄昏の帳                                  |
| Shuriken Flip                           | 我流奥义！隼舞          | 離群手裡劍                                   | 翻身手裏剣                                |
| Perfect Execution                       | 我流秘奥义！表里杀缭乱  | 無瑕追擊                                     | 完遂                                      |

### Alistar

| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Triumphant Roar                         | 凯旋怒吼                | 勝利怒吼                                     | 戦士の咆哮                                |
| Pulverize                               | 大地粉碎                | 大地粉碎                                     | 圧砕                                      |
| Headbutt                                | 野蛮冲撞                | 野蠻衝撞                                     | 頭突き                                    |
| Trample                                 | 践踏                    | 蠻牛之力                                     | 踏破                                      |
| Unbreakable Will                        | 坚定意志                | 堅定意志                                     | 不屈の意志                                |

### Amumu  

| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Cursed Touch                            | 诅咒之触                | 詛咒之觸                                     | 呪いの手                                  |
| Bandage Toss                            | 绷带牵引                | 繃帶牽引                                     | 絡みつく包帯                              |
| Despair                                 | 绝望光环                | 絕望                                         | めそめそ                                  |
| Tantrum                                 | 阿木木的愤怒            | 憤怒                                         | だだっこ                                  |
| Curse of the Sad Mummy                  | 木乃伊之咒              | 木乃伊之咒                                   | めそめそミイラの呪い                      |

### Anivia
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Rebirth                                 | 寒霜涅槃                | 寒霜涅槃                                     | 再誕                                      |
| Flash Frost                             | 寒冰闪耀                | 寒冰閃耀                                     | フラッシュフロスト                        |
| Crystallize                             | 寒冰屏障                | 寒冰屏障                                     | アイスウォール                            |
| Frostbite                               | 霜寒刺骨                | 霜寒刺骨                                     | フロストバイト                            |
| Glacial Storm                           | 冰川风暴                | 冰川風暴                                     | ブリザード                                |


### Annie
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Pyromania                               | 嗜火                    | 嗜火                                         | 火遊びだいすき                            |
| Disintegrate                            | 碎裂之火                | 瓦解怒焰                                     | ファイアボール                            |
| Incinerate                              | 焚烧                    | 烈焰衝擊                                     | バーニングファイア                        |
| Molten Shield                           | 熔岩护盾                | 熔炎護盾                                     | モルテンシールド                          |
| Summon: Tibbers                         | 提伯斯之怒              | 召喚：泰貝爾                                 | やっちゃえ！ティバーズ！                  |


### Aphelios
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| The Hitman and the Seer                 | 传知者与真知者          | 殺手與先知                                   | 殺す者と導く者                            |
| Weapon Abilites                         | 武器技能                | 武器技能                                     | 武器ごとのスキル                          |
| Phase                                   | 月相轮转                | 月相輪轉                                     | フェーズ                                  |
| Weapon Queue System                     | 武器队列系统            | 武器佇列系統                                 | 武器キューシステム                        |
| Moonlight Vigil                         | 清辉夜凝                | 月夜守護                                     | 月光の祈り                                |


### Ashe
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Frost Shot                              | 冰霜射击                | 冰霜射擊                                     | フロストショット                          |
| Ranger's Focus                          | 射手的专注              | 專注射擊                                     | レンジャーフォーカス                      |
| Volley                                  | 万箭齐发                | 萬箭齊發                                     | ボレー                                    |
| Hawkshot                                | 鹰击长空                | 鷹擊長空                                     | スカウトホーク                            |
| Enchanted Crystal Arrow                 | 魔法水晶箭              | 魔法水晶箭                                   | クリスタルアロー                          |


### AurelionSol
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Center of the Universe                  | 星原之准                | 宇宙奇點                                     | 宇宙の中心                                |
| Starsurge                               | 星河急涌                | 星湧                                         | 星の胎動                                  |
| Celestial Expansion                     | 星穹暴涨                | 星體擴張                                     | 星域拡大                                  |
| Comet of Legend                         | 星流横溢                | 掠日彗星                                     | 伝説の彗星                                |
| Voice of Light                          | 星弦高落                | 光音                                         | 星炎の息吹                                |


### Azir
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Shurima's Legacy                        | 恕瑞玛的传承            | 蘇瑞瑪遺跡                                   | シュリーマの遺産                          |
| Conquering Sands                        | 狂沙猛攻                | 砂影霸者                                     | 征服の勅命                                |
| Arise!                                  | 沙兵现身                | 砂漠禁軍                                     | 目覚めよ！                                |
| Shifting Sands                          | 流沙移形                | 護砂瞬身                                     | 流砂の衝撃                                |
| Emperor's Divide                        | 禁军之墙                | 空砂防壁                                     | 皇帝の分砂嶺                              |


### Bard
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Traveler's Call                         | 旅者的召唤              | 旅者引領                                     | 旅人の呼び声                              |
| Cosmic Binding                          | 星界束缚                | 宇宙制約                                     | 宇宙の法則                                |
| Caretaker's Shrine                      | 游神圣坛                | 守望神龕                                     | 回復の遺物                                |
| Magical Journey                         | 神奇旅程                | 奇幻旅程                                     | 精霊の旅路                                |
| Tempered Fate                           | 调和命运                | 凝滯命域                                     | 運命の調律                                |


### Blitzcrank
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mana Barrier                            | 法力屏障                | 法力屏障                                     | マナバリア                                |
| Rocket Grab                             | 机械飞爪                | 火箭抓取                                     | ロケットグラブ                            |
| Overdrive                               | 过载运转                | 過載運轉                                     | オーバードライブ                          |
| Power Fist                              | 能量铁拳                | 充能一擊                                     | パワーフィスト                            |
| Static Field                            | 静电力场                | 靜電力場                                     | イナズマフィールド                        |


### Brand
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Blaze                                   | 炽热之焰                | 烈炎鐵血                                     | 炎上                                      |
| Sear                                    | 火焰烙印                | 火焰烙印                                     | 焦炎                                      |
| Pillar of Flame                         | 烈焰之柱                | 煉獄風暴                                     | 烈火の柱                                  |
| Conflagration                           | 烈火燃烧                | 天火燎原                                     | 焼灼                                      |
| Pyroclasm                               | 烈焰风暴                | 末日熔岩                                     | 業火                                      |


### Braum
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Concussive Blows                        | 震荡猛击                | 震盪冰封                                     | 漢の拳                                    |
| Winter's Bite                           | 寒冬之咬                | 凜冬衝擊                                     | 冬の凍瘡                                  |
| Stand Behind Me                         | 挺身而出                | 壁壘守護                                     | ワシに任せとけ！                          |
| Unbreakable                             | 坚不可摧                | 雄心重盾                                     | 不破の盾                                  |
| Glacial Fissure                         | 冰川裂隙                | 冰河裂隙                                     | 氷河の裂溝                                |


### Caitlyn
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Headshot                                | 爆头                    | 爆頭                                         | ヘッドショット                            |
| Piltover Peacemaker                     | 和平使者                | 鎮暴射擊                                     | ピースメーカー                            |
| Yordle Snap Trap                        | 约德尔诱捕器            | 捕獲陷阱                                     | ヨードルトラップ                          |
| 90 Caliber Net                          | 90口径绳网              | 九零式獵網                                   | L-90 カリバーネット                       |
| Ace in the Hole                         | 让子弹飞                | 王牌射手                                     | ブルズアイ                                |


### Camille
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Adaptive Defenses                       | 适应性防御              | 適性防禦                                     | アダプティブディフェンス                  |
| Precision Protocol                      | 精准礼仪                | 精密解剖                                     | プレシジョンプロトコル                    |
| Tactical Sweep                          | 战术横扫                | 刀光掠影                                     | タクティカルスイープ                      |
| Hookshot                                | 钩索                    | 鋼鐵鉤射                                     | フックショット                            |
| The Hextech Ultimatum                   | 海克斯最后通牒          | 海克斯晶體結界                               | ヘクステック・アルティメイタム            |


### Cassiopeia
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Serpentine Grace                        | 优雅蛇行                | 致命節奏                                     | 妖艶な蛇行                                |
| Noxious Blast                           | 瘟毒爆炸                | 毒霧爆擊                                     | ノクサスブラスト                          |
| Miasma                                  | 剧毒迷雾                | 劇毒瘴氣                                     | ミアズマ                                  |
| Twin Fang                               | 双生毒牙                | 雙生毒牙                                     | ツインファング                            |
| Petrifying Gaze                         | 石化凝视                | 石化凝視                                     | 石化の魔眼                                |


### Chogath
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Carnivore                               | 肉食者                  | 肉食者                                       | 暴食                                      |
| Rupture                                 | 破裂                    | 破裂                                         | ラプチャー                                |
| Feral Scream                            | 野性尖叫                | 野性尖嘯                                     | スクリーム                                |
| Vorpal Spikes                           | 恐惧之刺                | 恐懼尖刺                                     | ヴォーパルスパイク                        |
| Feast                                   | 盛宴                    | 饗宴                                         | 捕食                                      |


### Corki
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Hextech Munitions                       | 海克斯科技军备          | 海克斯軍火                                   | ヘクステック榴散弾                        |
| Phosphorus Bomb                         | 磷光炸弹                | 磷光炸彈                                     | 閃光弾                                    |
| Valkyrie                                | 瓦尔基里俯冲            | 女武神特攻                                   | ワルキューレ機行                          |
| Gatling Gun                             | 格林机枪                | 格林機槍                                     | ガトリングガン                            |
| Missile Barrage                         | 火箭轰击                | 火箭轟擊                                     | 連発ミサイル                              |


### Darius
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Hemorrhage                              | 出血                    | 絞喉                                         | 大出血                                    |
| Decimate                                | 大杀四方                | 毀滅風暴                                     | 皆殺しの斧                                |
| Crippling Strike                        | 致残打击                | 殘廢打擊                                     | 脚削ぎ                                    |
| Apprehend                               | 无情铁手                | 索魂奪命                                     | 捕縛                                      |
| Noxian Guillotine                       | 诺克萨斯断头台          | 諾克薩斯斷頭台                               | ノクサスギロチン                          |


### Diana
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Moonsilver Blade                        | 月银之刃                | 銀月之刃                                     | 繊月の刃                                  |
| Crescent Strike                         | 新月打击                | 月牙衝擊                                     | 月影                                      |
| Pale Cascade                            | 苍白之瀑                | 蒼白月瀑                                     | 朧月の羽衣                                |
| Lunar Rush                              | 月神冲刺                | 朔月幻步                                     | 月下美刃                                  |
| Moonfall                                | 月之降临                | 月隕                                         | 崩月                                      |


### Draven
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| League of Draven                        | 德莱文联盟              | 瑞文聯盟                                     | リーグ・オブ・ドレイヴン                  |
| Spinning Axe                            | 旋转飞斧                | 迴旋飛斧                                     | 回転斬斧                                  |
| Blood Rush                              | 血性冲刺                | 好戲上場                                     | 血の疼き                                  |
| Stand Aside                             | 开道利斧                | 給我閃！                                     | 薙ぎ払い                                  |
| Whirling Death                          | 冷血追命                | 迴轉死神                                     | 死の車輪                                  |


### DrMundo
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Adrenaline Rush                         | 肾上腺激素              | 腎上腺素                                     | アドレナリンラッシュ                      |
| Infected Cleaver                        | 病毒屠刀                | 病毒屠刀                                     | ホウチョウ                                |
| Burning Agony                           | 痛苦燃烧                | 痛苦燃燒                                     | バーニングペイン                          |
| Masochism                               | 潜能激发                | 潛能激發                                     | マゾヒズム                                |
| Sadism                                  | 背水一战                | 背水一戰                                     | サディズム                                |


### Ekko
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Z-Drive Resonance                       | Z型驱动共振             | 共振驅動-Z                                   | ゼロ・ドライブ                            |
| Timewinder                              | 时间卷曲器              | 時光樞紐                                     | タイムワインダー                          |
| Parallel Convergence                    | 时光交错                | 時空攔截                                     | パラレルトラップ                          |
| Phase Dive                              | 相位俯冲                | 相位轉移                                     | フェイズダイブ                            |
| Chronobreak                             | 时空断裂                | 計時開始                                     | クロノブレイク                            |


### Elise
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Spider Queen                            | 蜘蛛女皇                | 蜘蛛女王                                     | 蜘蛛の女帝                                |
| Neurotoxin / Venomous Bite              | 神经毒素 / 剧毒之蜇     | 神經毒素 / 毒咬                              | 神経毒/毒牙                               |
| Volatile Spiderling / Skittering Frenzy | 自爆蜘蛛 / 掠行狂暴     | 爆裂毒蛛 / 掠                                | 子蜘蛛爆弾/猛食                           |
| Cocoon / Rappel                         | 结茧 / 盘丝             | 盤纏蛛絲 / 韌絲飛                            | 繭化/蜘蛛の糸                             |
| Spider Form                             | 蜘蛛形态                | 蜘蛛型態                                     | 蜘蛛形態                                  |


### Evelynn
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Demon Shade                             | 恶魔魅影                | 魔魅之影                                     | 妖魔の影                                  |
| Hate Spike                              | 憎恨之刺                | 憎恨尖刺                                     | ヘイトスパイク                            |
| Allure                                  | 引诱                    | 咒慾迷塵                                     | アリュール                                |
| Whiplash                                | 鞭笞                    | 奪魂鞭索                                     | ウィップラッシュ                          |
| Last Caress                             | 最终抚慰                | 殘戮收割                                     | ラストカレス                              |


### Ezreal
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Rising Spell Force                      | 咒能高涨                | 咒能高漲                                     | ライジングスペルフォース                  |
| Mystic Shot                             | 秘术射击                | 秘術射擊                                     | ミスティックショット                      |
| Essence Flux                            | 精华跃动                | 精華躍動                                     | エッセンスフラックス                      |
| Arcane Shift                            | 奥术跃迁                | 奧術躍遷                                     | アーケインシフト                          |
| Trueshot Barrage                        | 精准弹幕                | 精準彈幕                                     | トゥルーショットバラージ                  |


### Fiddlesticks
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| A Harmless Scarecrow                    | 巫骇草人                | 無害稻草人                                   | 無害なカカシ                              |
| Terrify                                 | 恐惧                    | 恐懼                                         | テラー                                    |
| Bountiful Harvest                       | 五骨丰登                | 豐收之魘                                     | 豊かな収穫                                |
| Reap                                    | 夜割                    | 駭懼收割                                     | 刈り取り                                  |
| Crowstorm                               | 群鸦风暴                | 群鴉風暴                                     | クロウストーム                            |


### Fiora
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Duelist's Dance                         | 决斗之舞                | 不屈鬥魂                                     | デュエリスト・ダンス                      |
| Lunge                                   | 破空斩                  | 移形之體                                     | ファント                                  |
| Riposte                                 | 劳伦特心眼刀            | 斗轉之力                                     | リポスト                                  |
| Bladework                               | 夺命连刺                | 迅雷之技                                     | ブレードワーク                            |
| Grand Challenge                         | 无双挑战                | 頂尖對決                                     | グランドチャレンジ                        |


### Fizz
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Nimble Fighter                          | 伶俐斗士                | 靈巧海族                                     | シーファイター                            |
| Urchin Strike                           | 淘气打击                | 現撈海膽                                     | ウニトゲストライク                        |
| Seastone Trident                        | 海石三叉戟              | 海神三叉戟                                   | シートライデント                          |
| Playful / Trickster                     | 古灵/精怪               | 愛玩小飛 / 調皮小                            | プレイ/トリックスター                     |
| Chum the Waters                         | 巨鲨强袭                | 海之霸主                                     | フィッシング                              |


### Galio
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Colossal Smash                          | 巨像重击                | 護國意志                                     | 巨像の一撃                                |
| Winds of War                            | 战争罡风                | 征戰風暴                                     | 戦の旋風                                  |
| Shield of Durand                        | 杜朗护盾                | 杜蘭德之盾                                   | デュランドの守り                          |
| Justice Punch                           | 正义冲拳                | 光榮制裁                                     | 正義の鉄拳                                |
| Hero's Entrance                         | 英雄登场                | 英靈之門                                     | 英雄降臨                                  |


### Gangplank
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Trial by Fire                           | 烈火审讯                | 烈火審判                                     | 背水の銃剣                                |
| Parrrley                                | 枪火谈判                | 槍火談判                                     | 偽りの発砲                                |
| Remove Scurvy                           | 坏血病疗法              | 壞血症療法                                   | 壊血病治癒                                |
| Powder Keg                              | 火药桶                  | 火藥桶                                       | 火薬樽                                    |
| Cannon Barrage                          | 加农炮幕                | 加農炮幕                                     | 一斉砲撃                                  |


### Garen
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Perseverance                            | 坚韧                    | 堅韌                                         | タフガイ                                  |
| Decisive Strike                         | 致命打击                | 致命打擊                                     | 断固たる一撃                              |
| Courage                                 | 勇气                    | 勇氣                                         | 勇気の護り                                |
| Judgment                                | 审判                    | 審判                                         | ジャッジメント                            |
| Demacian Justice                        | 德玛西亚正义            | 蒂瑪西亞制裁                                 | デマーシアの正義                          |


### Gnar
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Rage Gene                               | 狂怒基因                | 狂怒基因                                     | ぷんすこ                                  |
| Boomerang Throw / Boulder Toss          | 投掷回力标 / 投掷顽石   | 骨頭迴力鏢／巨岩                             | ブーメラン/ぽいっ                         |
| Hyper / Wallop                          | 亢奋 /  痛殴            | 野獸本能／原始衝撞                           | ごきげん/こてんぱん                       |
| Hop / Crunch                            | 轻跳 / 猛踏             | 吶兒跳跳／重磅輾壓                           | ぴょんぴょん/ドーン！                     |
| GNAR!                                   | 呐啊！                  | 狂嘯猛擊！                                   | ナー！                                    |


### Gragas
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Happy Hour                              | 欢乐时光                | 歡樂時光                                     | ハッピーアワー                            |
| Barrel Roll                             | 滚动酒桶                | 滾動酒桶                                     | タル転がし                                |
| Drunken Rage                            | 醉酒狂暴                | 醉酒狂暴                                     | 飲みすぎ注意                              |
| Body Slam                               | 肉弹冲击                | 肉彈衝擊                                     | ボディスラム                              |
| Explosive Cask                          | 爆破酒桶                | 爆破酒桶                                     | ワシの奢りじゃ！                          |


### Graves
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| New Destiny                             | 新命运                  | 命運                                         | ニュー・デスティニー                      |
| End of the Line                         | 穷途末路                | 人在江湖                                     | エンドライン                              |
| Smoke Screen                            | 烟幕弹                  | 隻手遮天                                     | スモークスクリーン                        |
| Quickdraw                               | 快速拔枪                | 猛龍過江                                     | クイックドロー                            |
| Collateral Damage                       | 终极爆弹                | 龍爭虎鬥                                     | コラテラルダメージ                        |


### Gwen
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| A Thousand Cuts                         | 千穿百孔                | 千刀萬剮                                     | 裁断                                      |
| Snip Snip!                              | 快刀剪乱                | 剪剪！                                       | チョキチョキッ！                          |
| Hallowed Mist                           | 丝缕缠流                | 聖霧絲縷                                     | 聖なる霧                                  |
| Skip 'n Slash                           | 断续疾走                | 剪步如飛                                     | スキップスラッシュ                        |
| Needlework                              | 引针簇射                | 飛針走線                                     | 針仕事                                    |


### Hecarim
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Warpath                                 | 征战之路                | 刃馬合一                                     | ウォーパス                                |
| Rampage                                 | 暴走                    | 逸騎刃擊                                     | ランページ                                |
| Spirit of Dread                         | 恐惧之灵                | 靈魂恐懼                                     | ソウルドレイン                            |
| Devastating Charge                      | 毁灭冲锋                | 毀滅衝刺                                     | チャージ                                  |
| Onslaught of Shadows                    | 暗影冲击                | 暗影的逆襲                                   | スペクターズ・オンスロート                |


### Heimerdinger
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Hextech Affinity                        | 海克斯科技亲和          | 海克斯親合性                                 | ヘクステックの親和性                      |
| H-28 G Evolution Turret                 | H-28 G 进化炮台         | H-28 G 進化砲臺                              | H-28G革新砲                               |
| Hextech Micro-Rockets                   | 海克斯科技微型导弹      | 高科技微型火箭                               | ヘクステック小型ロケット                  |
| CH-2 Electron Storm Grenade             | CH-2电子风暴手雷        | CH-2 暴風手雷                                | CH-2超電磁グレネード                      |
| UPGRADE!!!                              | 升级！！！              | 升級！！！                                   | アップグレード！！！                      |


### Illaoi
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Prophet of an Elder God                 | 古神先知                | 遠古預言                                     | 旧神の預言者                              |
| Tentacle Smash                          | 触手猛击                | 鞭笞觸手                                     | 触手の鉄槌                                |
| Harsh Lesson                            | 严酷训诫                | 嚴酷考驗                                     | 過酷なる教訓                              |
| Test of Spirit                          | 灵魂试炼                | 祖靈之試                                     | 魂の試練                                  |
| Leap of Faith                           | 过界信仰                | 虔信一躍                                     | 信仰震                                    |


### Irelia
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Ionian Fervor                           | 艾欧尼亚热诚            | 愛歐尼亞狂熱                                 | アイオニアの熱情                          |
| Bladesurge                              | 利刃冲击                | 利刃衝擊                                     | 瞬刃                                      |
| Defiant Dance                           | 距破之舞                | 不屈秘舞                                     | 不屈の舞                                  |
| Flawless Duet                           | 比翼双刃                | 無瑕重刃                                     | 無欠の連舞                                |
| Vanguard's Edge                         | 先锋之刃                | 護劍化形                                     | 先陣の刃                                  |


### Ivern
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Friend of the Forest                    | 森林之友                | 森林之友                                     | モリノトモダチ                            |
| Rootcaller                              | 根深敌固                | 盤根束縛                                     | ネッコナゲ                                |
| Brushmaker                              | 揠苗助攻                | 茂林春生                                     | シゲミヅクリ                              |
| Triggerseed                             | 种豆得瓜                | 守護種子                                     | タネバクダン                              |
| Daisy!                                  | 小菊！                  | 黛西！                                       | デイジー！                                |


### Janna
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Tailwind                                | 顺风而行                | 順風而行                                     | テイルウィンド                            |
| Howling Gale                            | 飓风呼啸                | 颶風呼嘯                                     | ハウリングゲイル                          |
| Zephyr                                  | 和风守护                | 和風守護                                     | ゼファー                                  |
| Eye Of The Storm                        | 风暴之眼                | 風暴之眼                                     | ストームブレス                            |
| Monsoon                                 | 复苏季风                | 復甦季風                                     | モンスーン                                |


### JarvanIV
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Martial Cadence                         | 战争律动                | 戰爭律動                                     | 武魂の律動                                |
| Dragon Strike                           | 巨龙撞击                | 滅龍一擊                                     | ドラゴンストライク                        |
| Golden Aegis                            | 黄金圣盾                | 光盾庇護                                     | ゴールデンイージス                        |
| Demacian Standard                       | 德邦军旗                | 帝國戰旗                                     | デマーシアの旗印                          |
| Cataclysm                               | 天崩地裂                | 浩劫降臨                                     | 決戦場                                    |


### Jax
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Relentless Assault                      | 无情连打                | 無情突擊                                     | アサルトアタック                          |
| Leap Strike                             | 跳斩                    | 跳斬                                         | リープストライク                          |
| Empower                                 | 蓄力一击                | 蓄力一擊                                     | パワーバッシュ                            |
| Counter Strike                          | 反击风暴                | 反擊風暴                                     | カウンターストライク                      |
| Grandmaster's Might                     | 宗师之威                | 武器專精                                     | グランドマスター                          |


### Jayce
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Hextech Capacitor                       | 海克斯科技电容          | 海克斯電容器                                 | ヘクステック・コンデンサー                |
| To the Skies! / Shock Blast             | 苍穹之跃 / 电能震荡     | 浩瀚無垠／電磁脈衝                           | スカイバスター/ショックブラスト           |
| Lightning Field / Hyper Charge          | 闪电领域 / 超能电荷     | 離子領域／超頻導體                           | ライトニング/ハイパーチャージ             |
| Thundering Blow / Acceleration Gate     | 雷霆一击 / 加速之门     | 風馳電掣／中子                               | サンダーブロー/アクセルゲート             |
| Mercury Cannon / Mercury Hammer         | 墨丘利之炮 / 墨丘利之锤 | 水星加農／水星戰鎚                           | マーキュリーキャノン/マーキュリーハンマー |


### Jhin
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Whisper                                 | 低语                    | 低語                                         | この銃の名は｢囁き｣                      |
| Dancing Grenade                         | 曼舞手雷                | 狂舞手雷                                     | ｢爆ぜ狂う果実｣                          |
| Deadly Flourish                         | 致命华彩                | 致命伏筆                                     | ｢死者への狂奏曲｣                        |
| Captive Audience                        | 万众倾倒                | 魔幻時刻                                     | ｢女神の抱擁｣                            |
| Curtain Call                            | 完美谢幕                | 華麗謝幕                                     | ｢終演 -フィナーレ-｣                     |


### Jinx
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Get Excited!                            | 罪恶快感                | 狂躁！                                       | 超エキサイティン！                        |
| Switcheroo!                             | 枪炮交响曲！            | 鬼靈精怪！                                   | スイッチング！                            |
| Zap!                                    | 震荡电磁波！            | 咻咻！                                       | シビレーザー！                            |
| Flame Chompers!                         | 嚼火者手雷！            | 咬咬手榴彈！                                 | パックンチョッパー！                      |
| Super Mega Death Rocket!                | 超究极死神飞弹！        | 超威能死亡火箭！                             | スーパーメガデスロケット！                |


### Kaisa
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Second Skin                             | 体表活肤                | 二階蟲甲                                     | ヴォイドスキン                            |
| Icathian Rain                           | 艾卡西亚暴雨            | 伊卡西亞魔雨                                 | イカシアの雨                              |
| Void Seeker                             | 虚空索敌                | 虛空探索者                                   | ヴォイドシーカー                          |
| Supercharge                             | 极限超载                | 極速充能                                     | スーパーチャージ                          |
| Killer Instinct                         | 猎手本能                | 殺手本能                                     | キラーヴォイド                            |


### Kalista
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Martial Poise                           | 武术姿态                | 好戰突進                                     | 戦の所作                                  |
| Pierce                                  | 穿刺                    | 赦罪穿刺                                     | 貫魂の一投                                |
| Sentinel                                | 哨兵                    | 憎靈守衛                                     | 執念の霊魂                                |
| Rend                                    | 撕裂                    | 痛苦撕扯                                     | 引き裂く遺恨                              |
| Fate's Call                             | 命运的召唤              | 命運呼喚                                     | 宿命の呼び声                              |


### Karma
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Gathering Fire                          | 聚能之炎                | 炎靈融合                                     | 寄せ火                                    |
| Inner Flame                             | 心灵烈焰                | 輪迴怒火                                     | 心炎                                      |
| Focused Resolve                         | 坚定不移                | 特化鏈結                                     | 魂縛                                      |
| Inspire                                 | 鼓舞                    | 靈能啟示                                     | 激励                                      |
| Mantra                                  | 梵咒                    | 真言符印                                     | マントラ                                  |


### Karthus
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Death Defied                            | 死亡契约                | 無視死亡！                                   | 怨嗟の叫び                                |
| Lay Waste                               | 荒芜                    | 荒蕪                                         | 根絶やし                                  |
| Wall of Pain                            | 痛苦之墙                | 痛苦之牆                                     | 嘆きの壁                                  |
| Defile                                  | 亵渎                    | 汙染                                         | 冒涜                                      |
| Requiem                                 | 安魂曲                  | 安魂曲                                       | 鎮魂歌                                    |


### Kassadin
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Void Stone                              | 虚空之石                | 虛空之石                                     | ヴォイドストーン                          |
| Null Sphere                             | 虚无法球                | 虛無法球                                     | ヴォイドスフィア                          |
| Nether Blade                            | 虚空之刃                | 虛空之刃                                     | ネザーブレード                            |
| Force Pulse                             | 能量脉冲                | 能量脈衝                                     | ヴォイドパルス                            |
| Riftwalk                                | 虚空行走                | 虛空行走                                     | リフトウォーク                            |


### Katarina
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Voracity                                | 贪婪                    | 貪婪                                         | 貪欲なる暗殺者                            |
| Bouncing Blade                          | 弹射之刃                | 彈射利刃                                     | バウンドナイフ                            |
| Preparation                             | 伺机待发                | 備戰                                         | プリペレーション                          |
| Shunpo                                  | 瞬步                    | 瞬步                                         | 瞬歩                                      |
| Death Lotus                             | 死亡莲华                | 死亡蓮花                                     | デスロータス                              |


### Kayle
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Divine Ascent                           | 登神长阶                | 聖域之梯                                     | 聖なる上昇                                |
| Radiant Blast                           | 耀焰冲击                | 聖光衝擊波                                   | 裁きの射光                                |
| Celestial Blessing                      | 星界恩典                | 天賜聖典                                     | 天の祝福                                  |
| Starfire Spellblade                     | 星火符刃                | 星火熾刃                                     | 星炎の刃                                  |
| Divine Judgment                         | 圣裁之刻                | 聖劍審判                                     | 聖なる審判                                |


### Kayn
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| The Darkin Scythe                       | 暗裔魔镰                | 冥血罪鐮                                     | 緋眼の大鎌                                |
| Reaping Slash                           | 巨镰横扫                | 獵魂斬                                       | 飛影斬                                    |
| Blade's Reach                           | 利刃纵贯                | 散華刃                                       | 刃影襲                                    |
| Shadow Step                             | 掠影步                  | 夜叉行                                       | 影抜き                                    |
| Umbral Trespass                         | 裂舍影                  | 伏影滅                                       | 真影侵壊                                  |


### Kennen
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mark of the Storm                       | 【忍法！雷缚印】        | 風暴印記                                     | 嵐の刻印                                  |
| Thundering Shuriken                     | 奥义！千鸟              | 雷電手裡劍                                   | 雷遁手裏剣                                |
| Electrical Surge                        | 奥义！电刃              | 電能釋放                                     | 稲妻の奔流                                |
| Lightning Rush                          | 奥义！雷铠              | 閃電衝擊                                     | 疾風迅雷                                  |
| Slicing Maelstrom                       | 秘奥义！万雷天牢引      | 雷霆風暴                                     | 雷撃の大嵐                                |


### Khazix
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Unseen Threat                           | 无形威胁                | 暗影殺機                                     | 見えざる脅威                              |
| Taste Their Fear                        | 品尝恐惧                | 孤獨的恐懼                                   | 甘美なる恐怖                              |
| Void Spike                              | 虚空突刺                | 虛空尖刺                                     | ヴォイドの刺棘                            |
| Leap                                    | 跃击                    | 掠翅飛躍                                     | リープ                                    |
| Void Assault                            | 虚空来袭                | 虛空突襲                                     | 捕食の本能                                |


### Kindred
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mark of the Kindred                     | 千珏之印                | 鏡爪印記                                     | キンドレッドの刻印                        |
| Dance of Arrows                         | 乱箭之舞                | 舞動箭矢                                     | 矢の輪舞                                  |
| Wolf's Frenzy                           | 狼灵狂热                | 魔狼狂熱                                     | 狼の激昂                                  |
| Mounting Dread                          | 横生惧意                | 恐懼蔓延                                     | 忍び寄る恐怖                              |
| Lamb's Respite                          | 羊灵生息                | 神羊喘息                                     | 羊の執行猶予                              |


### Kled
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Skaarl, the Cowardly Lizard             | 怯战蜥蜴斯嘎尔          | 膽小的小嘎                                   | 弱虫トカゲ「スカール」                    |
| Bear Trap on a Rope                     | 飞索捕熊器              | 飛射夾夾                                     | トラバサミロープ                          |
| Violent Tendencies                      | 暴烈秉性                | 生性暴戾                                     | 狂暴の宴                                  |
| Jousting                                | 比武                    | 比武角逐                                     | ジャウスト                                |
| Chaaaaaaaarge!!!                        | 冲啊——！！              | 衝啊！！！                                   | チャァァァァァァァジ！！！                |


### KogMaw
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Icathian Surprise                       | 来自艾卡西亚的惊喜      | 來自伊卡西亞的驚喜                           | イカシアの自爆                            |
| Caustic Spittle                         | 腐蚀唾液                | 腐蝕唾液                                     | 腐食粘液                                  |
| Bio-Arcane Barrage                      | 生化弹幕                | 生化彈幕                                     | 有機性魔力砲                              |
| Void Ooze                               | 虚空淤泥                | 虛空淤泥                                     | ヴォイド分泌液                            |
| Living Artillery                        | 活体大炮                | 生化巨炮                                     | 生体空撃砲                                |


### Leblanc
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mirror Image                            | 镜花水月                | 鏡像                                         | 鏡像                                      |
| Sigil of Malice                         | 恶意魔印                | 惡意印記                                     | シジルマリス                              |
| Distortion                              | 魔影迷踪                | 移行瞬影                                     | ディストーション                          |
| Ethereal Chains                         | 幻影锁链                | 幻影鎖鍊                                     | エーテルチェイン                          |
| Mimic                                   | 故技重施                | 模仿                                         | 再演                                      |


### LeeSin
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Flurry                                  | 疾风骤雨                | 亂舞                                         | 練気                                      |
| Sonic Wave / Resonating Strike          | 天音波/回音击           | 虎嘯龍吟 ／ 震驚                             | 響掌/共鳴撃                               |
| Safeguard / Iron Will                   | 金钟罩/铁布衫           | 鐵璧金身 ／ 易筋                             | 守りの型/鉄の意志                         |
| Tempest / Cripple                       | 天雷破/摧筋断骨         | 狂風暴雨 ／ 分筋                             | 破風/縛脚                                 |
| Dragon's Rage                           | 猛龙摆尾                | 神龍擺尾                                     | 龍の怒り                                  |


### Leona
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Sunlight                                | 日光                    | 烈陽之力                                     | サンライト                                |
| Shield of Daybreak                      | 破晓之盾                | 拂曉盾擊                                     | シールド・オブ・デイブレイク              |
| Eclipse                                 | 日蚀                    | 日蝕                                         | エクリプス                                |
| Zenith Blade                            | 天顶之刃                | 太陽聖劍                                     | ゼニスブレード                            |
| Solar Flare                             | 日炎耀斑                | 日輪聖芒                                     | ソーラーフレア                            |


### Lillia
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Dream-Laden Bough                       | 梦满枝                  | 夢沉枝枒                                     | 夢を集める大枝                            |
| Blooming Blows                          | 飞花挞                  | 盛綻之舞                                     | 花開く風                                  |
| Watch Out! Eep!                         | 惊惶木                  | 拽柯之擊                                     | ひゃっ、あぶない！                        |
| Swirlseed                               | 流涡种                  | 飛旋種籽                                     | コロコロの種                              |
| Lilting Lullaby                         | 夜阑谣                  | 柔沉夢謠                                     | 夢見の子守唄                              |


### Lissandra
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Iceborn Subjugation                     | 冰脉驱役                | 寒霜霸權                                     | アイスボーンへの服従                      |
| Ice Shard                               | 寒冰碎片                | 幽影碎冰                                     | アイスシャード                            |
| Ring of Frost                           | 冰霜之环                | 暴雪結界                                     | リング・オブ・フロスト                    |
| Glacial Path                            | 冰川之径                | 急速冰刺                                     | グラシアルパス                            |
| Frozen Tomb                             | 冰封陵墓                | 永凍墳地                                     | フローズングレイブ                        |


### Lucian
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Lightslinger                            | 圣光银弹                | 光之獵手                                     | 二挺拳銃                                  |
| Piercing Light                          | 透体圣光                | 鋒芒貫穿                                     | ピアシングライト                          |
| Ardent Blaze                            | 热诚烈弹                | 烈炎鐵血                                     | アーデントブレイズ                        |
| Relentless Pursuit                      | 冷酷追击                | 冷酷進擊                                     | スライド                                  |
| The Culling                             | 圣枪洗礼                | 赤色屠戮                                     | 二挺掃射                                  |


### Lulu
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Pix, Faerie Companion                   | 皮克斯，仙灵伙伴        | 皮克斯, 守護妖精                             | 仲良し妖精ピックス                        |
| Glitterlance                            | 闪耀长枪                | 閃耀雙重奏                                   | ぴかぴかビーム                            |
| Whimsy                                  | 奇思妙想                | 幻想曲                                       | イタズラ                                  |
| Help, Pix!                              | 帮忙，皮克斯！          | 帥啊小皮！                                   | ピックス、おねがい！                      |
| Wild Growth                             | 狂野生长                | 究極鍊化                                     | おおきくなぁれ！                          |


### Lux
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Illumination                            | 光芒四射                | 光芒四射                                     | イルミネーション                          |
| Light Binding                           | 光之束缚                | 光明束縛                                     | ライトバインド                            |
| Prismatic Barrier                       | 曲光屏障                | 稜光障壁                                     | プリズムバリア                            |
| Lucent Singularity                      | 透光奇点                | 光明異點                                     | シンギュラリティ                          |
| Final Spark                             | 终极闪光                | 終極閃光                                     | ファイナルスパーク                        |


### Malphite
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Granite Shield                          | 花岗岩护盾              | 花崗岩護盾                                   | グラナイトシールド                        |
| Seismic Shard                           | 地震碎片                | 地震碎片                                     | サイズミックシャード                      |
| Thunderclap                             | 雷霆拍击                | 震雷之擊                                     | サンダークラップ                          |
| Ground Slam                             | 大地震颤                | 大地震顫                                     | グラウンドスラム                          |
| Unstoppable Force                       | 势不可挡                | 勢不可擋                                     | アンストッパブル・フォース                |


### Malzahar
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Void Shift                              | 虚空穿越                | 虛空象限                                     | ヴォイドシフト                            |
| Call of the Void                        | 虚空召唤                | 虛空召喚                                     | ヴォイドコール                            |
| Void Swarm                              | 虚空虫群                | 召喚虛靈                                     | ヴォイドスワーム                          |
| Malefic Visions                         | 煞星幻象                | 煞星幻象                                     | 虚性侵蝕                                  |
| Nether Grasp                            | 冥府之握                | 冥府之握                                     | ネザーグラスプ                            |


### Maokai
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Sap Magic                               | 吸元秘术                | 魔法樹液                                     | 魔樹液                                    |
| Bramble Smash                           | 荆棘重击                | 荊棘摧殘                                     | 茨打ち                                    |
| Twisted Advance                         | 扭曲突刺                | 飛葉遁影                                     | 樹人の進撃                                |
| Sapling Toss                            | 树苗投掷                | 扭曲樹精                                     | 苗木投げ                                  |
| Nature's Grasp                          | 自然之握                | 詭林之握                                     | 大地の捕縛                                |


### MasterYi
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Double Strike                           | 双重打击                | 雙重打擊                                     | ダブルストライク                          |
| Alpha Strike                            | 阿尔法突袭              | 先聲奪人                                     | アルファストライク                        |
| Meditate                                | 冥想                    | 冥想                                         | 明鏡止水                                  |
| Wuju Style                              | 无极剑道                | 無極劍道                                     | ウージュースタイル                        |
| Highlander                              | 高原血统                | 高原血統                                     | ハイランダー                              |


### MissFortune
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Love Tap                                | 厄运的眷顾              | 愛的拍拍                                     | ラブタップ                                |
| Double Up                               | 一箭双雕                | 彈射                                         | ダブルアップ                              |
| Strut                                   | 大步流星                | 趾高氣揚                                     | ストラット                                |
| Make It Rain                            | 枪林弹雨                | 槍林彈雨                                     | レイニングバレット                        |
| Bullet Time                             | 弹幕时间                | 彈幕                                         | バレットタイム                            |


### MonkeyKing
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Stone Skin                              | 金刚不坏                | 仙山石猴                                     | 岩の皮膚                                  |
| Crushing Blow                           | 粉碎打击                | 定海神兵                                     | 強棒打                                    |
| Warrior Trickster                       | 真假猴王                | 分身術                                       | 戦士の幻惑                                |
| Nimbus Strike                           | 腾云突击                | 筋斗突擊                                     | 乱像猿技                                  |
| Cyclone                                 | 大闹天宫                | 無極風暴                                     | 旋風猿舞                                  |


### Mordekaiser
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Darkness Rise                           | 黑暗起兮                | 暗崛                                         | 無窮の闇                                  |
| Obliterate                              | 破灭之锤                | 泯殺                                         | 滅魂の一撃                                |
| Indestructible                          | 不坏之身                | 不滅之軀                                     | 不滅の鎧                                  |
| Death's Grasp                           | 断魂一扼                | 死之爪                                       | 死の呪縛                                  |
| Realm of Death                          | 轮回绝境                | 死亡領域                                     | 死の国                                    |

  
### Morgana
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Soul Siphon                             | 灵魂吸取                | 靈魂虹吸                                     | ソウルサイフォン                          |
| Dark Binding                            | 暗之禁锢                | 暗影禁錮                                     | ダークバインド                            |
| Tormented Shadow                        | 折磨之影                | 痛苦腐蝕                                     | 苦悶の影                                  |
| Black Shield                            | 黑暗之盾                | 黑暗之盾                                     | ブラックシールド                          |
| Soul Shackles                           | 灵魂镣铐                | 靈魂枷鎖                                     | 魂の足枷                                  |

  
### Nami
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Surging Tides                           | 踏浪之行                | 疾速波濤                                     | さざなみの後押し                          |
| Aqua Prison                             | 碧波之牢                | 禁錮水牢                                     | 水の牢獄                                  |
| Ebb and Flow                            | 冲击之潮                | 跳躍水柱                                     | 潮の流れ                                  |
| Tidecaller's Blessing                   | 唤潮之佑                | 深海恩賜                                     | 潮使いの祝福                              |
| Tidal Wave                              | 怒涛之啸                | 驚滔駭浪                                     | 海神の舞                                  |


### Nasus
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Soul Eater                              | 吞噬灵魂                | 食魂者                                       | ソウルイーター                            |
| Siphoning Strike                        | 汲魂痛击                | 虹吸打擊                                     | サイフォンストライク                      |
| Wither                                  | 枯萎                    | 枯萎                                         | ウィザー                                  |
| Spirit Fire                             | 灵魂烈焰                | 靈魂烈焰                                     | スピリットファイア                        |
| Fury of the Sands                       | 死神降临                | 死神降臨                                     | アヌビスの怒り                            |


### Nautilus
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Staggering Blow                         | 排山倒海                | 沉重打擊                                     | 鉄の錨                                    |
| Dredge Line                             | 疏通航道                | 深淵鐵錨                                     | 錨投げ                                    |
| Titan's Wrath                           | 泰坦之怒                | 巨人之怒                                     | 大海の激憤                                |
| Riptide                                 | 暗流涌动                | 鋼鐵怒濤                                     | 粉砕水                                    |
| Depth Charge                            | 深海冲击                | 潛航衝擊                                     | 爆雷発射                                  |


### Neeko
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Inherent Glamour                        | 天生幻魅                | 原生模影                                     | 駆け巡る色彩                              |
| Blooming Burst                          | 盛开花种                | 爆裂艷花                                     | 弾ける花弁                                |
| Shapesplitter                           | 两生花影                | 擬態分裂                                     | シェイプスプリッター                      |
| Tangle-Barbs                            | 缠结倒刺                | 螺旋刺花                                     | からまれ！                                |
| Pop Blossom                             | 怒放                    | 萬紫千紅                                     | ポップブロッサム                          |


### Nidalee
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Prowl                                   | 寻觅                    | 穿梭                                         | 品定め                                    |
| Javelin Toss / Takedown                 | 标枪投掷 / 推倒         | 標槍投擲 ／ 擊倒                             | 槍投げ/テイクダウン                       |
| Bushwhack / Pounce                      | 丛林伏击 / 猛扑         | 叢林伏擊 ／ 猛撲                             | 虎挟み/ジャンプ                           |
| Primal Surge / Swipe                    | 野性奔腾 / 挥击         | 野性奔騰 ／ 揮擊                             | 高揚/クロウ                               |
| Aspect Of The Cougar                    | 美洲狮形态              | 美洲獅                                       | クーガーの心                              |


### Nocturne
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Umbra Blades                            | 暗影之刃                | 闇影幽刃                                     | 夢幻斬                                    |
| Duskbringer                             | 梦魇之径                | 黃昏渠道                                     | 闇の手                                    |
| Shroud of Darkness                      | 黑暗庇护                | 夜幕庇護                                     | 漆黒の帳                                  |
| Unspeakable Horror                      | 无言恐惧                | 深宵斷魂                                     | 底知れぬ恐怖                              |
| Paranoia                                | 鬼影重重                | 無盡夢魘                                     | パラノイア                                |


### Nunu
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Call of the Freljord                    | 弗雷尔卓德的召唤        | 弗雷爾卓德之喚                               | フレヨルドの呼び声                        |
| Consume                                 | 吞噬                    | 吞噬                                         | 丸かじり                                  |
| Biggest Snowball Ever!                  | 史上最大雪球！          | 巨無霸雪球！                                 | 超特大の雪玉！                            |
| Snowball Barrage                        | 雪球飞射                | 雪球連擊                                     | 雪玉連射                                  |
| Absolute Zero                           | 绝对零度                | 絕對零度                                     | アブソリュート・ゼロ                      |



### Olaf
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Berserker Rage                          | 狂战之怒                | 狂戰之怒                                     | 狂戦士の怒り                              |
| Undertow                                | 逆流投掷                | 逆流投擲                                     | 斧投げ                                    |
| Vicious Strikes                         | 残暴打击                | 殘暴打擊                                     | 残忍な斧                                  |
| Reckless Swing                          | 鲁莽挥击                | 魯莽揮擊                                     | 捨て身切り                                |
| Ragnarok                                | 诸神黄昏                | 諸神黃昏                                     | ラグナロク                                |


### Orianna
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Clockwork Windup                        | 发条协奏                | 魔法發條                                     | ぜんまい仕掛け                            |
| Command: Attack                         | 指令：攻击              | 指令：貫穿                                   | オーダー: 攻撃                            |
| Command: Dissonance                     | 指令：杂音              | 指令：失衡                                   | オーダー: 乱磁場                          |
| Command: Protect                        | 指令：防卫              | 指令：守護                                   | オーダー: 防御                            |
| Command: Shockwave                      | 指令：冲击波            | 終極指令：脈衝                               | オーダー: ショックウェーブ                |


### Ornn
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Living Forge                            | 活体锻炉                | 活火爐                                       | 歩く鍛冶場                                |
| Volcanic Rupture                        | 火山突堑                | 火山脈動                                     | 溶岩隆起                                  |
| Bellows Breath                          | 风箱炎息                | 熾焰吹息                                     | ふいごの息                                |
| Searing Charge                          | 炽烈冲锋                | 熔岩俯衝                                     | 灼熱の突撃                                |
| Call of the Forge God                   | 熔铸之神的召唤          | 鑄火者的呼喚                                 | 鍛冶神の呼び声                            |

  
### Pantheon
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mortal Will                             | 矢志不退                | 凡人堅志                                     | 定命の意志                                |
| Comet Spear                             | 贯星长枪                | 彗星戰矛                                     | 彗星の槍                                  |
| Shield Vault                            | 斗盾跃击                | 盾之躍擊                                     | 跳撃の盾                                  |
| Aegis Assault                           | 神佑枪阵                | 聖盾猛襲                                     | イージスの猛攻                            |
| Grand Starfall                          | 大荒星陨                | 星殞衝擊                                     | 偉大なる星路                              |


### Poppy
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Iron Ambassador                         | 钢铁大使                | 鋼鐵使者                                     | 鋼鉄の大使                                |
| Hammer Shock                            | 圣锤猛击                | 戰槌衝擊                                     | ハンマーショック                          |
| Steadfast Presence                      | 坚定风采                | 堅定不移                                     | ステッドファスト                          |
| Heroic Charge                           | 英勇冲锋                | 英勇衝鋒                                     | ヒロイックチャージ                        |
| Keeper's Verdict                        | 持卫的裁决              | 守護者裁決                                   | 守護者の鉄鎚


### Pyke
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Gift of the Drowned Ones                | 溺水之幸                | 血港淹禮                                     | 沈みし者の力                              |
| Bone Skewer                             | 透骨尖钉                | 刺骨串叉                                     | ボーンスキューア                          |
| Ghostwater Dive                         | 幽潭潜行                | 幽海深潛                                     | ゴーストウォーター                        |
| Phantom Undertow                        | 魅影浪洄                | 溺流鬼影                                     | 亡者の引き波                              |
| Death From Below                        | 涌泉之恨                | 汪洋死域                                     | 水底の急襲                                |


### Qiyana
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Royal Privilege                         | 凌人贵气                | 皇家特權                                     | 女帝の威風                                |
| Elemental Wrath / Edge of Ixtal         | 元素之怒 / 以绪塔尔之锋 | 元素之怒 / エレメントの怒り/イシュタルの切先 |
| Terrashape                              | 方圆塑令                | 元素之形                                     | 大地の力                                  |
| Audacity                                | 天纵之勇                | 勇往直前                                     | 俊烈                                      |
| Supreme Display of Talent               | 惊才绝景                | 大顯身手                                     | 天賦絢爛                                  |


### Quinn
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Harrier                                 | 侵扰                    | 追獵印記                                     | 鷲匠                                      |
| Blinding Assault                        | 炫目攻势                | 飛鷹突擊                                     | 暗闇の強襲                                |
| Heightened Senses                       | 敏锐感知                | 強化感知                                     | 鷲の眼                                    |
| Vault                                   | 旋翔掠杀                | 完美奇襲                                     | 飛翔撃                                    |
| Behind Enemy Lines                      | 深入敌后                | 絕命殺戮                                     | 相棒                                      |


### Rakan
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Fey Feathers                            | 异色羽裳                | 奇異羽篷                                     | 神秘の翼                                  |
| Gleaming Quill                          | 微光飞翎                | 癒光飛翎                                     | キラリ羽根                                |
| Grand Entrance                          | 盛大登场                | 盛大登場                                     | 華麗なる登場                              |
| Battle Dance                            | 轻舞成双                | 戰鬥舞踊                                     | バトルダンス                              |
| The Quickness                           | 惊鸿过隙                | 迷心迅步                                     | みんなオレに夢中                          |


### Rammus
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Spiked Shell                            | 锥刺甲壳                | 錐刺甲殼                                     | トゲトゲ                                  |
| Powerball                               | 动力冲刺                | 動力衝刺                                     | ころころ                                  |
| Defensive Ball Curl                     | 尖刺防御                | 尖刺防禦                                     | かたくなる                                |
| Frenzying Taunt                         | 狂乱嘲讽                | 披甲怒嘲                                     | ぴりぴり                                  |
| Soaring Slam                            | 冲天猛撞                | 飛天動地                                     | どーんどーん                              |


### RekSai
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Fury of the Xer'Sai                     | 艾克塞之怒              | 憤怒沙蟲                                     | ゼル＝サイの怒り                          |
| Queen's Wrath / Prey Seeker             | 女王之怒 / 猎物搜寻     | 女王之怒/尋找獵物                            | 女王の怒り/獲物定め                       |
| Burrow / Un-burrow                      | 遁地 / 破土而出         | 深掘/猛襲                                    | 潜伏/襲撃                                 |
| Furious Bite / Tunnel                   | 狂野之噬 / 挖掘隧道     | 狂食/翻山                                    | 激情の牙/掘削                             |
| Void Rush                               | 虚空猛冲                | 虛空疾行                                     | ヴォイドラッシュ                          |


### Rell
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Break the Mold                          | 溃敌沉力                | 破鑄者                                       | 革新の鬨                                  |
| Shattering Strike                       | 裂阵                    | 鐵碎之擊                                     | 破鋼撃                                    |
| Ferromancy: Crash Down                  | 驭铁术：轰落            | 馭鐵之術：解構                               | フェロマンシー: 装着                      |
| Attract and Repel                       | 挥斥                    | 相吸相斥                                     | 鋼の絆/排撃                               |
| Magnet Storm                            | 极涌                    | 磁能風暴                                     | 磁気嵐流                                  |


### Renekton
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Reign of Anger                          | 怒之领域                | 怒不可遏                                     | 激情の支配                                |
| Cull the Meek                           | 暴君狂击                | 弱肉強食                                     | ミートカット                              |
| Ruthless Predator                       | 冷酷捕猎                | 庖丁解牛                                     | メッタ斬り                                |
| Slice and Dice                          | 横冲直撞                | 大切八塊                                     | スライス・アンド・ダイス                  |
| Dominus                                 | 终极统治                | 君臨天下                                     | セベクの怒り                              |


### Rengar
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Unseen Predator                         | 无形掠食者              | 潛行怒獅                                     | 見えざる襲撃者                            |
| Savagery                                | 残忍无情                | 兇殘打擊                                     | 逆上                                      |
| Battle Roar                             | 战争咆哮                | 怒獅戰吼                                     | 狩りの雄叫び                              |
| Bola Strike                             | 套索打击                | 狩獵拋繩                                     | 鉄球の投げ縄                              |
| Thrill of the Hunt                      | 狩猎律动                | 血性獵殺                                     | 狩猟本能                                  |


### Riven
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Runic Blade                             | 符文之刃                | 符文破刃                                     | ルーンブレード                            |
| Broken Wings                            | 折翼之舞                | 斷罪之翼                                     | 折れた翼                                  |
| Ki Burst                                | 震魂怒吼                | 符文衝擊                                     | 気功破                                    |
| Valor                                   | 勇往直前                | 勇者無敵                                     | 勇躍                                      |
| Blade of the Exile                      | 放逐之锋                | 放逐之刃                                     | 追放者の剣                                |


### Rumble
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Junkyard Titan                          | 机械重组                | 泰坦熱能                                     | ポンコツタイタン                          |
| Flamespitter                            | 纵火盛宴                | 火焰噴射器                                   | スピットファイア                          |
| Scrap Shield                            | 破碎护盾                | 鐵屑電磁盾                                   | ジャンクシールド                          |
| Electro Harpoon                         | 电子鱼叉                | 高壓電魚叉                                   | エレクトロハープーン                      |
| The Equalizer                           | 恒温灼烧                | 等離子飛彈                                   | イコライザー                              |


### Ryze
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Arcane Mastery                          | 奥术专精                | 奧術專精                                     | 古代の呪術                                |
| Overload                                | 超负荷                  | 超負荷                                       | オーバーロード                            |
| Rune Prison                             | 符文禁锢                | 符文禁錮                                     | ルーンプリズン                            |
| Spell Flux                              | 法术涌动                | 法術湧動                                     | スペルフラックス                          |
| Realm Warp                              | 曲境折跃                | 扭轉之境                                     | ポータルワープ                            |


### Samira
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Daredevil Impulse                       | 悍勇本色                | 敢死風采                                     | デアデビルインパルス                      |
| Flair                                   | 交火                    | 狂戰本能                                     | フレア                                    |
| Blade Whirl                             | 锋旋                    | 劍刃風暴                                     | ブレードワール                            |
| Wild Rush                               | 狂飙                    | 狂野突進                                     | ワイルドラッシュ                          |
| Inferno Trigger                         | 炼狱扳机                | 地獄火狂襲                                   | インフェルノトリガー                      |


### Sejuani
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Fury of the North                       | 北地之怒                | 北境之怒                                     | 極北の激憤                                |
| Arctic Assault                          | 极寒突袭                | 極地衝刺                                     | 猪突凍進                                  |
| Winter's Wrath                          | 凛冬之怒                | 凜冬狂怒                                     | 氷河の怒り                                |
| Permafrost                              | 永冻领域                | 永恆凍土                                     | 永久凍土                                  |
| Glacial Prison                          | 极冰寒狱                | 冰河籠牢                                     | グレイシャルプリズン                      |


### Senna
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Absolution                              | 赦除                    | 赦罪                                         | 魂の赦し                                  |
| Piercing Darkness                       | 黑暗洞灭                | 刺骨幽闇                                     | ピアシングダークネス                      |
| Last Embrace                            | 无尽厮守                | 終末之擁                                     | 最期の抱擁                                |
| Curse of the Black Mist                 | 黑雾咒附                | 黯霧詛咒                                     | 黒き霧の呪い                              |
| Dawning Shadow                          | 暗影燎原                | 黎明之影                                     | ドーニングシャドウ                        |


### Seraphine
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Stage Presence                          | 星光漫射                | 耀眼星光                                     | ステージプレゼンス                        |
| High Note                               | 清籁穿云                | 樂音高亢                                     | ハイノート                                |
| Surround Sound                          | 聚和心声                | 繞樑歌聲                                     | サラウンドサウンド                        |
| Beat Drop                               | 增幅节拍                | 迷人節奏                                     | ビートドロップ                            |
| Encore                                  | 炫音返场                | 要不要來首安可曲                             | アンコール                                |


### Sett
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Pit Grit                                | 沙场豪情                | 恆毅之泉                                     | ファイティングスピリット                  |
| Knuckle Down                            | 屈人之威                | 懾人猛拳                                     | ナックルダウン                            |
| Haymaker                                | 蓄意轰拳                | 獸魂轟拳                                     | ヘイメイカー                              |
| Facebreaker                             | 强手裂颅                | 碎顱猛擊                                     | フェイスブレイカー                        |
| The Show Stopper                        | 叹为观止                | 嘆為觀止                                     | ショーストッパー                          |


### Shaco
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Backstab                                | 背刺                    | 背刺                                         | バックスタブ                              |
| Deceive                                 | 欺诈魔术                | 欺詐魔術                                     | 幻惑                                      |
| Jack In The Box                         | 惊吓魔盒                | 驚嚇魔盒                                     | びっくり箱                                |
| Two-Shiv Poison                         | 双面毒刃                | 雙面毒刃                                     | ポイズンダガー                            |
| Hallucinate                             | 幻像                    | 幻象                                         | ハルシネイト                              |


### Shen
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Ki Barrier                              | 忍法！气合盾            | 凝氣盾                                       | 内気功                                    |
| Twilight Assault                        | 奥义！暮临              | 暮光強襲                                     | 護刃招来                                  |
| Spirit's Refuge                         | 奥义！魂佑              | 靈氣庇護                                     | 防人の帳                                  |
| Shadow Dash                             | 奥义！影缚              | 影襲                                         | 殺気駆け                                  |
| Stand United                            | 秘奥义！慈悲度魂落      | 並肩作戰                                     | 瞬身護法                                  |


### Shyvana
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Fury of the Dragonborn                  | 龙族之怒                | 龍裔之怒                                     | 龍血の憤怒                                |
| Twin Bite                               | 龙牙突刺                | 雙龍聚首                                     | ツインバイト                              |
| Burnout                                 | 烈火燎原                | 聖龍怒火                                     | バーンアウト                              |
| Flame Breath                            | 烈焰吐息                | 龍之吐息                                     | フレイムブレス                            |
| Dragon's Descent                        | 魔龙降世                | 真龍轉生                                     | 龍族の血統                                |


### Singed
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Noxious Slipstream                      | 剧毒冲流                | 毒氣推進                                     | スリップストリーム                        |
| Poison Trail                            | 剧毒踪迹                | 劇毒蹤跡                                     | 毒の軌跡                                  |
| Mega Adhesive                           | 强力粘胶                | 強力粘膠                                     | 強力粘着剤                                |
| Fling                                   | 过肩摔                  | 過肩摔                                       | すくい投げ                                |
| Insanity Potion                         | 疯狂药剂                | 瘋狂藥劑                                     | 狂人のポーション                          |


### Sion
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Glory in Death                          | 死亡荣耀                | 光榮戰死                                     | 名誉ある死                                |
| Decimating Smash                        | 残虐猛击                | 巨幅毀滅                                     | 破滅の斧                                  |
| Soul Furnace                            | 灵魂熔炉                | 魂魄熔爐                                     | 魂の炉心                                  |
| Roar of the Slayer                      | 杀手怒吼                | 殺戮怒吼                                     | 殺意の雄叫び                              |
| Unstoppable Onslaught                   | 蛮横冲撞                | 猛烈狂擊                                     | 猪突猛進                                  |


### Sivir
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Fleet of Foot                           | 敏锐疾行                | 戰鬥動能                                     | 戦駆け                                    |
| Boomerang Blade                         | 回旋之刃                | 迴旋之刃                                     | ブーメランブレード                        |
| Ricochet                                | 弹射                    | 十字彈射                                     | 跳刃                                      |
| Spell Shield                            | 法术护盾                | 法術護盾                                     | スペルシールド                            |
| On The Hunt                             | 狩猎                    | 狩獵                                         | 戦姫の号令                                |


### Skarner
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Crystal Spires                          | 水晶尖塔                | 水晶尖塔                                     | クリスタルスピア                          |
| Crystal Slash                           | 水晶横扫                | 水晶斬擊                                     | クリスタルスラッシュ                      |
| Crystalline Exoskeleton                 | 水晶蝎甲                | 結晶骨骼                                     | クリスタリング                            |
| Fracture                                | 晶体破碎                | 水晶塵爆                                     | フラクチャー                              |
| Impale                                  | 晶状毒刺                | 蠍尾穿刺                                     | インペイル                                |


### Sona
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Power Chord                             | 能量和弦                | 力量和絃                                     | パワーコード                              |
| Hymn of Valor                           | 英勇赞美诗              | 英勇讚美詩                                   | ヒム・オブ・ヴァロー                      |
| Aria of Perseverance                    | 坚毅咏叹调              | 堅毅詠嘆調                                   | パーセヴァランス                          |
| Song of Celerity                        | 迅捷奏鸣曲              | 迅捷奏鳴曲                                   | セレリティ                                |
| Crescendo                               | 狂舞终乐章              | 狂舞終樂章                                   | クレッシェンド                            |


### Soraka
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Salvation                               | 拯救                    | 群星指路                                     | 救済の足音                                |
| Starcall                                | 流星坠落                | 殞星召喚                                     | 星のささやき                              |
| Astral Infusion                         | 星之灌注                | 星之祝福                                     | 星霊の癒し                                |
| Equinox                                 | 星体结界                | 寂靜星河                                     | 星の静寂                                  |
| Wish                                    | 祈愿                    | 祈願                                         | 星に願いを                                |


### Swain
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Ravenous Flock                          | 狂食鸦群                | 群鴉盛宴                                     | 恐襲の魔鴉                                |
| Death's Hand                            | 解脱之触                | 靈魂拷問                                     | 死の手                                    |
| Vision of Empire                        | 帝国视界                | 真知魔眼                                     | 帝国の眼                                  |
| Nevermove                               | 永不复行                | 影之爪                                       | 束縛の爪                                  |
| Demonic Ascension                       | 恶魔升华                | 魔君降生                                     | 魔帝戴冠                                  |


### Sylas
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Petricite Burst                         | 破敌禁法                | 反魔法英石衝擊                               | ペトリサイトバースト                      |
| Chain Lash                              | 锁链鞭击                | 鍊斬                                         | 鎖の鞭                                    |
| Kingslayer                              | 弑君突刺                | 弒君之道                                     | 王殺し                                    |
| Abscond / Abduct                        | 潜掠/强掳               | 逆罪突進 / 罪獄鍊                            | 逃亡/拉致                                 |
| Hijack                                  | 其人之道                | 盜技禁鍊                                     | 乗っ取り                                  |


### Syndra
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Transcendent                            | 卓尔不凡                | 卓越                                         | 絶大なる魔力                              |
| Dark Sphere                             | 暗黑法球                | 黑暗星體                                     | ダークスフィア                            |
| Force of Will                           | 驱使念力                | 意志之力                                     | ダークフォース                            |
| Scatter the Weak                        | 弱者退散                | 虛弱潰散                                     | 闇の波導                                  |
| Unleashed Power                         | 能量倾泻                | 超能解放                                     | 魔力の奔流                                |

### TahmKench
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| An Acquired Taste                       | 培养品味                | 品味獨到                                     | 舌慣らし                                  |
| Tongue Lash                             | 巨舌鞭笞                | 毒舌                                         | 味見                                      |
| Devour                                  | 大快朵颐                | 大快朵頤                                     | 丸呑み                                    |
| Thick Skin                              | 厚实表皮                | 血多皮厚                                     | ゆるゆる皮膜                              |
| Abyssal Voyage                          | 深渊潜航                | 遨遊深淵                                     | 船旅                                      |


### Taliyah
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Rock Surfing                            | 浮石冲                  | 馭石之術                                     | ロックサーフィン                          |
| Threaded Volley                         | 石穿                    | 旋舞飛岩                                     | スレッドボレー                            |
| Seismic Shove                           | 岩突                    | 震地之擊                                     | サイズミックシャーブ                      |
| Unraveled Earth                         | 撒石阵                  | 碎裂地表                                     | アンレイベルアース                        |
| Weaver's Wall                           | 墙幔                    | 編織者之牆                                   | ウィーバーウォール                        |


### Talon
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Blade's End                             | 刀锋之末                | 終焉殘刃                                     | 血塗られし慈悲                            |
| Noxian Diplomacy                        | 诺克萨斯式外交          | 諾城王道                                     | ノクサスの刃                              |
| Rake                                    | 斩草除根                | 迴力匕首                                     | 飛燕手裏剣                                |
| Assassin's Path                         | 刺客之道                | 刺客身法                                     | 暗殺者の跳躍                              |
| Shadow Assault                          | 暗影突袭                | 暗影突襲                                     | シャドウアサルト                          |

  
### Taric
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Bravado                                 | 正气凌人                | 智勇雙全                                     | ブラバド                                  |
| Starlight's Touch                       | 星光之触                | 星光之觸                                     | スターライトタッチ                        |
| Bastion                                 | 坚毅壁垒                | 雙星壁壘                                     | バスティオン                              |
| Dazzle                                  | 炫光                    | 失能眩光                                     | ダズル                                    |
| Cosmic Radiance                         | 宇宙之辉                | 宇宙光彩                                     | コズミックレディアンス                    |


### Teemo
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Guerrilla Warfare                       | 游击队军备              | 約德爾游擊隊                                 | やぶからヨードル                          |
| Blinding Dart                           | 致盲吹箭                | 致盲吹箭                                     | 目つぶしダーツ                            |
| Move Quick                              | 小莫快跑                | 衝刺                                         | 駆け足！                                  |
| Toxic Shot                              | 毒性射击                | 劇毒射擊                                     | 毒たっぷり吹き矢                          |
| Noxious Trap                            | 种蘑菇                  | 毒性陷阱                                     | 毒キノコ                                  |


### Thresh
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Damnation                               | 地狱诅咒                | 靈魂饗宴                                     | 魂の束縛                                  |
| Death Sentence                          | 死亡判决                | 死亡宣告                                     | 死の宣告                                  |
| Dark Passage                            | 魂引之灯                | 鬼影燈籠                                     | 嘆きの魂灯                                |
| Flay                                    | 厄运钟摆                | 懾魂掃蕩                                     | 絶望の鎖                                  |
| The Box                                 | 幽冥监牢                | 惡靈領域                                     | 魂の牢獄                                  |


### Tristana
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Draw a Bead                             | 瞄准                    | 校準射擊                                     | ドロー＆グロー                            |
| Rapid Fire                              | 急速射击                | 急速射擊                                     | ラピッドファイア                          |
| Rocket Jump                             | 火箭跳跃                | 火箭跳躍                                     | ロケットジャンプ                          |
| Explosive Charge                        | 爆炸火花                | 爆炸射擊                                     | ヨードルグレネード                        |
| Buster Shot                             | 毁灭射击                | 毀滅射擊                                     | バスターショット                          |


### Trundle
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| King's Tribute                          | 国王的贡品              | 帝王獻祭                                     | 王への貢物                                |
| Chomp                                   | 利齿撕咬                | 狂野撕咬                                     | 咬み付き                                  |
| Frozen Domain                           | 冰封领域                | 極凍領地                                     | 凍てつく大地                              |
| Pillar of Ice                           | 寒冰之柱                | 狡詰冰柱                                     | 氷冷の柱                                  |
| Subjugate                               | 强权至上                | 盛怒霸體                                     | 暴虐なる搾取                              |


### Tryndamere
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Battle Fury                             | 战斗狂怒                | 戰鬥狂怒                                     | 戦場の咆哮                                |
| Bloodlust                               | 嗜血杀戮                | 嗜血殺戮                                     | 血の欲望                                  |
| Mocking Shout                           | 蔑视                    | 嘲諷                                         | 嘲りの叫び                                |
| Spinning Slash                          | 旋风斩                  | 旋風斬                                       | スピンスラッシュ                          |
| Undying Rage                            | 无尽怒火                | 無盡怒火                                     | 不死の憤激                                |


### TwistedFate
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Loaded Dice                             | 灌铅骰子                | 灌鉛骰子                                     | イカサマダイス                            |
| Wild Cards                              | 万能牌                  | 萬能牌                                       | ワイルドカード                            |
| Pick a Card                             | 选牌                    | 選牌                                         | ドロー                                    |
| Stacked Deck                            | 卡牌骗术                | 卡牌騙術                                     | スタックデッキ                            |
| Destiny                                 | 命运                    | 命運                                         | デスティニー                              |


### Twitch
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Deadly Venom                            | 死亡毒液                | 毒性爆發                                     | スゴイ毒ダ！                              |
| Ambush                                  | 埋伏                    | 潛伏                                         | オイラだヨ！                              |
| Venom Cask                              | 剧毒之桶                | 虛弱之毒                                     | コイツを食らエ！                          |
| Contaminate                             | 毒性爆发                | 毒性爆發                                     | ボーン！                                  |
| Spray and Pray                          | 火力全开                | 噴射，然後祈禱吧！                           | ヒャッハー！                              |


### Udyr
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Monkey's Agility                        | 灵猴敏捷                | 靈猴敏捷                                     | 猩々の型                                  |
| Tiger Stance                            | 猛虎姿态                | 猛虎姿態                                     | 猛虎の型                                  |
| Turtle Stance                           | 灵龟姿态                | 靈龜姿態                                     | 亀の型                                    |
| Bear Stance                             | 巨熊姿态                | 巨熊姿態                                     | 熊の型                                    |
| Phoenix Stance                          | 火凤姿态                | 火鳳姿態                                     | 不死鳥の型                                |


### Urgot
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Echoing Flames                          | 回响烈焰                | 振盪火砲                                     | エコーフレイム                            |
| Corrosive Charge                        | 腐蚀电荷                | 酸性榴彈                                     | コラプトシェル                            |
| Purge                                   | 净除                    | 殺戮射擊                                     | パージ                                    |
| Disdain                                 | 鄙弃                    | 恐怖襲擊                                     | ディスデイン                              |
| Fear Beyond Death                       | 超越死亡的恐惧          | 索命虐殺                                     | デスグラインダー                          |


### Varus
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Living Vengeance                        | 复仇之欲                | 復仇怒火                                     | 復讐の化身                                |
| Piercing Arrow                          | 穿刺之箭                | 破甲箭                                       | 乾坤一擲                                  |
| Blighted Quiver                         | 枯萎箭袋                | 荒蕪箭袋                                     | 枯死の矢筒                                |
| Hail of Arrows                          | 恶灵箭雨                | 腐敗箭雨                                     | 滅びの矢雨                                |
| Chain of Corruption                     | 腐败锁链                | 墮落連鎖                                     | 穢れの連鎖                                |


### Vayne
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Night Hunter                            | 暗夜猎手                | 夜之狩獵                                     | ナイトハンター                            |
| Tumble                                  | 闪避突袭                | 翻滾瞄準                                     | タンブル                                  |
| Silver Bolts                            | 圣银弩箭                | 神聖銀箭                                     | シルバーボルト                            |
| Condemn                                 | 恶魔审判                | 重型弩箭                                     | パニッシュメント                          |
| Final Hour                              | 终极时刻                | 死亡通緝                                     | ファイナルアワー                          |


### Veigar
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Phenomenal Evil Power                   | 超凡邪力                | 極度邪惡能量                                 | 偉大なる悪の力                            |
| Baleful Strike                          | 黑暗祭祀                | 黑暗祭祀                                     | イーヴィルストライク                      |
| Dark Matter                             | 黑暗物质                | 黑暗物質                                     | ダークマター                              |
| Event Horizon                           | 扭曲空间                | 扭曲空間                                     | イベントホライズン                        |
| Primordial Burst                        | 能量爆裂                | 能量爆裂                                     | メテオバースト                            |


### Velkoz
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Organic Deconstruction                  | 有机体解构              | 結構毀滅                                     | 有機分解                                  |
| Plasma Fission                          | 等离子裂变              | 分裂電漿                                     | 電離炸裂弾                                |
| Void Rift                               | 虚空裂隙                | 虛空裂痕                                     | ヴォイドの裂谷                            |
| Tectonic Disruption                     | 构造分解                | 反物質瓦解                                   | 地殻砕裂                                  |
| Life Form Disintegration Ray            | 生命形态瓦解射线        | 生化射線                                     | 生体破壊光線                              |


### Vi
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Blast Shield                            | 爆裂护盾                | 爆破武裝                                     | ケンカの作法                              |
| Vault Breaker                           | 强能冲拳                | 蓄能衝擊                                     | 真っすぐいってぶっとばす                  |
| Denting Blows                           | 爆弹重拳                | 三重極限                                     | メッタ打ち                                |
| Excessive Force                         | 透体之劲                | 粉碎震波                                     | おかわりだ                                |
| Assault and Battery                     | 天霸横空烈轰            | 火瀑連擊                                     | 自慢の拳                                  |


### Viego
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Sovereign's Domination                  | 君命已决                | 王權統御                                     | 王の支配                                  |
| Blade of the Ruined King                | 破败王剑                | 殞落王者之劍                                 | 滅びの王剣                                |
| Spectral Maw                            | 千载幽咽                | 冥魂之噬                                     | 亡霊の嘆き                                |
| Harrowed Path                           | 茫茫焦土                | 幽影之徑                                     | 彷徨える苦悶                              |
| Heartbreaker                            | 痛贯天灵                | 破心者                                       | ハートブレイカー                          |


### Viktor
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Glorious Evolution                      | 光荣进化                | 榮光進化                                     | グロリアス エヴォリューション             |
| Siphon Power                            | 虹吸能量                | 能量守恆                                     | パワーブラスト                            |
| Gravity Field                           | 重力场                  | 萬有引力產生裝置                             | グラビティフィールド                      |
| Death Ray                               | 死亡射线                | 死亡射線                                     | デス・レイ                                |
| Chaos Storm                             | 混乱风暴                | 渾沌風暴                                     | カオスストーム                            |


### Vladimir
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Crimson Pact                            | 血色契约                | 血色契約                                     | 真紅の盟約                                |
| Transfusion                             | 鲜血转换                | 鮮血轉換                                     | 吸血                                      |
| Sanguine Pool                           | 血红之池                | 血紅之池                                     | 紅血の沼                                  |
| Tides of Blood                          | 血之潮汐                | 血之潮汐                                     | 血液奔流                                  |
| Hemoplague                              | 血之瘟疫                | 血之瘟疫                                     | 呪血の渦                                  |


### Volibear
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| The Relentless Storm                    | 狂雷渐起                | 無情風暴                                     | 無慈悲の嵐                                |
| Thundering Smash                        | 擂首一击                | 雷霆貫擊                                     | 稲妻の猛攻                                |
| Frenzied Maul                           | 暴怒撕咬                | 狂熊撕咬                                     | 激昂の斬撃                                |
| Sky Splitter                            | 霹天雳地                | 蒼穹裂隙                                     | 天破の一撃                                |
| Stormbringer                            | 天声震落                | 風暴使者                                     | 嵐を起こす者                              |


### Warwick
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Eternal Hunger                          | 血之饥渴                | 永恆飢渴                                     | 永遠の渇き                                |
| Jaws of the Beast                       | 野兽之口                | 猛獸狂顎                                     | 野獣の牙                                  |
| Blood Hunt                              | 鲜血追猎                | 血跡獵蹤                                     | 血の追跡                                  |
| Primal Howl                             | 远祖嗥叫                | 本能怒嚎                                     | 怒りの咆哮                                |
| Infinite Duress                         | 无尽束缚                | 無盡束縛                                     | 絶狼牙連撃                                |


### Xayah
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Clean Cuts                              | 锐切                    | 一翦兩斷                                     | クリーンカット                            |
| Double Daggers                          | 双刃                    | 赤落連匕                                     | ダブルダガー                              |
| Deadly Plumage                          | 致死羽衣                | 奪命疾翼                                     | デッドリープルーム                        |
| Bladecaller                             | 倒钩                    | 漫天血刃                                     | ブレードコーラー                          |
| Featherstorm                            | 暴风羽刃                | 驟羽暴風                                     | フェザーストーム                          |


### Xerath
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Mana Surge                              | 法力澎湃                | 秘術強襲                                     | マナサージ                                |
| Arcanopulse                             | 奥能脉冲                | 秘術脈衝                                     | アルカノパルス                            |
| Eye of Destruction                      | 毁灭之眼                | 毀滅之眼                                     | デストラクションアイ                      |
| Shocking Orb                            | 冲击法球                | 幻魔打擊                                     | ショックオーブ                            |
| Rite of the Arcane                      | 奥术仪式                | 魔導祭典                                     | アーケーンライト                          |


### XinZhao
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Determination                           | 果决                    | 鬥戰決心                                     | 不退転                                    |
| Three Talon Strike                      | 三重爪击                | 三重爪擊                                     | 三槍撃                                    |
| Wind Becomes Lightning                  | 风斩电刺                | 風雷迅馳                                     | 風成雷鳴                                  |
| Audacious Charge                        | 无畏冲锋                | 一騎當先                                     | 兵貴神速                                  |
| Crescent Guard                          | 新月护卫                | 新月無雙                                     | 三日月槍守                                |


### Yasuo
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Way of the Wanderer                     | 浪客之道                | 浪人之道                                     | 浪人道                                    |
| Steel Tempest                           | 斩钢闪                  | 鋼鐵暴雪                                     | 抜刀                                      |
| Wind Wall                               | 风之障壁                | 風牆鐵壁                                     | 風殺の壁                                  |
| Sweeping Blade                          | 踏前斩                  | 刃敵千軍                                     | 風薙ぎ                                    |
| Last Breath                             | 狂风绝息斩              | 奪命氣息                                     | 鬼哭啾々                                  |


### Yone
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Way of the Hunter                       | 狩人之道                | 獵人之道                                     | 狩鬼道                                    |
| Mortal Steel                            | 错玉切                  | 鋼鐵凡志                                     | 斬命刀                                    |
| Spirit Cleave                           | 凛神斩                  | 滅魂斬                                       | 霊断刀                                    |
| Soul Unbound                            | 破障之锋                | 釋魂之刃                                     | 縛魂の解放                                |
| Fate Sealed                             | 封尘绝念斩              | 二刀流奧義 ─                                 | 冥封一閃                                  |


### Yorick
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Shepherd of Souls                       | 牧魂人                  | 亡魂牧人                                     | 魂の導き手                                |
| Last Rites                              | 临终仪式                | 臨終葬儀                                     | 葬送                                      |
| Dark Procession                         | 暗灵缠身                | 黯影屍陣                                     | 屍の列                                    |
| Mourning Mist                           | 哀伤之雾                | 悲鳴瘴霧                                     | 悲嘆の霧                                  |
| Eulogy of the Isles                     | 海屿悼词                | 荒島輓歌                                     | 嘆きの墓標                                |


### Yuumi
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Bop 'n' Block                           | 连打带挡                | 境界之護                                     | たたいてまもって                          |
| Prowling Projectile                     | 摸鱼飞弹                | 奇幻圖騰                                     | きまぐれミサイル                          |
| You and Me!                             | 悠米出动！              | 飛撲抱抱！                                   | ユー＆ミー！                              |
| Zoomies                                 | 旺盛精力                | 蹦蹦衝刺                                     | バビューン！                              |
| Final Chapter                           | 魔典终章                | 最終篇章                                     | ファイナルチャプター                      |


### Zac
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Cell Division                           | 细胞分裂                | 組織分裂                                     | はぐれスライム                            |
| Stretching Strikes                      | 延伸打击                | 橡膠飛拳                                     | スライムパンチ                            |
| Unstable Matter                         | 不稳定物质              | 自體爆破                                     | スライムクラッシュ                        |
| Elastic Slingshot                       | 橡筋弹弓                | 必殺黏星                                     | ブッ飛びスライム                          |
| Let's Bounce!                           | 动感弹球                | 活蹦亂跳！                                   | レッツバウンス！                          |


### Zed
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Contempt for the Weak                   | 影忍法！灭魂劫          | 強者特權                                     | 弱者必衰                                  |
| Razor Shuriken                          | 影奥义！诸刃            | 風魔手裡劍                                   | 風魔手裏剣                                |
| Living Shadow                           | 影奥义！分身            | 疾風殘影                                     | 影分身                                    |
| Shadow Slash                            | 影奥义！鬼斩            | 影斬                                         | 影薙ぎ                                    |
| Death Mark                              | 禁奥义！瞬狱影杀阵      | 死亡印記                                     | 死の刻印                                  |


### Ziggs
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Short Fuse                              | 一触即发                | 即刻爆發                                     | ショートヒューズ                          |
| Bouncing Bomb                           | 弹跳炸弹                | 彈跳炸彈                                     | バウンドボム                              |
| Satchel Charge                          | 定点爆破                | 技術性引爆                                   | エンジニアボム                            |
| Hexplosive Minefield                    | 海克斯爆破雷区          | 海克斯詭雷                                   | ヘクステックマイン                        |
| Mega Inferno Bomb                       | 科学的地狱火炮          | 煉獄炸彈                                     | メガインフェルノボム                      |


### Zilean
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Time In A Bottle                        | 瓶中时光                | 時光之瓶                                     | タイムインボトル                          |
| Time Bomb                               | 定时炸弹                | 定時炸彈                                     | タイムボム                                |
| Rewind                                  | 穿梭未来                | 時光回溯                                     | リワインド                                |
| Time Warp                               | 时光发条                | 時間扭曲                                     | タイムワープ                              |
| Chronoshift                             | 时光倒流                | 時光倒流                                     | クロノシフト                              |


### Zoe
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| More Sparkles!                          | 烟火四射！              | 閃耀星火                                     | スパークル！                              |
| Paddle Star!                            | 飞星乱入！              | 星迴百轉                                     | パドルスター                              |
| Spell Thief                             | 窃法巧手                | 法術竊盜                                     | スペルシーフ                              |
| Sleepy Trouble Bubble                   | 催眠气泡                | 沉睡夢域                                     | スリープバブル                            |
| Portal Jump                             | 折返跃迁                | 星界躍動                                     | ポータルジャンプ                          |


### Zyra
  
| en_US                                   | zh_CN                   | zh_TW                                        | ja_JP                                     |
| :--------------------                   | :-----------            | :-----------                                 | :---------------                          |
| Garden of Thorns                        | 荆棘花园                | 荊棘花園                                     | 茨の楽園                                  |
| Deadly Spines                           | 致命棘刺                | 致死棘刺                                     | 死華の棘                                  |
| Rampant Growth                          | 狂野生长                | 狂暴蔓延                                     | 狂い咲き                                  |
| Grasping Roots                          | 缠绕之根                | 索命棘蔓                                     | 捕縛の根                                  |
| Stranglethorns                          | 绞杀之藤                | 致命綻放                                     | 茨のゆりかご                              |

  
  