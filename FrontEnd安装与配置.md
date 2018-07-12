# FrontEnd安装与配置

## 安装路径

FrondEnd模块的默认安装路径为/opt/nano/frontend

## 自动配置

当FrondEnd模块启动时，会检查是否存在配置文件，如果配置文件不存在，则会自动提示用户确认配置信息并进行创建

### 服务配置

需要确认参数：

* **Web监听地址(Listen Address)**。用户访问Web界面所需要输入的ip地址。如果所在服务器仅有一个ip地址，则Nano会自动选中该ip，否则会列出可选ip清单供用户选择。

* **Web监听端口(Listen Port)**。用户访问Web界面所需要输入的端口号，默认5870。

* **后端服务地址(Service Address)**。FrontEnd需要调用的Core RESTful API地址，默认是与当前监听地址相同。

* **后端服务端口(Service Port)**。Core RESTful API的监听端口，默认5850。

## 配置文件

配置文件均保存在模块的FrondEnd路径下，采用JSON格式保存

### 服务配置

配置文件名：frontend.cfg

参数：

* "**address**"：Web监听地址，ipv4格式字符串

* "**port**"：Web监听端口，整型

* "**service_host**"：REST API服务地址，ipv4格式字符串

* "**service_port**"：REST API服务端口，整型
