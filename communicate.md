# Communication and networking

In the Nano, communication divide into external communication and internal communication.

External communication is the communication between the Nano cluster and the external module, usually using the fixed address and port. For example, the REST API interface provided by the FrontEnd call Core module is set to the TCP 5850 port by default.

Internal communication is the control and transmission between the internal modules of the Nanocluster, such as control messages between platform modules, and image transmission data between Cell and ImageServer. 

Most of the internal network communication addresses and ports of Nano dynamically allocate and automatically configure, adapting to the ever-changing network. No need to worry about anything when network change or module migrate, Nano will handle everything, swift and smartly.

see figure below:

![communication](https://github.com/project-nano/releases/blob/master/wiki/media/communicate_overview.png)

## Web front end and REST interface

The REST API is provided by the Core module with default listening port TCP 5850. The FrontEnd module base on the REST interface and provides a full web management GUI. The default web listening port is TCP 5870. Users can also customize their FrontEnd service on demand. 

These two ports are statically configured and will not change when the platform is running. Users can use any available ports they like. (the module must be restarted to take effect, see [[configure]])

See more details about API definition and FrontEnd customization here: [[customize]]

## Cluster discovery and module communication

### Communicate domain

The real network is so complicated and easy to change. Nano defines the Communicate Domain to implement an automated cluster networking.

Multiple Nano clusters are allowed in the same network environment. 

Each Nano cluster uses a separate communication domain. A communication domain defined by the domain name, multicast address plus port. 

Modules using the same communication domain can discover each other, automatically network.

The default communication domain for Nano cluster installation is as follows:

Domain Name: Nano

Multicast address: 224.0.0.226

Multicast port: 5599

Users can modify the default parameters during setup or module configuration to adapt to their environment or build multiple Nano clusters.

通讯域的发现和组网通过组播协议来实现。

当用户设置好组播地址和端口并启动模块后，模块会构建两个组播通道，Core模块作为桩(Stub)监听用户设置的通讯域地址，比如224.0.0.226:5599，其他模块（比如Cell）作为发信者(pinger)会在 组播地址:(_组播端口 - 1_) 上监听桩的组播响应，比如224.0.0.226:5598。

![domain discovery](https://github.com/project-nano/releases/blob/master/wiki/media/domain_discovery.png)

组建Nano集群时，**应当首先启动Core模块**，Core模块初次时会检查本地网络设备，选择一个有网络可用的网卡作为监听设备，在上面监听组播地址和模块通讯端口。如果Core模块所在服务器有多个已连接网络的网卡设备，Core模块会提示用户选择用来做内网通讯的网段作为自己的监听地址。比如一台物理服务器有两张网卡，一张使用ip 59.36.83.74连接公网，一张使用ip 172.16.6.3连接内部网络，请选择172.16.6.3作为监听地址。

Core成功启动之后，当使用相同通讯域的模块（比如Cell）启动时，会首先向组播的Stub通道发送查询报文，Core的监听到该查询报文后，会将Core的模块通讯地址应答给请求者；请求者在Pinger通道上监听到应答请求，获取到Core的通讯地址，然后在本服务器选择相同网段的网络设备启动通讯服务，并尝试连接Core模块开始工作。

### Communication between modules

Nano集群内部模块之间通讯使用基于UDP的可靠传输协议，为了保障集群可用性，减少人工配置故障，所有网络地址和端口都由模块自动选择、分配和组网，无需人工干预。Nano模块启动后，会在UDP 5600~5800端口范围内寻找可用端口，建立服务并且与其他模块通讯；模块启动时，Nano的基础框架会根据模块类别和所在服务器MAC地址，为模块分配一个形如Cell_000c29987ded的模块名，用于在系统中标识和区别；只要网络设备不发生变化，在同一台服务器上反复安装启动，都会保持同一个模块名称。


## Image Transportation

![Image Transportation](https://github.com/project-nano/releases/blob/master/wiki/media/image_transport.png)

为了保障数据安全，防护数据泄露和破坏，Nano内部镜像和云主机数据均采用HTTPS传输，默认情况下，Nano安装程序会生成自签名CA证书，并在每个涉及数据传输的服务器上将其设置为可信证书。同时镜像构建和克隆过程中，Nano还会使用数字签名检查最终文件一致性，防范网络故障或者传输异常导致的数据损毁。