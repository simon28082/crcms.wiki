## 简介
当构建 API 时，你往往需要一个转换层来联结你的 Eloquent 模型和实际返回给用户的 JSON 响应。Laravel 的资源类能够让你以更直观简便的方式将模型和模型集合转化成 JSON。

## 说明
我们基于Laravel原的有资源属性和集合进行了二次封装和加强，更便捷的解决了资源间的相互调用问题。
所有Resouce继承自
```
CrCms\Foundation\App\Http\Resources\Resource;
CrCms\Foundation\App\Http\Resources\ResourceCollection;
```

## 基础示例

请参考Laravel官方文档

## only,except扩展

```
use CrCms\Foundation\App\Http\Resources\Resource;

class MerchantResource extends Resource
{
    /**
     * @var array 
     */
    protected $fields = ['name'];
    
    /**
     * @var array 
     */
    protected $type = 'except';

    /**
     * @param \Illuminate\Http\Request $request
     * @return array
     */
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'mobile' => $this->mobile,
        ];
    }
}

//调用示例

class MerchantController extends Controller
{
    /**
     * @param DataProviderContract $provider
     * @return \Illuminate\Http\JsonResponse
     */
    public function index(DataProviderContract $provider): JsonResponse
    {
        return $this->response->paginator(
            $this->app->make(ListHandler::class)->handle($provider),
            MerchantResource::class, ['name']
        ); 
        //or
        return (new MerchantResource(
            $this->app->make(ListHandler::class)->handle($provider)
        ))->expect(['name'])
    }
}
```

## Includes调用


```php

```
