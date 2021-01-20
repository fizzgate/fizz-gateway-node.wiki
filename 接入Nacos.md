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

## 结束

通过以上配置即可实现Fizz网关的Nacos接入。	