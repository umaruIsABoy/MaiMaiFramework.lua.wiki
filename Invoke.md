```lua
--描述：延迟t秒执行方法
--参数
--f function
--t num
--最多能够传入7个参数
Invoke(f,t,...)
```lua

**示例**
```lua
if Game then
    function GameAdd(a,b)
        print(a+b)
    end
    Invoke(GameAdd,5,1,2)
end
if UI then
    function UIPrint(a,b,c)
        print(a..b..c)
    end
    Invoke(UIPrint,4,"延迟","4秒","执行")
end
```