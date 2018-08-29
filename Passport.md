## 简述
`S:Server`
`C1:client1`
`C2:client2`

## 全局必要参数
`app_key`,`token`

## 示例
C1请求

登录：https://passport.crcms.local/api/v1/login?_redirect=https://crcms.local/home&app_key=key

## 中间件
passport.auth: 验证是否登录

passport.user:UserModel: 自动登录当前用户
`UserModel implements Illuminate\Contracts\Auth\Authenticatable,CrCms\Foundation\Sso\Client\Contracts\PassportUserContract`



