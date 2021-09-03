# Framework
## Framework.MonsterType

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
## Framework.GameTools
### Framework.GameTools.InZone
```lua
--描述：玩家是否在一个区域内
--参数
--pos1:{x,y,z}或Vector3
--pos2:{x,y,z}或Vector3
--playerPos：{x,y,z}或Vector3
function Framework.GameTools.InZone(pos1,pos2,playerPos)
```
### Framework.GameTools.Create
#### Framework.GameTools.Create.EntityBlock(pos)
```lua
--临时创建一个装置方块
--参数
--pos：{x,y,z}或Vector3
--返回  Game.EntityBlock
Framework.GameTools.Create.EntityBlock(pos)
```
## Framework.CommonTools
### Framework.CommonTools.Create
#### Framework.CommonTools.Create.Sync
```lua
--同时在Game和UI中创建一个同步变量
--参数
--name：string
--无返回  
Framework.CommonTools.Create.Sync(name)
```
**例子：**
```lua
--创建同步变量
Framework.CommonTools.Create.Sync(ExampleSync)
if Game then
    ExampleSync.value=1
end

if UI then
   --当Game中ExampleSync.value发生改变时调用
   function ExampleSync:OnSync()
       print(self.value)  --输出1
   end
end
```
#### Framework.CommonTools.Create.PlayerSync
```lua
--同时在Game和UI中创建一个同步变量，但是是与某个玩家绑定的
--参数
--name：string
--playerIndex:int
--无返回  
Framework.CommonTools.Create.PlayerSync(name,playerIndex)
```
**例子：**
```lua
--创建同步变量
Framework.CommonTools.Create.PlayerSync(ExampleSync,1)
if Game then
    --只能对ExampleSync[1]操作，如果调用ExampleSync[2]会报错
    ExampleSync[1].value=2
end

if UI then
   --当Game中ExampleSync.value发生改变并且该玩家是1号玩家时调用
   function ExampleSync:OnSync()
       print(self.value)  --输出2
   end
end
```
#### Framework.CommonTools.Create.AllPlayerSync
```lua
--同时为每一个玩家在Game和UI中创建同步变量
--参数
--name：string
--无返回  
Framework.CommonTools.Create.AllPlayerSync(name)
```
**例子：**
```lua
--创建同步变量
Framework.CommonTools.Create.AllPlayerSync(ExampleSync)
if Game then
    --可以对ExampleSync[1]~ExampleSync[24]进行操作，对应1~24号玩家
    ExampleSync[3].value=2
end

if UI then
   --当Game中ExampleSync.value发生改变并且该玩家是3号玩家时调用
   function ExampleSync:OnSync()
       print(self.value)  --输出2
   end
end
```
