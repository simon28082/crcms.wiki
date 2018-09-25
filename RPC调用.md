# 远程调用的统一客户端

## 使用方法

### 加载引入

在`config/app.php`中增加
```
'providers' => [
    CrCms\Foundation\ConnectionPool\PoolServiceProvider::class,
    CrCms\Foundation\Client\ClientServiceProvider::class,
    CrCms\Foundation\Rpc\RpcServiceProvider::class,
]
```

### 增加配置

在`config/rpc.php`的`connections`中增加如下测试配置
```
'consul' => [
    /* 服务注册 */
    'register' => [
        'uri' => 'v1/agent/service/register',
        'id' => 's10',
        'name' => 'test_abc',
        'tags' => [],
        'enableTagOverride' => false,
        'service' => [
            'address' => 'localhost',
            'port' => '8099',
        ],
    ],
    /* 服务发现 */
    'discovery' => [
        'uri' => 'v1/catalog/service',
        'services' => ['user'],
    ],
    /* RPC交互驱动 */
    'driver' => [
        //使用rpc http驱动交互
        'name' => 'http',
        'headers' => [
            'User-Agent' => 'CRCMS-JSON-RPC PHP Client',
            'Content-Type' => 'application/json',
            'Accept' => 'application/json',
        ]
    ],
],
```

### 调用方法

```
$rpc = $this->app->make(Rpc::class);
$data = $rpc->call('user','/b/c',['x'=>1]);
dump($data) //object类型数据
dump($rpc->getData())//
dump($rpc->object) // 如果data参数有存在
//当前client获取
$rpc->getClient();
//获取http驱动状态码
$rpc->getClient()->getStatusCode();
```

### 支持的类型
- Http 

### 后期增加
- Tcp
- WebSocket
