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

### zh_CN
| id      | name | description                                                      |
| ------- | ---- | ---------------------------------------------------------------- |
| AatroxQ | 暗裔利刃 | 亚托克斯向下猛砸他的巨剑，并造成物理伤害。他可以挥击三次，每次都有一个不同的范围效果。                      |
| AatroxW | 恶火束链 | 亚托克斯猛砸地面，对命中的第一个敌人造成伤害。英雄和大型野怪需要快速离开被影响的区域，否则就会被拖拽到中心并再次受到伤害。    |
| AatroxE | 暗影冲决 | 被动效果：亚托克斯会在对敌方英雄造成伤害时治疗自身。主动效果：他会朝一个方向突进。                        |
| AatroxR | 大灭   | 亚托克斯现出他的恶魔形态，恐惧附近的敌方小兵，并获得攻击力、治疗效果提升、以及移动速度。如果他参与了一次击杀，这个效果就会延长。 |

### zh_TW
| id      | name | description                                                     |
| ------- | ---- | --------------------------------------------------------------- |
| AatroxQ | 冥血邪劍 | 厄薩斯猛力揮砍大劍並造成物理傷害。最多可揮砍 3 次，每次都有不同的技能範圍。                         |
| AatroxW | 冥府血鏈 | 厄薩斯打擊地表，對首位命中的敵人造成傷害。若技能範圍內的敵方英雄和大型野怪未能及時逃離，他們將會被拉回範圍中心並再次受到傷害。 |
| AatroxE | 冥影衝鋒 | 被動效果為厄薩斯對敵方英雄造成傷害時回復自身生命。主動效果為朝某一個方向衝刺。                         |
| AatroxR | 劍魔滅世 | 厄薩斯釋放冥血之力，恐懼附近敵方小兵並獲得物理攻擊、提升生命值和移動速度。如果他取得了一個擊殺或助攻，此效果將會延長。     |

### en_US
| id      | name             | description                                                                                                                                                                                           |
| ------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AatroxQ | The Darkin Blade | Aatrox slams his greatsword down, dealing physical damage. He can swing three times, each with a different area of effect.                                                                            |
| AatroxW | Infernal Chains  | Aatrox smashes the ground, dealing damage to the first enemy hit. Champions and large monsters have to leave the impact area quickly or they will be dragged to the center and take the damage again. |
| AatroxE | Umbral Dash      | Passively, Aatrox heals when damaging enemy champions. On activation, he dashes in a direction.                                                                                                       |
| AatroxR | World Ender      | Aatrox unleashes his demonic form, fearing nearby enemy minions and gaining attack damage, increased healing, and movement speed. If he gets a takedown, this effect is extended.                     |


