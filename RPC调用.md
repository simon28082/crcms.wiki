# 远程调用的统一客户端

## 使用方法

### 加载引入

```
composer require crcms/microservice-client
```

### 常用配置

```
[
    /*
    |--------------------------------------------------------------------------
    | Default connection name
    |--------------------------------------------------------------------------
    |
    */

    'connection' => env('SERVICE_CONNECTION', 'swarm'),

    /*
    |--------------------------------------------------------------------------
    | Default client driver
    |--------------------------------------------------------------------------
    |
    */

    'client' => env('SERVICE_CLIENT', 'restful'),

    /*
    |--------------------------------------------------------------------------
    | Service Connections
    |--------------------------------------------------------------------------
    |
    | The default remote discovery of available services will be cached for efficiency
    | *.discover.driver client.php|client/config.php connections
    |
    */

    'connections' => [
        'consul' => [
            'discover' => [
                'driver' => 'http',
                'host' => env('SERVICE_DISCOVER_HOST', '127.0.0.1'),
                'port' => env('SERVICE_DISCOVER_PORT', 8500),
                'uri' => 'agent/services',
            ],
        ],

        'local' => [
            'discover' => [
                'path' => env('SERVICE_DISCOVER_PATH', storage_path('micorservice-discover.json'))
            ],
        ],

        'swarm' => [
            'discover' => [
                'driver' => 'http',
                'host' => env('SERVICE_DISCOVER_HOST', '127.0.0.1'),
                'port' => env('SERVICE_DISCOVER_PORT', 2375),
            ],
        ]
    ],

    /*
    |--------------------------------------------------------------------------
    | Service default port
    |--------------------------------------------------------------------------
    |
    */

    'default_port' => env('SERVICE_DEFAULT_PORT', 28080),

    /*
    |--------------------------------------------------------------------------
    | Service request options
    |--------------------------------------------------------------------------
    |
    | Additional options for each service initiation request, such as timeout, SSL encryption certificate verification, etc.
    |
    */

    'service_options' => [
        /* example */
        /*'server' => [
            'timeout' => 1,
            'verify' => resource_path('ssl/cacert.pem'),
        ]*/
    ],

    /*
    |--------------------------------------------------------------------------
    | Service request client
    |--------------------------------------------------------------------------
    |
    | clients.*.driver client.php|client/config.php connections
    | clients.*.options client.php|client/config.php connections.*.settings
    |
    */

    'clients' => [
        'restful' => [
            'name' => 'restful',
            'driver' => 'http',
            'options' => [
                'timeout' => 1,
                //'verify' => resource_path('ssl/cacert.pem'),
            ],
        ]
    ],

    /*
    |--------------------------------------------------------------------------
    | Service discovery refresh time(Minute)
    |--------------------------------------------------------------------------
    |
    | The default remote discovery of available services will be cached for efficiency
    |
    */

    'discover_refresh_time' => env('SERVICE_DISCOVER_REFRESH_TIME', 5),

    /*
    |--------------------------------------------------------------------------
    | Whether to enable microservice data encryption and decryption
    |--------------------------------------------------------------------------
    |
    */

    'encryption' => env('SERVICE_ENCRYPTION', env('APP_ENCRYPTION', true)),

    /*
    |--------------------------------------------------------------------------
    | Services selector
    |--------------------------------------------------------------------------
    |
    | Different selectors can be selected to select connections for multiple services in service discovery
    | RandSelector: Randomly select an available selector
    | RingSelector: A ring selector to ensure scheduling equalization
    | ResidentSelector: Always use the same available selector
    */

    'selector' => \CrCms\Microservice\Client\Selectors\RandSelector::class,

    /*
    |--------------------------------------------------------------------------
    | Services call events
    |--------------------------------------------------------------------------
    | The escalation event listener of the service execution result.
    | Must implement the CrCms\Microservice\Client\Contracts\CallEventContract interface
    */

    'events' => [

    ]
];

```

### 调用方法

```
use CrCms\Microservice\Client\Facades\Service;

$result = Service::call('testing', 'user.store', $data); //或者
$result = Service::call('testing.user.store', $data);

//获取状态码
$service = Service::getFacadeRoot();
$result = $service::call('testing.user.store', $data);
$statusCode = $service::getStatusCode();
dump($statusCode);

//判断是否执行正确
$status = $service::status();
dump($status);
```

### 返回值的处理

如果服务端返回值为非null的，则会返回`ServiceData`处理对象
`ServiceData`的常用调用方法：
```
$serviceData->data('key.x.x.x');//支持点语法，或者
$serviceData->key
```


### Service可用方法
```
Service::call(string $service, $uri = '', array $params = []): null|ServiceData
Service::status(): bool
Service::getContent(): mixed
Service::getStatusCode(): int
Service::driver(?string $driver = null): Service
Service::connection(?string $name = null): Service
```

### 异常的处理
```
ServiceException
```

### 加密解密
数据加密是基于Laravel的Encrypt模块开发，所以要求
客户端和服务端必须有相同的`key`和`cipher`，存储在`config/app.php`，同时设置相同的
`APP_ENCRYPTION`，否则数据则会导致不对称，无法加解密。

### 支持的类型
- Http 

### 后期增加
- Tcp
- WebSocket
