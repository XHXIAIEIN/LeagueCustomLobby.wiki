# lol-perks

符文列表

## 符文页数量
```
lol-perks/v1/inventory
```

## 当前装备符文
```
/lol-perks/v1/currentpage
```

这里会获得 `id` 的属性，用于删除、修改等...

```json
{
    "autoModifiedSelections": [],
    "current": true,
    "id": 2022726021,
    "isActive": false,
    "isDeletable": true,
    "isEditable": true,
    "isValid": true,
    "lastModified": 1612381325940,
    "name": "新的符文页",
    "order": 2,
    "primaryStyleId": 8000,
    "selectedPerkIds": [
        8005,
        9111,
        9104,
        8014,
        8143,
        8134,
        5005,
        5002,
        5002
    ],
    "subStyleId": 8100
}
```

## 当前所有符文
```
/lol-perks/v1/pages
```


## 获取指定符文页

这里填入的是 `id`
```
/lol-perks/v1/pages/{id}
```



---


## [符文数据](http://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/zh_cn/v1/perks.json)

```
/lol-game-data/assets/v1/perks.json
```

## 精密

### 精密：基石

|  id     |   name      |                                         iconPath                                           |
| :------ | :---------- | :----------------------------------------------------------------------------------------- |
| 8005    | 强攻        | /lol-game-data/assets/v1/perk-images/Styles/Precision/PressTheAttack/PressTheAttack.png    |
| 8008    | 致命节奏    | /lol-game-data/assets/v1/perk-images/Styles/Precision/LethalTempo/LethalTempoTemp.png      |
| 8021    | 迅捷步法    | /lol-game-data/assets/v1/perk-images/Styles/Precision/FleetFootwork/FleetFootwork.png      |
| 8010    | 征服者      | /lol-game-data/assets/v1/perk-images/Styles/Precision/Conqueror/Conqueror.png              |


### 精密：英武（符文1)

|  id     |   name      |                                         iconPath                                           |
| :------ | :---------- | :----------------------------------------------------------------------------------------- |
| 9101    | 过量治疗    | /lol-game-data/assets/v1/perk-images/Styles/Precision/Overheal.png                         |
| 9111    | 凯旋        | /lol-game-data/assets/v1/perk-images/Styles/Precision/Triumph.png                          |
| 8009    | 气定神闲    | /lol-game-data/assets/v1/perk-images/Styles/Precision/PresenceOfMind/PresenceOfMind.png    |

### 精密：传说（符文2）

|  id     |    name       |                                          iconPath                                            |
| :------ | :------------ | :------------------------------------------------------------------------------------------- |
| 9104    | 传说：欢欣    | /lol-game-data/assets/v1/perk-images/Styles/Precision/LegendAlacrity/LegendAlacrity.png      |
| 9105    | 传说：韧性    | /lol-game-data/assets/v1/perk-images/Styles/Precision/LegendTenacity/LegendTenacity.png      |
| 9103    | 传说：血统    | /lol-game-data/assets/v1/perk-images/Styles/Precision/LegendBloodline/LegendBloodline.png    |


### 精密：战斗（符文3）

|  id     |   name      |                                      iconPath                                        |
| :------ | :---------- | :----------------------------------------------------------------------------------- |
| 8017    | 砍倒        | /lol-game-data/assets/v1/perk-images/Styles/Precision/CutDown/CutDown.png            |
| 8014    | 致命一击    | /lol-game-data/assets/v1/perk-images/Styles/Precision/CoupDeGrace/CoupDeGrace.png    |
| 8299    | 坚毅不倒    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/LastStand/LastStand.png          |


<br><br>

## 主宰


### 主宰：基石

|  id     |   name      |                                       iconPath                                          |
| :------ | :---------- | :-------------------------------------------------------------------------------------- |
| 8112    | 电刑        | /lol-game-data/assets/v1/perk-images/Styles/Domination/Electrocute/Electrocute.png      |
| 8124    | 掠食者      | /lol-game-data/assets/v1/perk-images/Styles/Domination/Predator/Predator.png            |
| 8128    | 黑暗收割    | /lol-game-data/assets/v1/perk-images/Styles/Domination/DarkHarvest/DarkHarvest.png      |
| 9923    | 丛刃        | /lol-game-data/assets/v1/perk-images/Styles/Domination/HailOfBlades/HailOfBlades.png    |


### 主宰：预谋（符文1）

|  id     |   name      |                                             iconPath                                                |
| :------ | :---------- | :-------------------------------------------------------------------------------------------------- |
| 8126    | 恶意中伤    | /lol-game-data/assets/v1/perk-images/Styles/Domination/CheapShot/CheapShot.png                      |
| 8139    | 血之滋味    | /lol-game-data/assets/v1/perk-images/Styles/Domination/TasteOfBlood/GreenTerror_TasteOfBlood.png    |
| 8143    | 猛然冲击    | /lol-game-data/assets/v1/perk-images/Styles/Domination/SuddenImpact/SuddenImpact.png                |


### 主宰：追踪（符文2）

|  id     |    name       |                                            iconPath                                               |
| :------ | :------------ | :------------------------------------------------------------------------------------------------ |
| 8136    | 僵尸守卫      | /lol-game-data/assets/v1/perk-images/Styles/Domination/ZombieWard/ZombieWard.png                  |
| 8120    | 幽灵魄罗      | /lol-game-data/assets/v1/perk-images/Styles/Domination/GhostPoro/GhostPoro.png                    |
| 8138    | 眼球收集器    | /lol-game-data/assets/v1/perk-images/Styles/Domination/EyeballCollection/EyeballCollection.png    |


### 主宰：狩猎（符文3）

|  id     |   name      |                                           iconPath                                              |
| :------ | :---------- | :---------------------------------------------------------------------------------------------- |
| 8135    | 贪欲猎手    | /lol-game-data/assets/v1/perk-images/Styles/Domination/RavenousHunter/RavenousHunter.png        |
| 8134    | 灵性猎手    | /lol-game-data/assets/v1/perk-images/Styles/Domination/IngeniousHunter/IngeniousHunter.png      |
| 8105    | 无情猎手    | /lol-game-data/assets/v1/perk-images/Styles/Domination/RelentlessHunter/RelentlessHunter.png    |
| 8106    | 终极猎人    | /lol-game-data/assets/v1/perk-images/Styles/Domination/UltimateHunter/UltimateHunter.png        |


<br><br>


## 巫术

### 巫术：基石

|  id     |    name       |                                     iconPath                                       |
| :------ | :------------ | :--------------------------------------------------------------------------------- |
| 8214    | 召唤：艾黎    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/SummonAery/SummonAery.png      |
| 8229    | 奥术彗星      | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/ArcaneComet/ArcaneComet.png    |
| 8230    | 相位猛冲      | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/PhaseRush/PhaseRush.png        |



### 巫术：宝物（符文 1）

|  id     |     name        |                                      iconPath                                        |
| :------ | :-------------- | :----------------------------------------------------------------------------------- |
| 8224    | 无效化之法球    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/NullifyingOrb/Pokeshield.png     |
| 8226    | 法力流系带      | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/ManaflowBand/ManaflowBand.png    |
| 8275    | 灵光披风        | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/NimbusCloak/6361.png             |


### 巫术：卓越（符文 2）

|  id     |   name      |                                       iconPath                                         |
| :------ | :---------- | :------------------------------------------------------------------------------------- |
| 8210    | 超然        | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/Transcendence/Transcendence.png    |
| 8234    | 迅捷        | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/Celerity/CelerityTemp.png          |
| 8233    | 绝对专注    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/AbsoluteFocus/AbsoluteFocus.png    |


### 巫术：威能（符文 3）

|  id     |   name      |                                        iconPath                                          |
| :------ | :---------- | :--------------------------------------------------------------------------------------- |
| 8237    | 焦灼        | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/Scorch/Scorch.png                    |
| 8232    | 水上行走    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/Waterwalking/Waterwalking.png        |
| 8236    | 风暴聚集    | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/GatheringStorm/GatheringStorm.png    |


<br><br>


## 坚决

### 坚决：基石

|  id     |   name      |                                           iconPath                                             |
| :------ | :---------- | :--------------------------------------------------------------------------------------------- |
| 8437    | 不灭之握    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/GraspOfTheUndying/GraspOfTheUndying.png    |
| 8439    | 余震        | /lol-game-data/assets/v1/perk-images/Styles/Resolve/VeteranAftershock/VeteranAftershock.png    |
| 8465    | 守护者      | /lol-game-data/assets/v1/perk-images/Styles/Resolve/Guardian/Guardian.png                      |


### 坚决：蛮力（符文1）

|  id     |   name      |                                     iconPath                                       |
| :------ | :---------- | :--------------------------------------------------------------------------------- |
| 8446    | 爆破        | /lol-game-data/assets/v1/perk-images/Styles/Resolve/Demolish/Demolish.png          |
| 8463    | 生命源泉    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/FontOfLife/FontOfLife.png      |
| 8401    | 护盾猛击    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/MirrorShell/MirrorShell.png    |

### 坚决：抵抗（符文2）

|  id     |   name      |                                      iconPath                                        |
| :------ | :---------- | :----------------------------------------------------------------------------------- |
| 8429    | 调节        | /lol-game-data/assets/v1/perk-images/Styles/Resolve/Conditioning/Conditioning.png    |
| 8444    | 复苏之风    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/SecondWind/SecondWind.png        |
| 8473    | 骸骨镀层    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/BonePlating/BonePlating.png      |


### 坚决：生机（符文3）

|  id     |   name      |                                     iconPath                                       |
| :------ | :---------- | :--------------------------------------------------------------------------------- |
| 8453    | 复苏        | /lol-game-data/assets/v1/perk-images/Styles/Resolve/Revitalize/Revitalize.png      |
| 8451    | 过度生长    | /lol-game-data/assets/v1/perk-images/Styles/Resolve/Overgrowth/Overgrowth.png      |
| 8242    | 坚定        | /lol-game-data/assets/v1/perk-images/Styles/Sorcery/Unflinching/Unflinching.png    |


<br><br>

## 启迪

### 启迪：基石

|  id     |     name        |                                             iconPath                                               |
| :------ | :-------------- | :------------------------------------------------------------------------------------------------- |
| 8351    | 冰川增幅        | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/GlacialAugment/GlacialAugment.png          |
| 8358    | 原型：全能石    | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/MasterKey/MasterKey.png                    |
| 8360    | 启封的秘籍      | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/UnsealedSpellbook/UnsealedSpellbook.png    |

### 启迪：巧具（符文1）

|  id     |        name           |                                                iconPath                                                  |
| :------ | :-------------------- | :------------------------------------------------------------------------------------------------------- |
| 8306    | 海克斯科技闪现罗网    | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/HextechFlashtraption/HextechFlashtraption.png    |
| 8304    | 神奇之鞋              | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/MagicalFootwear/MagicalFootwear.png              |
| 8313    | 完美时机              | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/PerfectTiming/PerfectTiming.png                  |


### 启迪：未来（符文2）

|  id     |    name       |                                                iconPath                                                  |
| :------ | :------------ | :------------------------------------------------------------------------------------------------------- |
| 8321    | 未来市场      | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/FuturesMarket/FuturesMarket.png                  |
| 8316    | 小兵去质器    | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/MinionDematerializer/MinionDematerializer.png    |
| 8345    | 饼干配送      | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/BiscuitDelivery/BiscuitDelivery.png              |

### 启迪：超然（符文3）

|  id     |     name        |                                          iconPath                                            |
| :------ | :-------------- | :------------------------------------------------------------------------------------------- |
| 8347    | 星界洞悉        | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/CosmicInsight/CosmicInsight.png      |
| 8410    | 行近速率        | /lol-game-data/assets/v1/perk-images/Styles/Resolve/ApproachVelocity/ApproachVelocity.png    |
| 8352    | 时间扭曲补药    | /lol-game-data/assets/v1/perk-images/Styles/Inspiration/TimeWarpTonic/TimeWarpTonic.png      |



<br><br>

## 属性

### 进攻

|  id     |     name       |                                   iconPath                                     |
| :------ | :------------- | :----------------------------------------------------------------------------- |
| 5008    | Adaptive       | /lol-game-data/assets/v1/perk-images/StatMods/StatModsAdaptiveForceIcon.png    |
| 5005    | AttackSpeed    | /lol-game-data/assets/v1/perk-images/StatMods/StatModsAttackSpeedIcon.png      |
| 5007    | CDRScaling     | /lol-game-data/assets/v1/perk-images/StatMods/StatModsCDRScalingIcon.png       |

### 灵活

|  id     |   name      |                                   iconPath                                     |
| :------ | :---------- | :----------------------------------------------------------------------------- |
| 5008    | Adaptive    | /lol-game-data/assets/v1/perk-images/StatMods/StatModsAdaptiveForceIcon.png    |
| 5002    | Armor       | /lol-game-data/assets/v1/perk-images/StatMods/StatModsArmorIcon.png            |
| 5003    | MagicRes    | /lol-game-data/assets/v1/perk-images/StatMods/StatModsMagicResIcon.png         |
|         |             |                                                                                |


### 防御

|  id     |      name        |                                   iconPath                                     |
| :------ | :--------------- | :----------------------------------------------------------------------------- |
| 5001    | HealthScaling    | /lol-game-data/assets/v1/perk-images/StatMods/StatModsHealthScalingIcon.png    |
| 5002    | Armor            | /lol-game-data/assets/v1/perk-images/StatMods/StatModsArmorIcon.png            |
| 5003    | MagicRes         | /lol-game-data/assets/v1/perk-images/StatMods/StatModsMagicResIcon.png         |


