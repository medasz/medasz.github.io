---
title: VMware 恶意软件分析实验室搭建与验收记录
date: 2026-12-29
author: medasz
toc: "true"
tags:
categories: 安全
---
### 恶意软件下载网络拓扑图
![](/images/VMware-Network.png)
### 下载地址
**OPNsense 是一个基于 FreeBSD 的开源防火墙和软路由操作系统**
官方网站：[https://opnsense.org/](https://opnsense.org/?utm_source=chatgpt.com)
官方下载：[https://opnsense.org/download/](https://opnsense.org/download/?utm_source=chatgpt.com)
### 安装OPNsense
#### 1.创建OPNsense虚拟机
1. 创建虚拟机选择`典型`
2. 操作系统选择`其他`
3. 版本选择`FreeBSD`
4. 配置选择`4核4G`
5. 添加网络适配器，选择`LAN区段`，添加一个网段`样本下载区`
6. 添加网络适配器，选择`LAN区段`，添加一个网段`管理区`
7. 开启虚拟机
#### 2.给网口命名
1. 命名`WAN`的名字
2. 命名2个`LAN`的名字
3. 命名完3个网口之后，输入`y`继续
#### 3.安装操作系统
1. 默认登陆的用户名/密码：`installer`/`opnsense`
2. 选择`Stripe - No Redundancy`，无冗余，充分利用磁盘空间
3. 选择`Continue with default keymap`
4. `UFS`和`2FS`都看一下
5. 选择船创建虚拟机时候大小的磁盘
6. 最后选择`yes`进行安装
7. 安装完之后选择重启
8. 装好操作系统用户名/密码：`root`/`opnsense`
#### 4.设置`下载网络`接口地址
1. 选择接口序号
2. 设置静态地址，和网络掩码，其他都是`NO`

| **选择需要配置的接口**<br><br>Enter the number of the interface to configure:                   | 1              |
| -------------------------------------------------------------------------------------- | -------------- |
| **是否通过 DHCP 获取 IPv4 地址**<br><br>Configure IPv4 address LAN interface via DHCP?         | n              |
| **设置 LAN IP 地址**<br><br>Enter the new LAN IPv4 address:                                | 10.10.10.1     |
| **设置上游网关**<br><br>Enter the new LAN IPv4 upstream gateway:                             | 直接按 Enter      |
| **是否通过 DHCP6 获取 IPv6 地址**<br><br>Configure IPv6 address LAN interface via DHCP6?       | n              |
| **设置 IPv6 地址**<br><br>Enter the new LAN IPv6 address:                                  | 直接按 Enter      |
| **是否启用 DHCP 服务**<br><br>Do you want to enable the DHCP server on LAN?                  | y              |
| **DHCP 起始地址**<br><br>Enter the start address of the IPv4 client address range:         | 10.10.10.100   |
| **DHCP 结束地址**<br><br>Enter the end address of the IPv4 client address range:           | 10.10.10.199   |
| **是否将 Web 管理界面切换为 HTTP**<br><br>Do you want to revert to HTTP as the web GUI protocol? | n              |
| <br>Configure IPv6 address LAN interface via DHCP6? [y/N]                              | N              |
| 提示                                                                                     | 输入             |
| Configure IPv6 address LAN interface via DHCP6?                                        | `n`            |
| Enter the new LAN IPv6 address                                                         | 直接回车           |
| Enable DHCP server on LAN?                                                             | `y`            |
| DHCP start address                                                                     | `10.10.10.100` |
| DHCP end address                                                                       | `10.10.10.199` |
| Revert to HTTP as the web GUI protocol?                                                | `n`            |
| Generate a new self-signed web GUI certificate?                                        | `n`            |
| Restore web GUI access defaults?                                                       | `n`            |
#### 5.设置`管理网络`接口地址

#### 6.ping百度
1. 选择`8`进入shell
2. `ping www.baidu.com`

### 安装/配置下载机
#### 1.`网络适配器`选择`LAN`，选择`样本下载区`
#### **2.关闭 Windows 下载机与宿主机的共享**

关闭虚拟机，在 VMware 设置中进行以下配置。

|设置位置|配置|
|---|---|
|Options → Shared Folders|Disabled|
|Options → Guest Isolation → Enable drag and drop|取消勾选|
|Options → Guest Isolation → Enable copy and paste|取消勾选|
|Hardware → USB Controller|移除|
|Hardware → Display → Accelerate 3D graphics|取消勾选|
### OPNsense防火墙隔离配置
