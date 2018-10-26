## 简介
Service模式在小型单应用下会非常棒，但随意应用不断加大，Service之间的相互调用就会越来越多，相对的冗余就会越来越多。

所以我们使用Handler+Task模式来分离庞大的Service服务，使用系统代码可用度增加，冗余和重复代码减少。

## 说明：
- Task也是属于业务逻辑的一部分，非工具类的脚手架
- 一个Task只是承载一个单一并且是可复用的业务逻辑

## 调用与被调用
- 可调用Repository,Model
- **只能**被Handler,Job,Event,Listener调用
- **一定不可**被Controller,Model调用

## 示例

------

```
class Handler
{
    public function handle(DataProviderContract $provider)
    {
        $task = $this->app->make(TestTask::class);
        $task->handle(1,2,3)
    }

}
```