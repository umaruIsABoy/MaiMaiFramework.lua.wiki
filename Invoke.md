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