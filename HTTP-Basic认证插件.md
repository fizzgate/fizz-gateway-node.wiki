
# HTTP Basic Auth插件


## 插件说明

HTTP Basic Auth插件用于进行HTTP标准的基础认证

## 使用说明

当一个路由需要做HTTP Basic认证校验时，可在路由详情页面添加BasicAuth插件来校验。在使用前需要在 网关管理->插件管理 里配置访问的用户名和密码，自定义配置格式如下：


![](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/plugin_jwt.png)

```json
{"users":{"abc":"Abcd1234!","efg":"123456"}}
```
可配置多个账号，上面配置了2个账号密码：

- 用户一：abc为用户名，Abcd1234!为密码
- 用户二：efg为用户名，123456为密码

当访问路由对应的接口时，如果没有Authorization请求头时校验会不通过，返回403HTTP状态码。 Authorization请求头格式： Authorization Basic xxx (xxx为Base64(用户名:密码)字符串)



