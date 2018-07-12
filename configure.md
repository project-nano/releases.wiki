# Install and Configure

Nano offers a variety of ways to install and configure platform modules:

* **Installer**: **_The preferred method_**. The integrated installation package, including module binary and dependent RPM packages, an interactive installation based on the character interface. Primarily use on a clean system, the installer will automatically complete most of the installation and configuration work, it also provides suggestions for optional parameters, helping users quickly build a new platform.

* **Module auto configuration**: Download and deploy the module binary executable directly. When the module is started for the first time, the module will prompt the user to configure the initial parameters. The module will automatically select the appropriate configuration and prompt the user interactively. The module needs to be configured separately, and it needs to ensure that each dependent component has been properly installed and configured, which is more suitable for experienced users to adjust the installed environment.

* **Auto configure by module**: Directly download and deploy the binary executable. When the module first time starts, it will prompt to initiate the parameters and choose the proper configuration in most cases. This method has to configure modules separately, require that each component properly installed and setup, only for experienced users.

* **Modify configuration file**: Each module has own configuration file, can directly be modified, only recommended for experts. **After modified configuration, you need to restart the module to take effect. **

System Requirements(v 0.1)

* Virtualization enabled X86 servers, or nested virtualization enabled virtual machines

* 2 cores/4 GB memory/50 GB disk/1 network interface

* CentOS 7.5(1804) Minimal

* Operation system installed with network ready


## Using Installer

Before beginning the installation, please read [[concept]] and [[communicate]] first, and design the module distribution and networking. For the first-time trial, you can choose to install all modules on the same server for testing and experience.

The Nano installer is available at [here](https://github.com/project-nano/releases/releases)

Execute the following commands on the server to be installed, download, extract the installation package and start the installation.

```
$wget https://github.com/project-nano/releases/releases/download/v0.1/nano_installer_0.1.tar.gz
$tar zxfv nano_installer_0.1.tar.gz
$cd nano_installer_0.1
$./installer
```

After the installer starts, enter the index to select modules you want to install on the current server. Common components will install first, then the chosen modules.

### Common Components

The installation of common components asks for the following information, press Enter to accept the default parameters is OK in most case.

1. **Name of system user manages Nano**. The installer assigns the permissions of all installed Nano modules and related components to this user, who starts the Nano modules and services. The default user is root, or modify to their needs.

2. **Nano installation path**. The default is "/opt/nano"

3. **Communication Domain Settings**. Configure the communication domain name, multicast address, and port of the currently Nanocluster, the default configuration recommended. See [[communicate]] for more details.

After parameters confirmed, the installer begins processing the following phases:

* **Digital Root Certificate of the Nano platform**. Use for HTTPS transmission between modules. The installation package comes with a CA certificate in the "cert" directory. The installer will regenerate a new one if omitted.

* **Firewalld port**. Nano will automatically open ports of Firewall according to the services installed.

* **IP forward**. The Nano will enable the IP forward option for forwarding packets to the cloud instance.

### Core Module Installation

This phase will ask for the following parameters:

1. **Listening Address**. Determine the IP address of the Core service to listen, and use this to determine the network segment where the entire cluster works. When only one network interface available, the Installer will automatically choose it and prompt the user, all you need is pressing Enter to accept. If multiple network interfaces available, the Installer will list the optional addresses, and let the user choose.

2. **API Port**. Determine the listening port that the Core module provides for REST API services. The default port is TCP 5850. The API interface uses the listening address of the Core. For example, if the listening address of the core is 172.16.8.6 and the API port is 5850, the actual API is served at 172.16.8.6:5850.

The Core using domain configurations defined in the previous step. This stage will also generate a self-signed TLS certificate in the module path for the image server.

### FrontEnd Module Installation

FrontEnd模块是一个对外展示和提供Web界面的模块，根据前端用户请求调用后端Core提供的REST API，所以只需要配置自己的服务地址和请求后端的REST API地址即可。需要确认的参数如下：

1. **Web监听地址(Listen Address)**。用户访问Web界面所需要输入的ip地址，同样会由Installer智能选择监听地址推荐给用户。

2. **Web监听端口(Listen Port)**。用户访问Web界面所需要输入的端口号，默认5870。

3. **后端服务地址(Service Address)**。FrontEnd需要调用的Core RESTful API地址，如果前面步骤已经选择了Core模块的监听地址，Installer会直接使用已选择地址，否则会要求用户确认。

4. **后端服务端口(Service Port)**。Core RESTful API的监听端口，默认5850。

The FrontEnd is a module that provides a web GUI for platform management, call backend API when a user requests. 
Only addresses of own service and the back-end API should configure.

1. **Web Listening Address (Listen Address)**. The IP address that the user input in the browser to access the web portal.
The installer will suggest the proper address for you.

2. **Web Listening Port (Listen Port)**. The port number needs to access the web portal. The default is TCP 5870.

3. **Backend Service Address**. The API address that the web needs to call. If the listening address of the Core module selected in the previous step, the Installer will directly use the selected address, otherwise will prompt to input.

4. **Backend Service Port**. The listening port of the API service, the default is TCP 5850.

### Cell模块安装

Installer安装Cell模块时，首先尝试安装自带的依赖RPM包，如果本地安装包失败，则会尝试通过yum网络安装。

Cell承载云主机实例，对于直连模式的云主机，在宿主机上需要配置桥接网络。依赖包安装完成后，Installer会检查是否已经配置好桥接网络_**br0**_。如果已经配置，则跳过桥接网络配置。如果尚未配置，Installer会检查目前可用网络设备清单，如果只有一个网卡，则直接作为桥接对象，如果存在多个网络设备，Installer会要求用户指定其中一个网络设备设置默认网桥。

Installer自动构建网桥前会提示用户输入"yes"进行最终确认，否则会终止安装。

网桥配置成功后，Installer会根据前述通讯域生成配置信息并配置好Polkit权限，由于Cell服务是自动发现并加入集群，无需为Cell设置任何地址信息。

## 启动服务

所有模块安装好之后，需要至少启动一个FrontEnd、一个Core和一个Cell服务平台才能正常工作，_**请牢记正常启动顺序应当首先启动Core模块**_。

Nano模块统一使用 "<模块名> start"方式在命令行启动，此外还支持stop指令停止服务，status指令检查运行状态和halt指令强制终止服务。

假设Nano使用默认路径/opt/nano安装

```
$cd /opt/nano/core
$./core start
$cd ../cell
$./cell start
$ cd ../frontend
$./frontend start
```

模块如果启动成功会在当前console输出成功信息，如果失败也有错误提示，同时模块还会在当前运行路径下生成log日志文件路径，用于问题排查。

当所有模块都成功启动之后，打开浏览器输入前面设置的FrontEnd提供的Web页面地址（启动成功的Console信息也有提示），比如172.16.8.6:5870，就可以开始使用Web进行云平台管理了。

## 初始化云平台

在浏览器中打开Nano管理门户，初始化计算资源池并创建你的第一个云主机实例。

1. "compute pool" => "add cell", 从列表中选择未加入资源池的资源节点(Cell)，添加成功并返回资源池。

2. "compute pool" => "cells", 确保有Cell节点处于在线状态。

3. "compute pool" => "create instance", 设置云主机实例参数并进行创建。

4. "compute pool" => "instances", 启动实例，并通过集成Web管理终端对云主机进行监控。

当成功创建你的第一个空白云主机之后，你可以上传一个ISO文件，为你的云主机安装操作系统；或者开始通过磁盘镜像构建你的云主机模板，为批量克隆云主机做准备；或者添加新的物理节点，扩展你的可用资源。通过Web门户，你可以完成全部的平台管理工作。

上述流程可以参考 视频 [三分钟搭建你的私有云](https://www.nanos.cloud/zh-cn/demo.html) 的全流程演示

## 手动安装

对于有经验的用户，也可以选择直接把模块二进制文件安装到指定位置，并直接配置模块参数以获得更高的灵活性。

每个模块独立的参数配置详见： [[Core安装与配置]] | [[Cell安装与配置]] | [[FrontEnd安装与配置]]
