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

```
flowchart TD
    A[VMware NAT] --> B[OPNsense]
    A --> C[可信管理虚拟机]
    C -->|MGMT 10.30.30.100| D[管理网络]
    D -->|允许 TCP 443| B
    E[Windows-Download] --> F[下载网络]
    F -->|允许 DNS 53| B
    F -.禁止管理访问.-> G[OPNsense Web GUI]
    B --- G
    style B fill:#d97706,color:#fff
    style C fill:#16803d,color:#fff
    style D fill:#16803d,color:#fff
    style E fill:#b91c1c,color:#fff
```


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

### 安装/配置防火墙管理机
#### 1.禁止两块网卡之间转发
建议将两块网卡分别重命名为：
- `Internet`：原来的 NAT 网卡。
- `MGMT`：新增的管理网卡。
以管理员身份执行：
```
Set-NetIPInterface -InterfaceAlias "MGMT" -Forwarding Disabled
Set-NetIPInterface -InterfaceAlias "Internet" -Forwarding Disabled
```

### OPNsense防火墙隔离配置
### 1.配置初始化向导
#### 1.1General Information配置
<div style="background:#181818; color:#e0e0e0; padding:24px; border-radius:12px; border:1px solid #333; max-width:520px; font-family:sans-serif;">
  <div style="margin-bottom:16px;">
    <label style="font-size:13px; color:#bbb;">Hostname (主机名)</label>
    <input value="OPNsense" disabled style="width:100%; margin-top:6px; padding:10px; background:#222; color:#fff; border:1px solid #444; border-radius:6px; box-sizing:border-box;" />
  </div>
  <div style="margin-bottom:16px;">
    <label style="font-size:13px; color:#bbb;">Domain (域名)</label>
    <input value="internal" disabled style="width:100%; margin-top:6px; padding:10px; background:#222; color:#fff; border:1px solid #444; border-radius:6px; box-sizing:border-box;" />
  </div>
  <div style="margin-bottom:16px;">
    <label style="font-size:13px; color:#bbb;">Language (语言)</label>
    <input value="Chinese (Simplified)" disabled style="width:100%; margin-top:6px; padding:10px; background:#222; color:#fff; border:1px solid #444; border-radius:6px; box-sizing:border-box;" />
  </div>
  <div style="margin-bottom:16px;">
    <label style="font-size:13px; color:#bbb;">Timezone (时区)</label>
    <input value="Asia/Shanghai" disabled style="width:100%; margin-top:6px; padding:10px; background:#222; color:#fff; border:1px solid #444; border-radius:6px; box-sizing:border-box;" />
  </div>
  <div style="margin-bottom:16px;">
    <label style="font-size:13px; color:#bbb;">DNS Servers (DNS 服务器)</label>
    <textarea disabled rows="2" style="width:100%; margin-top:6px; padding:10px; background:#222; color:#fff; border:1px solid #444; border-radius:6px; box-sizing:border-box;">1.1.1.1
8.8.8.8</textarea>
  </div>
  <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:16px;">
    <label><input type="checkbox" disabled /> Override DNS</label>
    <span style="font-size:13px; color:#aaa;">取消勾选</span>
  </div>
  <hr style="border:none; border-top:1px solid #333; margin:16px 0;" />
  <div style="font-weight:bold; margin-bottom:12px;">DNS [Unbound]</div>
  <div style="display:flex; justify-content:space-between; margin-bottom:8px;">
    <label style="color:#4caf50;"><input type="checkbox" checked disabled /> Enable Resolver</label>
    <span style="font-size:13px; color:#aaa;">勾选</span>
  </div>
  <div style="display:flex; justify-content:space-between; margin-bottom:8px;">
    <label style="color:#4caf50;"><input type="checkbox" checked disabled /> Enable DNSSEC Support</label>
    <span style="font-size:13px; color:#aaa;">建议勾选</span>
  </div>
  <div style="display:flex; justify-content:space-between;">
    <label><input type="checkbox" disabled /> Harden DNSSEC data</label>
    <span style="font-size:13px; color:#aaa;">暂不勾选</span>
  </div>
</div>


#### 1.2Network\[WAN\]
![](/images/netwok_wan.png)

#### 1.3Network\[LAN\]
![](/images/LAN.png)

#### 1.4Deployment type
![](/images/deployment_type.png)

### 2.配置防火墙
#### 2.1创建别名
`防火墙`》`别名`点击`+`
创建`BLOCK_INTERNAL`别名
![](/images/block_internal.png)

#### 2.2创建规则
`防火墙`》`规则`》`LAN`
最终规则：
![](/images/rule_total.png)
##### 2.2.1创建第一条规则：放行DNS
![](/images/Pasted_image_20261230224220.png)

##### 2.2.2创建第二条规则：阻止内部网络访问

|配置项|应设置为|当前状态|
|---|---|---|
|高级模式|关闭|正确|
|启用|勾选|正确|
|分类|留空|正确|
|描述|Block Internal Networks|正确|
|反转接口|不勾选|正确|
|接口|LAN|正确|
|快速|勾选|正确|
|操作|**阻止（Block）**|需要修改|
|方向|进|正确|
|版本|IPv4|正确|
|协议|any|正确|
|反转源|不勾选|正确|
|源|**LAN network**|需要修改|
|源端口|any|正确|
![](/images/rule_block_2.png)

##### 2.2.3创建第三条规则：阻止IPv6
|配置项|当前值|检查结果|
|---|---|---|
|启用|已勾选||
|描述|Block IPv6||
|接口|LAN||
|快速|已勾选||
|操作|阻止||
|方向|进||
|版本|IPv6||
|协议|any||
|源|any||
|源端口|any||
|目标|any||
|目标端口|any||
|反转源及目标|未勾选||
|日志|已勾选||
|网关|None||

##### 2.2.4创建第4条规则：MGMT
|配置项|当前值|
|---|---|
|反转接口|未勾选|
|接口|MGMT|
|快速|已勾选|
|操作|通过|
|方向|进|
|版本|IPv4|
|协议|TCP|
|反转源|未勾选|
|源|10.30.30.100/32|
|源端口|any|
|反转目标|未勾选|
|目标|MGMT地址|
|目标端口|HTTPS (443)|
|日志|已勾选|
|网关|None|
|描述|Allow MGMT HTTPS|

#### 2.3调整规则顺序
![](/images/rule_xun.png)
#### 2.4分配新接口
`接口`》`分配`点击`+`新增接口

|配置项|设置值|
|---|---|
|标识符|系统自动分配|
|锁定|可以保持勾选|
|描述|`MGMT`|
|设备|**em2（00:0c:29:49:05:8e）**|


配置管理接口
点击`接口[MGMT]`


|配置项|设置|
|---|---|
|启用接口|✅ 勾选|
|防止接口删除|✅ 勾选|
|标识符|opt1|
|设备|em2|
|描述|MGMT|
|阻止私有网络|不勾选|
|拦截 bogon 网络|不勾选|
|IPv4 配置类型|**静态 IPv4**|
|IPv6 配置类型|None|
|MAC 地址|留空|
|混杂模式|不勾选|
|MTU|留空|
|MSS|留空|
|速度和双工|默认|
|动态网关策略|不勾选|
|IPv4 地址|`10.30.30.1`|
|子网掩码长度|`24`|
|IPv4网关|`None`|


#### 2.5关闭LAN防锁定规则
**防火墙 → 设置 → 高级（Firewall → Settings → Advanced）**

找到以下选项。

|配置项|设置|
|---|---|
|Disable anti-lockout（禁用防锁定）|✅ 勾选|

这个选项的含义是取消系统自动生成的 LAN 管理放行规则，使管理访问由自定义防火墙规则控制


