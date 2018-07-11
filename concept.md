# Basic Concept

Nano is an  Infrastructure as a Service (IaaS) cloud platform for virtual host instances and virtual network creation and management based on x86 servers. 

Whether it is a single-node server of All in One or a large cluster of tens of thousands of nodes, is easily converted to a unified management platform with Nano installed.

## Resource Model

![Resource Model](https://github.com/project-nano/releases/blob/master/wiki/media/resource_model.png)

Nano manages one or more physical servers and allocates and creates cloud instances on demand based on the resource quotas they have. It provides the same functions and management capabilities as traditional physical servers and is responsible for reclaiming idle resources.

The cloud host is also called the computing instance, which is the primary object used in Nano. Each instance corresponds to a virtual machine running on physical servers.

The resource node (Compute Cell) is the smallest physical unit in Nano and is also the container running the virtual machine. 

Each physical server corresponds to a Compute Cell. 

The physical server with cell module installed recognized as a resource node. All its resources used for allocating cloud host instances.

The computing pool is a logical management unit in Nano and the most important unit. 

A computing pool usually contains multiple resource nodes. When creating a new instance, you must specify the target computing pool. 

When new creating request received, it will select the appropriate node base on the real-time load and resource quota of all nodes in the current pool.

An instance can migrate to other nodes in the same pool. 

If the high-availability mode is enabled, the fault instances will automatically resume at other nodes in the same pool when some nodes lost.

A new resource node must add to a computing resource pool before allocating instances. A resource node can only belong to one computing pool to ensure isolation of resources. 

All instance in a resource pool has the same storage and network characteristics. 
For example, the instances in resource pool A using local storage, and the instances in resource pool B using the shared port pool for external network mapping. 

This design simplifies the management of the business model. 

For example, you can create a pool A using local storage bundle with shared ports for regular customers, and create another pool B using a shared storage plus exclusive IP for the VIP.

When you specify different resource pools for creation, you can easily build cloud host instances with completely different service capabilities, and effectively guarantee their respective service quality.

You can easily satisfy different user requests by specifying a target pool when creating instances.

_Nano平台创建后会自带一个默认计算资源池"**default**"，在使用该资源池创建云主机实例之前，请记得先添加一个可用的资源节点。_

可用区域(Available Zone)通常对应一个物理IDC机房或者一个独立的Nano平台，一个区域可以拥有多个计算资源池。在部分情况下，Nano平台只需要一个默认域即可工作，如果需要搭建多地多中心集群，则需要配置为多区域协作。


## 平台模块

![平台模块](https://github.com/project-nano/releases/blob/master/wiki/media/nano_modules.png)

Nano包含多个模块，目前版本(v 0.1)包含三个模块：

**Core**：核心主控模块，负责管理集群资源、云主机分配调度、对前端提供REST接口，同时目前版本还内嵌镜像服务(后续可能单独剥离)，提供光盘镜像和磁盘镜像的管理功能。

**Cell**：安装在每个需要加入资源池的物理服务器上，负责向Core汇报目前资源用量和云主机运行情况，同时根据Core指令进行云主机的创建和管理。

**FrontEnd**：基于Core的API接口，通过Web端管理Nano平台的服务模块，用户也可以根据自己需求定义和调整前端页面。s

每个模块是一个可以独立起停的进程，各模块可以全部运行在同一个服务器，也可以分布在多台服务器上协同工作，但是同一个模块在一个服务器上只能有一个运行的实例。

## 云主机与镜像

![云主机与镜像](https://github.com/project-nano/releases/blob/master/wiki/media/images_overview.png)

云主机除了平台提供的虚拟物理资源，还需要有内部的操作系统才能正常工作。Nano目前提供了光盘镜像和磁盘镜像两种镜像资源，方便管理员构建快速易用的云平台。

光盘镜像（Media Image）是指管理员将ISO文件上传到云平台镜像服务器，然后在云主机实例启动时加载，类似物理服务器从光驱开机引导一样，主要用于在空白云主机上安装新系统，准备云主机模板。

磁盘镜像（Disk Image）则是基于已经安装完操作系统，并且配置好预装软件的云主机实例，当云主机磁盘制作成镜像存储在镜像服务器上；当后续需要快速创建相同操作系统的云主机时，直接将磁盘镜像克隆到新的云主机，这样新的主机实例直接拥有跟模板相同的操作系统，达到开机可用的效果。比如我们可以首先在一个空白云主机上安装好Windows操作系统，并且预装好办公软件，通过这个云主机构建一个办公云主机的模板；当用户需要申请办公云主机时，直接从该镜像克隆即可，新建好的云主机直接开机就可使用Windows及内置的办公软件。

与云主机实例必须属于某个资源池不同，镜像服务可以对当前区域内的所有资源池都有效，意味着可以从任意资源池的云主机构建镜像，同时也可以把镜像加载或者克隆到任意资源池的指定云主机。