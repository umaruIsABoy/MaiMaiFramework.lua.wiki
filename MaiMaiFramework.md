## MonsterType

```lua
MonsterType={
    A101AR=1477,
    RUNNER0=247,
    NORMAL3=202,
    NORMAL5=204,
    RUNNER4=209,
    NONE=0,
    HEAVY1=244,
    A104RL=1478,
    RUNNER=5210,
    NORMAL0=246,
    RUNNER2=207,
    NORMAL6=205,
    HEAVY2=245,
    RUNNER1=206,
    PUMPKIN_HEAD=1286,
    PUMPKIN=1285,
    RUNNER3=208,
    NORMAL1=200,
    NORMAL2=201,
    GHOST=1284,
    NORMAL4=203,
    RUNNER6=211,
    ALIEN_BEAST=1289,				--异形斗兽
    SOLDIER=688,				--黄巾士兵
    GENERAL=689,				--黄巾将领
    SNOWMAN=763,				--圣诞雪人
    MUSHROOM_KING=248,				--蘑菇王
    ORANGE_MUSHROOM=249,			--橙色蘑菇
    RED_MUSHROOM=250,				--红刺蘑菇王
    WATER_KING=251,				--水灵王
    GREEN_WATER=687,				--绿水灵
    RED_ROBOT=940,				--斗魂红色机
    BLUE_ROBOT=941,				--斗魂蓝色机
    GREEN_FANS=1097,				--绿衣狂热球迷
    RED_FANS=1098,				--红衣狂热球迷
    THROWING_ZOMBIES=1520,			--投掷僵尸
    EXPLODING_ZOMBIES=1521,			--自爆僵尸
    BATTERY=1509,				--生化炮塔
    DEAD_KING=1650,				--异域尸王
    DEAD_MAN1=1651,				--异域男僵尸1
    DEAD_MAN2=1652,				--异域男僵尸2
    DEAD_WOMAN=1653,				--异域女僵尸
}
```
## GameTools
### InZone
### Create
#### EntityBlock
```lua
--临时创建一个装置方块
--pos  {x,y,z}
--返回  Game.EntityBlock
Framework.GameTools.Create.EntityBlock=function(pos)
    local box
    box=Game.EntityBlock.Create(pos)
    return box
end
```