## 所有嘤熊列表

主要是读取这份文件，
如果要更改地区，版本，直接修改参数即可。
http://ddragon.leagueoflegends.com/cdn/11.9.1/data/en_US/champion.json
  
此处主要是获取英雄的基础资料，例如这个版本一共有多少嘤熊，以及他们对应的 ID, Name.  
获取到之后，再具体读取它的游戏资料，例如技能、属性等。     
http://ddragon.leagueoflegends.com/cdn/11.9.1/data/en_US/champion/Aatrox.json
  
  
```python
from urllib import request
import json

version = '11.9.1'
languages = 'en_US'
url = f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{languages}/champion.json"

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))


data = fetch_data(url)
print(url)
print([e for e in data['data']])
```
  
  
```
['Aatrox', 'Ahri', 'Akali', 'Alistar', 'Amumu', 'Anivia', 'Annie', 'Aphelios', 'Ashe', 'AurelionSol', 'Azir', 'Bard', 'Blitzcrank', 'Brand', 'Braum', 'Caitlyn', 'Camille', 'Cassiopeia', 'Chogath', 'Corki', 'Darius', 'Diana', 'Draven', 'DrMundo', 'Ekko', 'Elise', 'Evelynn', 'Ezreal', 'Fiddlesticks', 'Fiora', 'Fizz', 'Galio', 'Gangplank', 'Garen', 'Gnar', 'Gragas', 'Graves', 'Gwen', 'Hecarim', 'Heimerdinger', 'Illaoi', 'Irelia', 'Ivern', 'Janna', 'JarvanIV', 'Jax', 'Jayce', 'Jhin', 'Jinx', 'Kaisa', 'Kalista', 'Karma', 'Karthus', 'Kassadin', 'Katarina', 'Kayle', 'Kayn', 'Kennen', 'Khazix', 'Kindred', 'Kled', 'KogMaw', 'Leblanc', 'LeeSin', 'Leona', 'Lillia', 'Lissandra', 'Lucian', 'Lulu', 'Lux', 'Malphite', 'Malzahar', 'Maokai', 'MasterYi', 'MissFortune', 'MonkeyKing', 'Mordekaiser', 'Morgana', 'Nami', 'Nasus', 'Nautilus', 'Neeko', 'Nidalee', 'Nocturne', 'Nunu', 'Olaf', 'Orianna', 'Ornn', 'Pantheon', 'Poppy', 'Pyke', 'Qiyana', 'Quinn', 'Rakan', 'Rammus', 'RekSai', 'Rell', 'Renekton', 'Rengar', 'Riven', 'Rumble', 'Ryze', 'Samira', 'Sejuani', 'Senna', 'Seraphine', 'Sett', 'Shaco', 'Shen', 'Shyvana', 'Singed', 'Sion', 'Sivir', 'Skarner', 'Sona', 'Soraka', 'Swain', 'Sylas', 'Syndra', 'TahmKench', 'Taliyah', 'Talon', 'Taric', 'Teemo', 'Thresh', 'Tristana', 'Trundle', 'Tryndamere', 'TwistedFate', 'Twitch', 'Udyr', 'Urgot', 'Varus', 'Vayne', 'Veigar', 'Velkoz', 'Vi', 'Viego', 'Viktor', 'Vladimir', 'Volibear', 'Warwick', 'Xayah', 'Xerath', 'XinZhao', 'Yasuo', 'Yone', 'Yorick', 'Yuumi', 'Zac', 'Zed', 'Ziggs', 'Zilean', 'Zoe', 'Zyra']
```


## 表格
 
```python
from urllib import request
import json

version = '11.9.1'
languages = 'en_US'
url = f"http://ddragon.leagueoflegends.com/cdn/{version}/data/{languages}/champion.json"

print(url)

def fetch_data(url): 
    with request.urlopen(request.Request(url)) as f: return json.loads(f.read().decode('utf-8'))

data = fetch_data(url)

print( [{ 
    'key': data['data'][champion]['key'], 
    'id': data['data'][champion]['id'], 
    'name': data['data'][champion]['name'], 
    'title': data['data'][champion]['title'], 
    'blurb': data['data'][champion]['blurb'], 
    } for champion in data['data']] )
```


### zh_CN
| key | id           | name    | title   |
| --- | ------------ | ------- | ------- |
| 266 | Aatrox       | 暗裔剑魔    | 亚托克斯    |
| 103 | Ahri         | 九尾妖狐    | 阿狸      |
| 84  | Akali        | 离群之刺    | 阿卡丽     |
| 12  | Alistar      | 牛头酋长    | 阿利斯塔    |
| 32  | Amumu        | 殇之木乃伊   | 阿木木     |
| 34  | Anivia       | 冰晶凤凰    | 艾尼维亚    |
| 1   | Annie        | 黑暗之女    | 安妮      |
| 523 | Aphelios     | 残月之肃    | 厄斐琉斯    |
| 22  | Ashe         | 寒冰射手    | 艾希      |
| 136 | AurelionSol  | 铸星龙王    | 奥瑞利安·索尔 |
| 268 | Azir         | 沙漠皇帝    | 阿兹尔     |
| 432 | Bard         | 星界游神    | 巴德      |
| 53  | Blitzcrank   | 蒸汽机器人   | 布里茨     |
| 63  | Brand        | 复仇焰魂    | 布兰德     |
| 201 | Braum        | 弗雷尔卓德之心 | 布隆      |
| 51  | Caitlyn      | 皮城女警    | 凯特琳     |
| 164 | Camille      | 青钢影     | 卡蜜尔     |
| 69  | Cassiopeia   | 魔蛇之拥    | 卡西奥佩娅   |
| 31  | Chogath      | 虚空恐惧    | 科加斯     |
| 42  | Corki        | 英勇投弹手   | 库奇      |
| 122 | Darius       | 诺克萨斯之手  | 德莱厄斯    |
| 131 | Diana        | 皎月女神    | 黛安娜     |
| 119 | Draven       | 荣耀行刑官   | 德莱文     |
| 36  | DrMundo      | 祖安狂人    | 蒙多医生    |
| 245 | Ekko         | 时间刺客    | 艾克      |
| 60  | Elise        | 蜘蛛女皇    | 伊莉丝     |
| 28  | Evelynn      | 痛苦之拥    | 伊芙琳     |
| 81  | Ezreal       | 探险家     | 伊泽瑞尔    |
| 9   | Fiddlesticks | 远古恐惧    | 费德提克    |
| 114 | Fiora        | 无双剑姬    | 菲奥娜     |
| 105 | Fizz         | 潮汐海灵    | 菲兹      |
| 3   | Galio        | 正义巨像    | 加里奥     |
| 41  | Gangplank    | 海洋之灾    | 普朗克     |
| 86  | Garen        | 德玛西亚之力  | 盖伦      |
| 150 | Gnar         | 迷失之牙    | 纳尔      |
| 79  | Gragas       | 酒桶      | 古拉加斯    |
| 104 | Graves       | 法外狂徒    | 格雷福斯    |
| 887 | Gwen         | 灵罗娃娃    | 格温      |
| 120 | Hecarim      | 战争之影    | 赫卡里姆    |
| 74  | Heimerdinger | 大发明家    | 黑默丁格    |
| 420 | Illaoi       | 海兽祭司    | 俄洛伊     |
| 39  | Irelia       | 刀锋舞者    | 艾瑞莉娅    |
| 427 | Ivern        | 翠神      | 艾翁      |
| 40  | Janna        | 风暴之怒    | 迦娜      |
| 59  | JarvanIV     | 德玛西亚皇子  | 嘉文四世    |
| 24  | Jax          | 武器大师    | 贾克斯     |
| 126 | Jayce        | 未来守护者   | 杰斯      |
| 202 | Jhin         | 戏命师     | 烬       |
| 222 | Jinx         | 暴走萝莉    | 金克丝     |
| 145 | Kaisa        | 虚空之女    | 卡莎      |
| 429 | Kalista      | 复仇之矛    | 卡莉丝塔    |
| 43  | Karma        | 天启者     | 卡尔玛     |
| 30  | Karthus      | 死亡颂唱者   | 卡尔萨斯    |
| 38  | Kassadin     | 虚空行者    | 卡萨丁     |
| 55  | Katarina     | 不祥之刃    | 卡特琳娜    |
| 10  | Kayle        | 正义天使    | 凯尔      |
| 141 | Kayn         | 影流之镰    | 凯隐      |
| 85  | Kennen       | 狂暴之心    | 凯南      |
| 121 | Khazix       | 虚空掠夺者   | 卡兹克     |
| 203 | Kindred      | 永猎双子    | 千珏      |
| 240 | Kled         | 暴怒骑士    | 克烈      |
| 96  | KogMaw       | 深渊巨口    | 克格莫     |
| 7   | Leblanc      | 诡术妖姬    | 乐芙兰     |
| 64  | LeeSin       | 盲僧      | 李青      |
| 89  | Leona        | 曙光女神    | 蕾欧娜     |
| 876 | Lillia       | 含羞蓓蕾    | 莉莉娅     |
| 127 | Lissandra    | 冰霜女巫    | 丽桑卓     |
| 236 | Lucian       | 圣枪游侠    | 卢锡安     |
| 117 | Lulu         | 仙灵女巫    | 璐璐      |
| 99  | Lux          | 光辉女郎    | 拉克丝     |
| 54  | Malphite     | 熔岩巨兽    | 墨菲特     |
| 90  | Malzahar     | 虚空先知    | 玛尔扎哈    |
| 57  | Maokai       | 扭曲树精    | 茂凯      |
| 11  | MasterYi     | 无极剑圣    | 易       |
| 21  | MissFortune  | 赏金猎人    | 厄运小姐    |
| 62  | MonkeyKing   | 齐天大圣    | 孙悟空     |
| 82  | Mordekaiser  | 铁铠冥魂    | 莫德凯撒    |
| 25  | Morgana      | 堕落天使    | 莫甘娜     |
| 267 | Nami         | 唤潮鲛姬    | 娜美      |
| 75  | Nasus        | 沙漠死神    | 内瑟斯     |
| 111 | Nautilus     | 深海泰坦    | 诺提勒斯    |
| 518 | Neeko        | 万花通灵    | 妮蔻      |
| 76  | Nidalee      | 狂野女猎手   | 奈德丽     |
| 56  | Nocturne     | 永恒梦魇    | 魔腾      |
| 20  | Nunu         | 雪原双子    | 努努和威朗普  |
| 2   | Olaf         | 狂战士     | 奥拉夫     |
| 61  | Orianna      | 发条魔灵    | 奥莉安娜    |
| 516 | Ornn         | 山隐之焰    | 奥恩      |
| 80  | Pantheon     | 不屈之枪    | 潘森      |
| 78  | Poppy        | 圣锤之毅    | 波比      |
| 555 | Pyke         | 血港鬼影    | 派克      |
| 246 | Qiyana       | 元素女皇    | 奇亚娜     |
| 133 | Quinn        | 德玛西亚之翼  | 奎因      |
| 497 | Rakan        | 幻翎      | 洛       |
| 33  | Rammus       | 披甲龙龟    | 拉莫斯     |
| 421 | RekSai       | 虚空遁地兽   | 雷克塞     |
| 526 | Rell         | 镕铁少女    | 芮尔      |
| 58  | Renekton     | 荒漠屠夫    | 雷克顿     |
| 107 | Rengar       | 傲之追猎者   | 雷恩加尔    |
| 92  | Riven        | 放逐之刃    | 锐雯      |
| 68  | Rumble       | 机械公敌    | 兰博      |
| 13  | Ryze         | 符文法师    | 瑞兹      |
| 360 | Samira       | 沙漠玫瑰    | 莎弥拉     |
| 113 | Sejuani      | 北地之怒    | 瑟庄妮     |
| 235 | Senna        | 涤魂圣枪    | 赛娜      |
| 147 | Seraphine    | 星籁歌姬    | 萨勒芬妮    |
| 875 | Sett         | 腕豪      | 瑟提      |
| 35  | Shaco        | 恶魔小丑    | 萨科      |
| 98  | Shen         | 暮光之眼    | 慎       |
| 102 | Shyvana      | 龙血武姬    | 希瓦娜     |
| 27  | Singed       | 炼金术士    | 辛吉德     |
| 14  | Sion         | 亡灵战神    | 赛恩      |
| 15  | Sivir        | 战争女神    | 希维尔     |
| 72  | Skarner      | 水晶先锋    | 斯卡纳     |
| 37  | Sona         | 琴瑟仙女    | 娑娜      |
| 16  | Soraka       | 众星之子    | 索拉卡     |
| 50  | Swain        | 诺克萨斯统领  | 斯维因     |
| 517 | Sylas        | 解脱者     | 塞拉斯     |
| 134 | Syndra       | 暗黑元首    | 辛德拉     |
| 223 | TahmKench    | 河流之王    | 塔姆      |
| 163 | Taliyah      | 岩雀      | 塔莉垭     |
| 91  | Talon        | 刀锋之影    | 泰隆      |
| 44  | Taric        | 瓦洛兰之盾   | 塔里克     |
| 17  | Teemo        | 迅捷斥候    | 提莫      |
| 412 | Thresh       | 魂锁典狱长   | 锤石      |
| 18  | Tristana     | 麦林炮手    | 崔丝塔娜    |
| 48  | Trundle      | 巨魔之王    | 特朗德尔    |
| 23  | Tryndamere   | 蛮族之王    | 泰达米尔    |
| 4   | TwistedFate  | 卡牌大师    | 崔斯特     |
| 29  | Twitch       | 瘟疫之源    | 图奇      |
| 77  | Udyr         | 兽灵行者    | 乌迪尔     |
| 6   | Urgot        | 无畏战车    | 厄加特     |
| 110 | Varus        | 惩戒之箭    | 韦鲁斯     |
| 67  | Vayne        | 暗夜猎手    | 薇恩      |
| 45  | Veigar       | 邪恶小法师   | 维迦      |
| 161 | Velkoz       | 虚空之眼    | 维克兹     |
| 254 | Vi           | 皮城执法官   | 蔚       |
| 234 | Viego        | 破败之王    | 佛耶戈     |
| 112 | Viktor       | 机械先驱    | 维克托     |
| 8   | Vladimir     | 猩红收割者   | 弗拉基米尔   |
| 106 | Volibear     | 不灭狂雷    | 沃利贝尔    |
| 19  | Warwick      | 祖安怒兽    | 沃里克     |
| 498 | Xayah        | 逆羽      | 霞       |
| 101 | Xerath       | 远古巫灵    | 泽拉斯     |
| 5   | XinZhao      | 德邦总管    | 赵信      |
| 157 | Yasuo        | 疾风剑豪    | 亚索      |
| 777 | Yone         | 封魔剑魂    | 永恩      |
| 83  | Yorick       | 牧魂人     | 约里克     |
| 350 | Yuumi        | 魔法猫咪    | 悠米      |
| 154 | Zac          | 生化魔人    | 扎克      |
| 238 | Zed          | 影流之主    | 劫       |
| 115 | Ziggs        | 爆破鬼才    | 吉格斯     |
| 26  | Zilean       | 时光守护者   | 基兰      |
| 142 | Zoe          | 暮光星灵    | 佐伊      |
| 143 | Zyra         | 荆棘之兴    | 婕拉      |                                                           |


### en_US

| key | id           | name           | title                       |
| --- | ------------ | -------------- | --------------------------- |
| 266 | Aatrox       | Aatrox         | the Darkin Blade            |
| 103 | Ahri         | Ahri           | the Nine-Tailed Fox         |
| 84  | Akali        | Akali          | the Rogue Assassin          |
| 12  | Alistar      | Alistar        | the Minotaur                |
| 32  | Amumu        | Amumu          | the Sad Mummy               |
| 34  | Anivia       | Anivia         | the Cryophoenix             |
| 1   | Annie        | Annie          | the Dark Child              |
| 523 | Aphelios     | Aphelios       | the Weapon of the Faithful  |
| 22  | Ashe         | Ashe           | the Frost Archer            |
| 136 | AurelionSol  | Aurelion Sol   | The Star Forger             |
| 268 | Azir         | Azir           | the Emperor of the Sands    |
| 432 | Bard         | Bard           | the Wandering Caretaker     |
| 53  | Blitzcrank   | Blitzcrank     | the Great Steam Golem       |
| 63  | Brand        | Brand          | the Burning Vengeance       |
| 201 | Braum        | Braum          | the Heart of the Freljord   |
| 51  | Caitlyn      | Caitlyn        | the Sheriff of Piltover     |
| 164 | Camille      | Camille        | the Steel Shadow            |
| 69  | Cassiopeia   | Cassiopeia     | the Serpent's Embrace       |
| 31  | Chogath      | Cho'Gath       | the Terror of the Void      |
| 42  | Corki        | Corki          | the Daring Bombardier       |
| 122 | Darius       | Darius         | the Hand of Noxus           |
| 131 | Diana        | Diana          | Scorn of the Moon           |
| 119 | Draven       | Draven         | the Glorious Executioner    |
| 36  | DrMundo      | Dr. Mundo      | the Madman of Zaun          |
| 245 | Ekko         | Ekko           | the Boy Who Shattered Time  |
| 60  | Elise        | Elise          | the Spider Queen            |
| 28  | Evelynn      | Evelynn        | Agony's Embrace             |
| 81  | Ezreal       | Ezreal         | the Prodigal Explorer       |
| 9   | Fiddlesticks | Fiddlesticks   | the Ancient Fear            |
| 114 | Fiora        | Fiora          | the Grand Duelist           |
| 105 | Fizz         | Fizz           | the Tidal Trickster         |
| 3   | Galio        | Galio          | the Colossus                |
| 41  | Gangplank    | Gangplank      | the Saltwater Scourge       |
| 86  | Garen        | Garen          | The Might of Demacia        |
| 150 | Gnar         | Gnar           | the Missing Link            |
| 79  | Gragas       | Gragas         | the Rabble Rouser           |
| 104 | Graves       | Graves         | the Outlaw                  |
| 887 | Gwen         | Gwen           | The Hallowed Seamstress     |
| 120 | Hecarim      | Hecarim        | the Shadow of War           |
| 74  | Heimerdinger | Heimerdinger   | the Revered Inventor        |
| 420 | Illaoi       | Illaoi         | the Kraken Priestess        |
| 39  | Irelia       | Irelia         | the Blade Dancer            |
| 427 | Ivern        | Ivern          | the Green Father            |
| 40  | Janna        | Janna          | the Storm's Fury            |
| 59  | JarvanIV     | Jarvan IV      | the Exemplar of Demacia     |
| 24  | Jax          | Jax            | Grandmaster at Arms         |
| 126 | Jayce        | Jayce          | the Defender of Tomorrow    |
| 202 | Jhin         | Jhin           | the Virtuoso                |
| 222 | Jinx         | Jinx           | the Loose Cannon            |
| 145 | Kaisa        | Kai'Sa         | Daughter of the Void        |
| 429 | Kalista      | Kalista        | the Spear of Vengeance      |
| 43  | Karma        | Karma          | the Enlightened One         |
| 30  | Karthus      | Karthus        | the Deathsinger             |
| 38  | Kassadin     | Kassadin       | the Void Walker             |
| 55  | Katarina     | Katarina       | the Sinister Blade          |
| 10  | Kayle        | Kayle          | the Righteous               |
| 141 | Kayn         | Kayn           | the Shadow Reaper           |
| 85  | Kennen       | Kennen         | the Heart of the Tempest    |
| 121 | Khazix       | Kha'Zix        | the Voidreaver              |
| 203 | Kindred      | Kindred        | The Eternal Hunters         |
| 240 | Kled         | Kled           | the Cantankerous Cavalier   |
| 96  | KogMaw       | Kog'Maw        | the Mouth of the Abyss      |
| 7   | Leblanc      | LeBlanc        | the Deceiver                |
| 64  | LeeSin       | Lee Sin        | the Blind Monk              |
| 89  | Leona        | Leona          | the Radiant Dawn            |
| 876 | Lillia       | Lillia         | the Bashful Bloom           |
| 127 | Lissandra    | Lissandra      | the Ice Witch               |
| 236 | Lucian       | Lucian         | the Purifier                |
| 117 | Lulu         | Lulu           | the Fae Sorceress           |
| 99  | Lux          | Lux            | the Lady of Luminosity      |
| 54  | Malphite     | Malphite       | Shard of the Monolith       |
| 90  | Malzahar     | Malzahar       | the Prophet of the Void     |
| 57  | Maokai       | Maokai         | the Twisted Treant          |
| 11  | MasterYi     | Master Yi      | the Wuju Bladesman          |
| 21  | MissFortune  | Miss Fortune   | the Bounty Hunter           |
| 62  | MonkeyKing   | Wukong         | the Monkey King             |
| 82  | Mordekaiser  | Mordekaiser    | the Iron Revenant           |
| 25  | Morgana      | Morgana        | the Fallen                  |
| 267 | Nami         | Nami           | the Tidecaller              |
| 75  | Nasus        | Nasus          | the Curator of the Sands    |
| 111 | Nautilus     | Nautilus       | the Titan of the Depths     |
| 518 | Neeko        | Neeko          | the Curious Chameleon       |
| 76  | Nidalee      | Nidalee        | the Bestial Huntress        |
| 56  | Nocturne     | Nocturne       | the Eternal Nightmare       |
| 20  | Nunu         | Nunu & Willump | the Boy and His Yeti        |
| 2   | Olaf         | Olaf           | the Berserker               |
| 61  | Orianna      | Orianna        | the Lady of Clockwork       |
| 516 | Ornn         | Ornn           | The Fire below the Mountain |
| 80  | Pantheon     | Pantheon       | the Unbreakable Spear       |
| 78  | Poppy        | Poppy          | Keeper of the Hammer        |
| 555 | Pyke         | Pyke           | the Bloodharbor Ripper      |
| 246 | Qiyana       | Qiyana         | Empress of the Elements     |
| 133 | Quinn        | Quinn          | Demacia's Wings             |
| 497 | Rakan        | Rakan          | The Charmer                 |
| 33  | Rammus       | Rammus         | the Armordillo              |
| 421 | RekSai       | Rek'Sai        | the Void Burrower           |
| 526 | Rell         | Rell           | the Iron Maiden             |
| 58  | Renekton     | Renekton       | the Butcher of the Sands    |
| 107 | Rengar       | Rengar         | the Pridestalker            |
| 92  | Riven        | Riven          | the Exile                   |
| 68  | Rumble       | Rumble         | the Mechanized Menace       |
| 13  | Ryze         | Ryze           | the Rune Mage               |
| 360 | Samira       | Samira         | the Desert Rose             |
| 113 | Sejuani      | Sejuani        | Fury of the North           |
| 235 | Senna        | Senna          | the Redeemer                |
| 147 | Seraphine    | Seraphine      | the Starry-Eyed Songstress  |
| 875 | Sett         | Sett           | the Boss                    |
| 35  | Shaco        | Shaco          | the Demon Jester            |
| 98  | Shen         | Shen           | the Eye of Twilight         |
| 102 | Shyvana      | Shyvana        | the Half-Dragon             |
| 27  | Singed       | Singed         | the Mad Chemist             |
| 14  | Sion         | Sion           | The Undead Juggernaut       |
| 15  | Sivir        | Sivir          | the Battle Mistress         |
| 72  | Skarner      | Skarner        | the Crystal Vanguard        |
| 37  | Sona         | Sona           | Maven of the Strings        |
| 16  | Soraka       | Soraka         | the Starchild               |
| 50  | Swain        | Swain          | the Noxian Grand General    |
| 517 | Sylas        | Sylas          | the Unshackled              |
| 134 | Syndra       | Syndra         | the Dark Sovereign          |
| 223 | TahmKench    | Tahm Kench     | the River King              |
| 163 | Taliyah      | Taliyah        | the Stoneweaver             |
| 91  | Talon        | Talon          | the Blade's Shadow          |
| 44  | Taric        | Taric          | the Shield of Valoran       |
| 17  | Teemo        | Teemo          | the Swift Scout             |
| 412 | Thresh       | Thresh         | the Chain Warden            |
| 18  | Tristana     | Tristana       | the Yordle Gunner           |
| 48  | Trundle      | Trundle        | the Troll King              |
| 23  | Tryndamere   | Tryndamere     | the Barbarian King          |
| 4   | TwistedFate  | Twisted Fate   | the Card Master             |
| 29  | Twitch       | Twitch         | the Plague Rat              |
| 77  | Udyr         | Udyr           | the Spirit Walker           |
| 6   | Urgot        | Urgot          | the Dreadnought             |
| 110 | Varus        | Varus          | the Arrow of Retribution    |
| 67  | Vayne        | Vayne          | the Night Hunter            |
| 45  | Veigar       | Veigar         | the Tiny Master of Evil     |
| 161 | Velkoz       | Vel'Koz        | the Eye of the Void         |
| 254 | Vi           | Vi             | the Piltover Enforcer       |
| 234 | Viego        | Viego          | The Ruined King             |
| 112 | Viktor       | Viktor         | the Machine Herald          |
| 8   | Vladimir     | Vladimir       | the Crimson Reaper          |
| 106 | Volibear     | Volibear       | the Relentless Storm        |
| 19  | Warwick      | Warwick        | the Uncaged Wrath of Zaun   |
| 498 | Xayah        | Xayah          | the Rebel                   |
| 101 | Xerath       | Xerath         | the Magus Ascendant         |
| 5   | XinZhao      | Xin Zhao       | the Seneschal of Demacia    |
| 157 | Yasuo        | Yasuo          | the Unforgiven              |
| 777 | Yone         | Yone           | the Unforgotten             |
| 83  | Yorick       | Yorick         | Shepherd of Souls           |
| 350 | Yuumi        | Yuumi          | the Magical Cat             |
| 154 | Zac          | Zac            | the Secret Weapon           |
| 238 | Zed          | Zed            | the Master of Shadows       |
| 115 | Ziggs        | Ziggs          | the Hexplosives Expert      |
| 26  | Zilean       | Zilean         | the Chronokeeper            |
| 142 | Zoe          | Zoe            | the Aspect of Twilight      |
| 143 | Zyra         | Zyra           | Rise of the Thorns          |

