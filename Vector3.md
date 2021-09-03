# new
```lua
V3_1 = Vector3:new({ x = 1,y = 1,z = 1 })

V3_2 = Vector3:new({ x = 2,y = 2,z = 2 })

V3_3 = Vector3:new({ x = 3,y = 3,z = 3 })

print(V3_1 + V3_2 == V3_3) --true

print(V3_1.normalizied.x)  --0.57735

print((V3_2*2).x)           --4
```
# Distance
```lua
--描述：返回两个三维向量之间的距离
--参数
--fromVector3 Vectro3或{x,y,z}
--toVector3  Vectro3或{x,y,z}
--返回 number
Vector3.Distance(fromVector3, toVector3)
```