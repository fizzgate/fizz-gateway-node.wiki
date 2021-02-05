# Fizz网关接入Nacos教程

## 前言

Fizz网关包含`fizz-manager-professional`、`fizz-gateway`两个服务，通过修改配置文件即可接入Nacos，以下介绍Fizz网关接入Nacos的步骤。

## fizz-manager-professional使用Nacos注册中心

修改`application-prod.yml`配置文件，启用Nacos注册中心，Nacos配置如下：

	nacos:
	  discovery:
		# if use Nacos discovery set this flag to true
		enabled: true # 设置为true启用Nacos注册中心
		# need replace
		server-addr: 127.0.0.1:8848 # 设置Nacos服务的IP地址以及端口
		# need replace
		namespace: public # 设置服务使用的命名空间
		register:
		  group-name: fizz-gateway
	
配置完成后启用`fizz-manager-professional`服务，启动完成后可在Nacos控制台 -> 服务管理 -> 服务列表 功能下看到后台服务，如下图所示:

![nacos-enabled-fizz-manager-nacos-console-show](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-nacos-console-show.png)

## fizz-gateway使用Nacos注册中心

修改`application.yml`配置文件，启用Nacos注册中心，Nacos配置如下：
	
	nacos:
	  config:
		# if use Nacos config set this flag to true
		enabled: false
		# need replace
		server-addr: 127.0.0.1:8848
		auto-refresh: true
		group: fizz-gateway
		data-id: application
		type: PROPERTIES
		# need replace
		namespace: public
	  discovery:
		# if use Nacos discovery set this flag to true
		enabled: true # 设置为true启用Nacos注册中心
		# need replace
		server-addr: 127.0.0.1:8848 # 设置Nacos服务的IP地址以及端口
		# need replace
		namespace: public # 设置服务使用的命名空间
		auto-register: true
		register:
		  group-name: fizz-gateway
	
配置完成后启用`fizz-gateway`服务，启动完成后可在Nacos控制台 -> 服务管理 -> 服务列表 功能下看到网关服务，如下图所示:

![nacos-enabled-gateway-nacos-console-show](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-gateway-nacos-console-show.png)	


## fizz-gateway使用Nacos配置中心

首先在Nacos控制台 -> 配置管理 -> 配置列表 功能下创建配置信息，如下图所示:

![nacos-enabled-gateway-nacos-console-show1](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-gateway-nacos-console-show1.png)

加入配置信息，如下图所示：

![nacos-enabled-gateway-nacos-console-show2](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-gateway-nacos-console-show2.png)

修改`application.yml`配置文件，启用Nacos配置中心，Nacos配置如下：
	
	nacos:
	  config:
		# if use Nacos config set this flag to true
		enabled: true # 设置为true启用Nacos配置中心
		# need replace
		server-addr: 127.0.0.1:8848 # 设置Nacos服务的IP地址以及端口
		auto-refresh: true
		group: fizz-gateway
		data-id: application
		type: PROPERTIES
		# need replace
		namespace: public # 设置服务使用的命名空间
	  discovery:
		# if use Nacos discovery set this flag to true
		enabled: true
		# need replace
		server-addr: 127.0.0.1:8848
		# need replace
		namespace: public
		auto-register: true
		register:
		  group-name: fizz-gateway  
		  
配置完成后启用`fizz-gateway`服务，确认服务从Nacos获取到了配置信息。

## 业务服务调用示例

现在我们将一个测试服务`naco-demo`注册到Nacos配置中心中，如下图所示：

![nacos-enabled-gateway-nacos-console-show3](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-gateway-nacos-console-show3.png)

`naco-demo`提供了一个测试接口，接口实现如下：

```
	package com.bestwehotel.fizz.demo.controller;

	import org.springframework.web.bind.annotation.GetMapping;
	import org.springframework.web.bind.annotation.RequestParam;
	import org.springframework.web.bind.annotation.RestController;

	/**
	 * demo controller
	 *
	 * @author zhongjie
	 */
	@RestController
	public class DemoController {
		@GetMapping("/echo")
		public Result echo(@RequestParam("msg") String msg) {
			Result result = new Result();
			result.setMsg(msg);
			return result;
		}

		static class Result {
			private Integer code = 0;
			private String msg;

			public Integer getCode() {
				return code;
			}

			public void setCode(Integer code) {
				this.code = code;
			}

			public String getMsg() {
				return msg;
			}

			public void setMsg(String msg) {
				this.msg = msg;
			}
		}
	}

```

### 使用聚合接口调用业务服务

在管理后台 -> 服务编排 -> 接口列表 功能下新增一个聚合接口，通过以下配置请求我们的测试接口：

![nacos-enabled-fizz-manager-aggr-show](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-aggr-show.png)

![nacos-enabled-fizz-manager-aggr-show1](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-aggr-show1.png)

配置完成可进入测试页面测试，如下图所示:

![nacos-enabled-fizz-manager-aggr-show2](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-aggr-show2.png)

测试成功，网关已调用了`naco-demo`的`/echo`并获得了响应。

### 使用路由转发请求到业务服务

在管理后台 -> 网关管理 -> 路由管理 功能下新增一个路由规则，通过以下配置将请求转发到我们的测试接口：

![nacos-enabled-fizz-manager-route-show](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-route-show.png)

![nacos-enabled-fizz-manager-route-show1](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-route-show1.png)

路由配置完成后，调用网关，获得接口响应，如下图所示：

![nacos-enabled-fizz-manager-route-show1](https://raw.githubusercontent.com/wiki/wehotel/fizz-gateway-community/img/nacos-enabled-fizz-manager-route-show2.png)

测试成功，网关已将请求转发到`naco-demo`服务并获得了响应。

## 结束

通过以上配置即可实现Fizz网关的Nacos接入。	