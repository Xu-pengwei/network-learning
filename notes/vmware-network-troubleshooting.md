---
类型: 网络实验报告
创建日期: "2026-12-16"
实验类别: "虚拟化网络与故障排查"
实验状态: "验收通过"
标签:
  - 网络技术
  - 实验记录
  - VMware/NAT
  - DNS
  - DHCP
---

# VMware 多虚拟机网络故障排查与恢复

## 一、实验背景

2026 年 12 月 16 日，三台 VMware 虚拟机同时出现联网异常。实验目标是定位故障层次，保留 lab.test 域、固定地址及现有 DHCP 和 DNS 配置，并从每台客户机验证 HTTPS 访问。

## 二、实验环境

| 设备 | 系统与角色 |
|---|---|
| 宿主机 | Windows 11 专业版，32 GB 内存，VMware Workstation，另有 VirtualBox 和 eNSP |
| SRV01 | Windows Server 2022，域控制器、DNS 和 DHCP 服务器 |
| DESKTOP-GRBB2QQ | Windows 10，域内客户端 |
| Ubuntu 64-bit | Linux 客户端，NetworkManager 管理 ens33 |

## 三、网络拓扑

### VMware NAT

三台运行中虚拟机的 VMX 均显示 `ethernet0.connectionType = "nat"`。下图按实际地址和默认路由整理。

~~~text
Internet
  │
WLAN 网关 10.255.181.145
  │
Windows 11 宿主机 10.255.181.159
  │
VMware NAT 网关 192.168.168.2
  │
VMnet8 192.168.168.0/24
  ├── 宿主机虚拟网卡  192.168.168.11
  ├── SRV01           192.168.168.10
  ├── Windows 10      192.168.168.168
  └── Ubuntu          192.168.168.128
~~~

两台客户端使用 SRV01 解析域名，公网流量直接交给 VMware 网关。SRV01 的 DNS 转发器指向 192.168.168.2，允许使用根提示。未逐包验证每次查询的上游路径。

## 四、初始网络配置

初查已知 SRV01 使用固定地址，宿主机 VMnet8 为 192.168.168.11。下表补入恢复后从客户机核实的参数，未在故障发生时逐台采集完整配置。

| 客户机 | 接口与地址 | 地址来源 | 默认网关 | DNS |
|---|---|---|---|---|
| SRV01 | Ethernet0 · 192.168.168.10/24 | 静态 | 192.168.168.2 | ::1、127.0.0.1 |
| Windows 10 | Ethernet0 · 192.168.168.168/24 | SRV01 DHCP | 192.168.168.2 | 192.168.168.10 |
| Ubuntu | ens33 · 192.168.168.128/24 | SRV01 租约与 MAC 匹配 | 192.168.168.2 | 192.168.168.10 |

SRV01 的 csmy 作用域处于 Active，选项 003 为 192.168.168.2，051 为 691200 秒（8 天）。服务器全局选项 006 为 192.168.168.10。Windows 10 显示 DHCP 已启用，租约从 12 月 16 日 21:53:58 至 12 月 24 日 22:33:05。Ubuntu 默认路由标记为 proto dhcp，实际 DNS 由 resolvectl 和 nmcli 交叉确认。

## 五、故障现象

- SRV01 能 Ping 通 223.5.5.5，但公网 DNS 查询曾返回 SERVFAIL。
- 宿主机向 223.5.5.5 和 192.168.168.2 查询公网域名均收到 SERVFAIL，向 10.255.181.145 查询成功。
- 宿主机向域控查询公网域名超时，查询域内 LDAP SRV 记录却能获得 srv01.lab.test 和端口 389。
- 起初按 VMnetNat 查询不到服务，需要核对实际注册名称。

## 六、排查过程及命令

以下节选实际执行的命令，按执行位置区分。

### 6.1 宿主机检查服务和出口

~~~powershell
Get-Service | Where-Object DisplayName -match VMware | Format-Table -AutoSize
Get-NetAdapter | Format-Table Name, Status, InterfaceDescription
Get-NetRoute -DestinationPrefix "0.0.0.0/0" | Format-Table InterfaceAlias, NextHop, RouteMetric
Find-NetRoute -RemoteIPAddress 223.5.5.5 | Format-Table InterfaceAlias,NextHop
ping 192.168.168.2
Test-NetConnection 192.168.168.2 -Port 53
~~~

按显示名称筛选确认 VMware NAT Service 与 VMware DHCP Service 均为 Running、Automatic。Get-NetRoute 列出候选路由，Find-NetRoute 核对特定目的地址的实际出口。恢复后访问公网 DNS 走 WLAN。宿主机到 .2 的 TCP 53 测试选择了 WLAN，连接失败。限定 VMnet8 的 UDP DNS 请求也超时，向 .10 查询则成功。

### 6.2 分别查询上游和域控

~~~powershell
nslookup www.baidu.com 223.5.5.5
nslookup example.com 1.1.1.1
nslookup example.com 10.255.181.145
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.test. 192.168.168.10
~~~

前三条对比公网解析，最后一条检查域控制器定位记录。恢复时三条公网查询均成功，域内记录仍可解析。

### 6.3 SRV01 检查服务器角色与租约

~~~powershell
ipconfig /all
Get-NetAdapter | Format-Table Name,Status,LinkSpeed
Get-Service DNS,DHCPServer,NTDS,RemoteAccess | Format-Table Name,Status,StartType
Get-DnsServerForwarder
Get-DhcpServerv4Scope | ForEach-Object {
    Get-DhcpServerv4OptionValue -ScopeId $_.ScopeId
    Get-DhcpServerv4Lease -ScopeId $_.ScopeId |
        Format-Table IPAddress,HostName,ClientId,AddressState
}
Get-DhcpServerv4OptionValue | Format-List OptionId,Name,Value
~~~

Ethernet0 为 Up、1 Gbps。DNS、DHCPServer、NTDS 均运行且自动启动。RemoteAccess 已停止并禁用，IP 路由未启用。最后一条检查服务器全局选项，解释了为何只看作用域时没有看到 DNS 地址。

### 6.4 客户机验证

SRV01 分别测试本机解析器、网关 DNS、公共 DNS 和 TCP 443。

~~~powershell
nslookup www.baidu.com 127.0.0.1
nslookup www.baidu.com 192.168.168.2
nslookup www.baidu.com 223.5.5.5
Test-NetConnection www.baidu.com -Port 443
~~~

Windows 10 在 CMD 中执行以下检查。PowerShell 专用命令在 CMD 中未运行成功，HTTPS 结果以 curl 为准。

~~~bat
ipconfig /all
ping -n 3 192.168.168.10
ping -n 3 192.168.168.2
ping -n 3 223.5.5.5
nslookup www.baidu.com
nslookup srv01.lab.test
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.test
curl.exe -I --max-time 10 https://www.baidu.com
~~~

Ubuntu 检查活动接口、路由、解析器和实际访问能力。NetworkManager 为 active，ens33 已连接。curl 不可用，wget 尝试未获得 HTTP 响应，最后使用 Python 标准库完成验证。

~~~bash
ip -br addr
ip route
resolvectl status --no-pager
systemctl is-active NetworkManager
nmcli device status
ping -c 3 192.168.168.10
ping -c 3 192.168.168.2
ping -c 3 223.5.5.5
getent ahostsv4 www.baidu.com
getent hosts srv01.lab.test
python3 -c "import urllib.request; print(urllib.request.urlopen('https://www.baidu.com', timeout=10).status)"
~~~

## 七、故障原因分析

**已确认**：故障期间公网 IP 可达，公网名称解析在不同 DNS 服务器上表现不同，域内定位记录仍可查询。恢复后 SRV01 通过本机、网关和公共 DNS 均能解析百度。

**推测与限制**：故障集中在公网 DNS 解析路径，具体触发机制未独立复现。宿主机访问网关超时的原因仍未查明。三台客户机均可达网关且通过 HTTPS 验收，没有证据支持重置 VMware NAT。

## 八、网络恢复记录

1. 保留原配置，记录不同 DNS 服务器的查询差异。
2. 宿主机公网解析恢复后，复测域控的公网与域内查询。随后从 SRV01 直接验证网关、DNS 转发目标和 HTTPS。
3. 对照 DHCP 租约与客户端地址，分别从 Windows 10、Ubuntu 验证域名解析和网站访问。

本次未修改固定 IP、域配置、DNS 转发器、DHCP 作用域或永久路由，未启动 RRAS，未重置虚拟网络。HomeLab 与 eNSP 配置保持原状。

## 九、最终验收结果

| 实测项目 | SRV01 | Windows 10 | Ubuntu |
|---|---|---|---|
| Ping 网关 192.168.168.2 | 3/3 | 3/3 | 3/3 |
| Ping 223.5.5.5 | 3/3，平均 93 ms | 3/3，平均 91 ms | 3/3，平均约 80 ms |
| 百度 IPv4 解析 | 183.2.172.177 | 183.2.172.177 | 183.2.172.177 |
| 域内解析 | 向客户端提供域内记录 | 主机与 LDAP SRV 查询成功 | srv01.lab.test 返回 192.168.168.10 |
| HTTPS | TCP 443 成功，curl 200 | curl 200 | Python 200 |

## 十、实验总结

先用公网 IP 和域名区分连通性与解析问题，再对照不同 DNS 服务器。检查 DHCP 时同时查看全局选项、作用域选项和客户端生效值。最后从客户机发起 HTTPS 请求，避免仅凭宿主机到虚拟网关的测试判断整个 NAT 网络。

### 相关知识与参考笔记

- [[网络知识索引]]
- [[windows-server-dns]] · [[wireshark-dns]]
- [[windows-server-dhcp]] · [[wireshark-dhcp]]
- [[ubuntu-network-basics]] · [[wireshark-http-https]]

**实验最终状态：** 三台虚拟机均通过联网验收。
