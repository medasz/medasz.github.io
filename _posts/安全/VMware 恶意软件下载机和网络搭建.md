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
### 1.配置初初始化向导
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

| 配置项                                                     |                                 值 / 状态 |
| :------------------------------------------------------ | -------------------------------------: |
| ☐ **Disable WAN**                                       |                                    不勾选 |
| Type (连接类型)                                             |                               `DHCP` ▼ |
| MAC (spoofed)                                           |                                   `留空` |
| MTU                                                     |                                   `留空` |
| MSS                                                     |                                   `留空` |
| DHCP hostname                                           |                                   `留空` |
| **Default policies (默认策略)**                             |                                        |
| ☐ **Block RFC1918 Private Networks**<br>阻止 RFC1918 私有网络 | <span style="color:orange">取消勾选</span> |
| ☐ **Block bogon networks**<br>阻止特殊及未分配网络                | <span style="color:orange">取消勾选</span> |
![[Pasted image 20261230212458.png]]
#### 1.创建需要禁止访问的网络地址集合
##### 1.1创建点击`防火墙`-》`别名`，点击`+`
### **Alias 配置参数**

Name（名称）

BLOCK_INTERNAL

Type（类型）

Network(s)

Content（内容）

10.0.0.0/8

172.16.0.0/12

192.168.0.0/16

169.254.0.0/16

100.64.0.0/10

198.18.0.0/15

Description（描述）

禁止访问内部及特殊用途网络

点击 `保存`，然后点击 `应用`。