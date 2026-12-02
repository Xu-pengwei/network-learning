# 计算机网络技术学习记录

你好，我是一名计算机网络技术专业的大学生。

## 成长档案

除本仓库的实验记录外，我还维护了一份个人成长档案，用于整理阶段技能、综合项目、学习路线与职业规划。

- [network-engineer-portfolio：网络技术人才成长档案与项目作品集](https://github.com/Xu-pengwei/network-engineer-portfolio)



这个仓库用于记录课程实验、配置过程、验证方法、计算练习和故障排查经验。我会把课堂上完成的实验与真实练习逐步整理成笔记，方便复习和展示学习成果。

## 学习方向

- Windows Server 2022
- DNS、DHCP 与域服务
- Linux 基础与网络配置
- IP 地址与子网划分
- 交换与路由基础
- Python 网络小工具

## 学习记录

| 序号 | 学习内容 | 学习进度 | 实验验证 | 知识掌握 |
|---|---|---|---|---|
| 01 | [Windows Server 2022 DNS 实验](notes/windows-server-dns.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 02 | [Windows 10 加入域与域账户登录](notes/windows10-domain-login.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 03 | [Python 网络工具箱](Python网络工具/README.md) | 进行中 | 不适用 | 未评估 |
| 04 | [DHCP 服务器配置与验证](notes/windows-server-dhcp.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 05 | [Ubuntu 网络基础配置](notes/ubuntu-network-basics.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 06 | [Wireshark ICMP 抓包实验](notes/wireshark-icmp.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 07 | [Wireshark DNS 抓包分析](notes/wireshark-dns.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 08 | [Wireshark DHCP 抓包分析](notes/wireshark-dhcp.md) | 已完成且已验证 | 已验证 | 初步理解 |
| 09 | [Wireshark TCP 握手与挥手分析](notes/wireshark-tcp.md) | 已完成 | 已验证 | 序列号规则待巩固 |
| 10 | [Wireshark HTTP 明文与 HTTPS 加密对比](notes/wireshark-http-https.md) | 已完成 | 已验证 | 基本掌握 |
| 11 | [IPv4 地址与子网划分基础](notes/ip-subnetting-basics.md) | 基础练习已完成 | 已验证 | 基本掌握，区间规则待巩固 |
| 12 | [IPv4 子网划分进阶练习：/28 与 CIDR 反推](notes/ipv4-subnetting-practice-02.md) | 今日计算练习已完成 | 不适用（理论练习） | 基本掌握，易错点待巩固 |
| 13 | [VLSM 可变长子网掩码综合实战](notes/vlsm-practice-2026-11-17.md) | 综合练习已完成 | 不适用（理论练习） | 连续分配基本掌握，总地址数与剩余空间计算待巩固 |
| 14 | [Wireshark ARP 地址解析协议实验](notes/wireshark-arp.md) | 已完成 | 已验证 | 基本掌握，请求与应答过程待巩固 |
| 15 | [eNSP 华为交换机 VLAN 划分与跨 VLAN 通信](notes/ensp-vlan-inter-vlan-routing.md) | 核心配置与通信验证已完成 | 核心通信已验证 | 待巩固 |
| 16 | [Wireshark 802.1Q VLAN 标签抓包分析](notes/wireshark-vlan-8021q.md) | Trunk 链路抓包成功，VLAN 10/20 标签识别成功 | 抓包验证通过 | 基本掌握，字段细节待巩固 |
| 17 | [eNSP 华为路由器静态路由配置与跨网段通信](notes/ensp-static-routing-cross-subnet.md) | 已完成且已验证 | 已验证 | 基本掌握，路由表与静态路由原理待巩固 |
| 18 | [eNSP 华为交换机 MAC 地址学习与转发机制实验](notes/ensp-switch-mac-learning-forwarding.md) | 已完成且已验证 | Ping、MAC 表查询、清表与重新学习均已验证 | 基本掌握，单播与广播转发细节待巩固 |
| 19 | [动态路由与 OSPF 基础学习](notes/dynamic-routing-ospf-basics.md) | 理论学习已完成 | 不适用（理论学习） | 初步理解，待结合 OSPF 配置实验巩固 |

## 实验环境

- VMware 虚拟机
- Windows Server 2022
- Windows 10
- Ubuntu Linux

## 后期学习路线

后续学习将从“会配置网络”逐步过渡到“能观察数据包、解释协议过程并独立排查故障”。

| 阶段 | 计划内容 | 预期成果 | 状态 |
|---|---|---|---|
| 第一阶段 | Wireshark 基础与 ICMP 抓包 | 识别 Ping 请求和响应，查看源 IP、目标 IP 与 ICMP 类型 | 已完成 |
| 第二阶段 | DNS 抓包分析 | 观察 DNS 查询、响应、记录类型和解析结果 | 已完成 |
| 第三阶段 | DHCP 抓包分析 | 理解 Discover、Offer、Request、ACK 四个阶段 | 已完成 |
| 第四阶段 | TCP 三次握手与四次挥手 | 识别 SYN、ACK、FIN 和常见 TCP 标志位 | 实验已完成，知识待巩固 |
| 第五阶段 | HTTP 与 HTTPS 基础分析 | 区分明文请求与 TLS 加密流量，理解常见端口 | 已完成 |
| 第六阶段 | IP 地址与子网划分练习 | 能够计算网络地址、广播地址和可用主机范围，并根据主机数量选择前缀 | 进行中：已完成 /24、/26、/27、/28、CIDR 反推及五部门 VLSM 综合分配；总地址数与剩余空间计算仍需巩固 |
| 第七阶段 | 交换与路由基础实验 | 理解 ARP、MAC 地址、网关和跨网段通信 | 进行中：已完成 ARP 基础学习与抓包、VLAN 划分及跨 VLAN 通信实验、802.1Q VLAN 标签抓包分析、静态路由配置与跨网段通信验证、MAC 地址学习、动态表项清除与重新学习验证；已完成动态路由与 OSPF 基础理论学习，下一步开展 OSPF 基础配置、邻居关系验证及动态路由学习实验 |
| 第八阶段 | Linux 网络服务与防火墙 | 学习 SSH、端口监听、服务状态和 UFW 基础配置 | 待开始 |
| 第九阶段 | Python 网络工具完善 | 增加异常处理、参数输入、结果保存和自动化测试 | 持续完善 |
| 第十阶段 | 综合网络故障排查 | 综合使用 Windows Server、Ubuntu、Wireshark 和 Python 完成排错报告 | 待开始 |

## 近期学习记录与安排

2026-11-12 已完成 [11 - IPv4 地址与子网划分基础](notes/ip-subnetting-basics.md) 的首轮练习：通过 Ubuntu 验证 192.168.168.128/24、直连网络和广播地址，掌握主机位、块大小、网络地址、广播地址及可用主机数的计算，并完成 /26、/27 区间判断。

2026-11-13 已完成 [IPv4 子网划分进阶练习：/28 与 CIDR 反推](notes/ipv4-subnetting-practice-02.md)：完成 /28 网段计算、根据 50 台和 100 台主机需求选择前缀，以及将 /24 划分为 /26 的综合计算。练习中纠正了网络地址与可用地址、单个子网与整体网络容量、子网数量公式等易错点。本次为理论计算练习，没有新增 Ubuntu/VMware 实验验证。

2026-11-16 已完成 VLSM 入门实战：以 192.168.168.0/24 为地址块，按主机需求从大到小为四个部门分配子网。A 部门 60 台使用 /26（.0–.63），B 部门 28 台使用 /27（.64–.95），C 部门 12 台使用 /28（.96–.111），D 部门 5 台使用 /29（.112–.119）。四个子网共占用 120 个地址，剩余 136 个未分配地址（.120–.255）。本次为理论计算练习，没有新增设备配置或实验验证；下一次通过综合 VLSM 题继续巩固连续地址分配、子网边界判断和剩余地址计算，完成后再整理独立笔记。

2026-11-17 已完成 [VLSM 可变长子网掩码综合实战](notes/vlsm-practice-2026-11-17.md)：以 `192.168.168.0/24` 为地址块，按 100、50、25、12、5 台主机需求依次分配 A–E 五个部门，分别使用 `/25`、`/26`、`/27`、`/28`、`/29`。五个子网连续且无重叠，共占用 248 个地址，剩余 `.248–.255` 共 8 个地址，恰好还能组成一个可用主机数为 6 的 `/29` 子网。本次练习纠正了将 `/24` 总地址数误认为 254、将剩余 8 个地址误算为 7 的问题，进一步明确总地址数、可用主机数和剩余地址数的区别。本次为理论计算练习，没有新增设备配置或抓包验证。下一步学习 ARP 与 MAC 地址，并继续通过变式题巩固 VLSM 剩余空间判断。

2026-11-18 已完成 [Wireshark ARP 地址解析协议实验](notes/wireshark-arp.md)：学习 ARP 的基本作用，理解 IPv4 地址与 MAC 地址之间的映射关系，分析 ARP Request 和 ARP Reply 的报文结构，并通过 Windows `arp -a` 命令查看本机 ARP 缓存表。本次实验完成了 ARP 基础抓包与缓存表查看，初步掌握 ARP 请求与应答过程。后续继续巩固 ARP 报文字段，以及本地通信和跨网段通信时的 MAC 地址解析区别。

2026-11-19 已完成 [eNSP 华为交换机 VLAN 划分与跨 VLAN 通信](notes/ensp-vlan-inter-vlan-routing.md)：使用两台华为 S5700 交换机和四台 PC，完成 VLAN 10、VLAN 20 划分，配置 Access 接口、Trunk 链路及 VLANIF 三层网关。通过五项通信测试，验证了同 VLAN 跨交换机通信和不同 VLAN 之间的通信。本次实验核心配置与通信验证已完成，SW1、SW2 配置均已保存；Wireshark 802.1Q 抓包尚未进行。

2026-11-20 已完成 [Wireshark 802.1Q VLAN 标签抓包分析](notes/wireshark-vlan-8021q.md)：沿用实验十三的 eNSP 拓扑，在 SW1 与 SW2 之间的 Trunk 链路上抓包。通过 PC1 与 PC3、PC2 与 PC4 的通信测试，分别捕获并识别出 VLAN 10 和 VLAN 20 的 802.1Q 标签。Wireshark 中观察到 PRI=0、DEI=0、VID=10/20、Type=IPv4（0x0800）。已理解 Access 与 Trunk 的基本标签处理区别，802.1Q 字段细节仍需巩固。

2026-11-24 已完成 [eNSP 华为路由器静态路由配置与跨网段通信](notes/ensp-static-routing-cross-subnet.md)：使用 eNSP 搭建两台华为 AR2220 路由器和两台 PC 的网络拓扑，为 PC1、R1、R2、PC2 配置 IP 地址，通过 R1 和 R2 分别配置静态路由，实现 `192.168.10.0/24` 与 `192.168.20.0/24` 两个网段之间的通信。通过 `display ip routing-table` 检查两台路由器的静态路由，并从 PC1 向 PC2 进行 Ping 测试，最终 5 个数据包全部接收，丢包率为 0%。实验过程中处理了接口状态异常和终端选择错误等问题。本次实验完成并通过通信验证，进一步理解了下一跳地址、静态路由和跨网段转发的基本原理。

2026-11-25 已完成 [eNSP 华为交换机 MAC 地址学习与转发机制实验](notes/ensp-switch-mac-learning-forwarding.md)：使用一台华为 S5700 交换机连接两台 PC，配置同一网段的 IPv4 地址，通过 Ping 测试验证两台 PC 正常通信，5 个数据包全部接收，丢包率为 0%。通过 `display mac-address` 查看交换机 MAC 地址表，确认两台 PC 的动态 MAC 地址分别对应 GE0/0/1 和 GE0/0/2；通过 `display mac-address aging-time` 查询到设备显示的老化时间为 300 秒。进一步学习了交换机根据源 MAC 地址学习设备位置，以及已知单播定向转发、未知单播泛洪和广播帧泛洪的基本原理。实验过程中发现 PC2 初始 IP 地址配置冲突，修正后恢复通信；尝试清除动态 MAC 地址表项时，设备不识别所使用的命令，因此清表后重新学习的过程尚未验证。本次核心实验已完成，后续继续学习 MAC 地址表动态变化，并进入动态路由基础。

2026-11-26 完成 [eNSP 华为交换机 MAC 地址学习与转发机制实验](notes/ensp-switch-mac-learning-forwarding.md)的补充验证：重新搭建并保存实验拓扑，恢复 PC1、PC2 与 S5700 交换机的连接，重新验证两台 PC 的同网段通信。通过 `display mac-address` 查看两条动态 MAC 地址表项，通过 `display mac-address aging-time` 确认老化时间为 300 秒。在系统视图下执行 `undo mac-address dynamic`，成功清空动态 MAC 地址表；随后再次从 PC1 向 PC2 发起 Ping，确认交换机重新学习到两台 PC 的 MAC 地址。至此，MAC 地址学习、动态表项清除与重新学习的实验验证全部完成，拓扑文件、实验报告和截图已整理并提交至 GitHub。

2026-12-02 已完成 [动态路由与 OSPF 基础学习](notes/dynamic-routing-ospf-basics.md)：回顾此前 eNSP 两台 Huawei AR2220 路由器静态路由实验，理解静态路由与动态路由的区别，以及动态路由通过协议学习网络信息、计算路径并更新路由表的基本过程。学习了 OSPF 链路状态型内部网关协议的基本特点，并认识 Router ID、Neighbor、LSDB、SPF 算法和 Area 0 等基础概念。本次为理论学习，未进行 eNSP OSPF 配置或邻居关系验证。下一步计划沿用此前的两台 AR2220 路由器拓扑，开展 OSPF 基础配置、邻居关系建立、路由表检查及跨网段通信验证。

## 学习节奏

- 每次学习控制在 30～45 分钟。
- 每次尽量完成“理论、操作、验证、练习、总结”五个环节；纯理论练习应如实标注，不虚构实验验证。
- 每周至少整理两篇真实学习记录。
- 实验状态只根据实际操作结果更新。
- 每完成一个阶段，在 README 和对应学习文档中记录成果。

## 说明

仓库内容主要来自个人课程学习与实验实践。文档中涉及的域名、IP 地址和网络环境可能根据不同实验进行调整。
