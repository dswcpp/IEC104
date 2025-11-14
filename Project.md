## 一、学习前的基础准备

### 1.1 电力系统 & 远动 / 调度基础

* 电力系统分层：调度中心、变电站、电厂、配电自动化
* SCADA / EMS / DMS 的基本概念：

  * 遥信（状态量）
  * 遥测（模拟量）
  * 遥控 / 遥调（控制/参数）
  * 事件、SOE、告警
* 远动规约家族：IEC 101 / 103 / 104 / 61850 的定位与关系

  * 104 = “101 的 ASDU + TCP/IP 网络接入”([CSDN博客][1])

### 1.2 通信 & 网络基础

* OSI 七层模型 & TCP/IP 四层模型大概对应关系
* TCP 连接、端口、客户端/服务器模型
* 基本名词：MTU、窗口、ACK、重传、超时
* 网络工程常识：IP、子网、路由、NAT、VPN、防火墙等（为后面部署打基础）

---

## 二、IEC104 概览与应用场景

### 2.1 标准简介

* 全名：IEC 60870-5-104
  “Transmission protocols – Network access for IEC 60870-5-101 using standard transport profiles”([ABB Library][2])
* 标准结构：

  * 5-1 总则
  * 5-101：串行传输协议（IEC101）
  * 5-104：基于 TCP/IP 的网络接入

### 2.2 应用场景 & 典型拓扑

* 调度主站 ↔ 变电站 RTU/远动终端
* 电厂集控、配网自动化、厂站到调度
* 角色：控制站（通常是主站 / client）与被控站（站端 / server）([CSDN博客][1])
* 平衡式传输：主站/子站都能主动发起报文，而不是严格主从轮询([CSDN博客][1])

### 2.3 与 IEC101 的关系

* 沿用 101 的 **ASDU 结构 & 类型标识**，只是链路层/网络层从串口变成 TCP/IP([CSDN博客][1])
* 差异要点：

  * 101：点到点/多点串行链路，非平衡/平衡方式
  * 104：端口 2404 的 TCP 连接，平衡方式，适合广域网([CSDN博客][1])

---

## 三、协议栈分层与链路模型

### 3.1 IEC104 在协议栈中的位置

* 物理层 & 链路层：以太网（或其他 IP 承载网络）
* 传输 & 网络层：TCP/IP
* 会话/表示/应用：IEC104 APDU（APCI + ASDU）([CSDN博客][1])

### 3.2 连接与链路管理

* TCP 三次握手（普通知识）
* IEC104 的“逻辑连接”：

  * 启动数据传输：U 帧 STARTDT / STARTDT ACK
  * 停止数据传输：U 帧 STOPDT / STOPDT ACK
  * 测试帧：TESTFR / TESTFR ACK，用于空闲心跳([CSDN博客][1])

### 3.3 传输模式与角色

* 平衡式：双方都能主动发 I 帧
* 控制站（主站）与被控站（子站）典型职责分工
* 会话生命周期：连接建立 → 启动传输 → 正常工作 → 测试帧 → 停止传输 → 断开连接

---

## 四、APDU 报文结构总览

### 4.1 APDU = APCI + ASDU

* APDU（Application Protocol Data Unit）
  = APCI（控制信息）+ ASDU（应用服务数据单元）([CSDN博客][1])
* APDU 基本字节布局：

  * 起始字符：1 字节，固定 0x68
  * 长度：1 字节，表示后续字节数（最大 253）
  * 控制字段：4 字节
  * ASDU：0~249 字节（可选）([CSDN博客][1])

### 4.2 APCI：应用规约控制信息

* 起始字符 & 长度作用
* 控制字段：4 字节的具体意义（见下一章）

### 4.3 APDU 长度与最大尺寸

* APDU 长度字段的计算方式（包括 4 字节控制字段 + ASDU 长度）([CSDN博客][1])
* 最大 APDU 长度限制与工程配置中的意义（缓冲区设计）

---

## 五、控制字段与 I / S / U 帧

### 5.1 控制字段总体结构

* 4 字节控制信息在 I / S / U 三种帧下有不同解释([贝克霍夫信息系统][3])
* 基本观念：

  * I 帧：带序号的信息帧
  * S 帧：监督帧，纯确认
  * U 帧：无编号控制帧（启动/停止/测试）

### 5.2 I-Format（信息帧）

* 功能：传输带 ASDU 的业务数据（遥信/遥测/遥控/总召/对时等）([CSDN博客][1])
* 控制字段编码：

  * 第 1、2 字节：发送序号 × 2
  * 第 3、4 字节：接收序号 × 2
* 发送序号/接收序号的含义与递增规则([博客][4])

### 5.3 S-Format（监督帧）

* 功能：对已接收的 I 帧进行确认，不携带 ASDU([CSDN博客][1])
* 控制字段结构：

  * 指示“这是 S 帧”的固定比特模式
  * 仅包含接收序号（确认对方 I 帧）([贝克霍夫信息系统][3])
* 使用策略：

  * 即时确认、间隔确认、阈值确认等工程折中方案

### 5.4 U-Format（无编号控制帧）

* 功能：链接控制，不携带 ASDU：

  * STARTDT / STARTDT ACK
  * STOPDT / STOPDT ACK
  * TESTFR / TESTFR ACK([CSDN博客][1])
* 典型报文例子：`68 04 07 00 00 00` 等，以及含义解释([CSDN博客][1])

### 5.5 序列号机制与滑动窗口

* 发送序列号、接收序列号 SN / RN 的工作原理([博客][4])
* k、w 窗口参数：

  * 发送多少未确认帧后必须等待确认
  * 已确认多少帧后必须发送 S 帧
* 超时参数 t0/t1/t2/t3 的含义及典型配置范围([ABB Library][2])

---

## 六、ASDU 结构详解

### 6.1 ASDU Header（固定头部）

标准顺序通常是：Type ID、VSQ、COT、CA，其后是信息对象([CSDN博客][1])

* **Type Identification（TI）** – 类型标识：

  * 决定 ASDU 承载何种业务（遥信、遥测、命令、总召等）
* **VSQ（Variable Structure Qualifier）** – 可变结构限定词：

  * 低 7 位：信息对象数量
  * 最高位：顺序标志（1=顺序 IOA，0=不顺序）
* **COT（Cause Of Transmission）** – 传送原因：

  * 自发（spontaneous）、总召应答、周期上送、故障、激活/确认、命令、对时等([Gitcode][5])
* **CA（Common ASDU Address）** – 公共地址：

  * 通常代表站地址/设备地址

### 6.2 信息对象地址（IOA）与信息体

* IOA：3 字节信息对象地址，唯一标识某个点位([CSDN博客][1])
* 信息体（Information Element）：

  * 根据 Type ID 不同结构不同，如单点遥信、双点、测量值、计量值等
* VSQ 顺序标志为 1 时：

  * 多个信息对象的 IOA 只给第一个，其余按递增推算

---

## 七、常用 Type ID 与业务语义

> 这一章可以做成自己的“重点记忆表”，逐个用报文例子理解。

### 7.1 遥信类（状态量）

* **M_SP_NA_1**：单点信息，不带时标
* **M_DP_NA_1**：双点信息，不带时标
* 信息体结构：IOA + 状态位 + 质量描述（SQ, IV 等）([CSDN博客][1])

### 7.2 遥信带时标类

* **M_SP_TB_1**：单点 + 时标
* **M_DP_TB_1**：双点 + 时标
* 信息体结构：IOA + 状态 + 品质 + CP56Time2a 时标

### 7.3 遥测类（模拟量）

* **M_ME_NA_1**：归一化测量值（normalized）
* **M_ME_NB_1**：标度化测量值（scaled）
* **M_ME_NC_1**：短浮点测量值（IEEE float）([Gitcode][5])
* 每类的数据范围、精度、编码方式

### 7.4 遥测带时标类

* 相应带 TB 的类型：M_ME_TD/TE/TF_1 等
* 组合：值 + 品质 + CP56Time2a

### 7.5 电能计量与累计值

* **M_IT_NA_1**：集成总量（counter）等
* 用于电能、脉冲计数等业务

### 7.6 控制方向命令类（遥控/遥调）

* **C_SC_NA_1**：单点遥控命令
* **C_DC_NA_1**：双点遥控命令
* **C_RC_NA_1**：步进命令
* **C_SE_NA/NB/NC_1**：设定值命令（归一化/标度化/浮点）([store.codesys.com][6])
* SBO（选择后执行） vs 直接执行

### 7.7 监视/管理命令类

* **C_IC_NA_1**：总召命令（general interrogation）
* **C_CI_NA_1**：电能总召
* **C_RD_NA_1**：读命令
* **C_CS_NA_1**：对时命令（时钟同步）
* 其他如复位、复归、测试命令等([store.codesys.com][6])

---

## 八、典型业务流程（时序级理解）

### 8.1 链路建立与启动/停止

* TCP连接建立
* U 帧 STARTDT/STOPDT/TESTFR 的典型时序([CSDN博客][1])

### 8.2 总召流程（GI）

* 主站：发送 C_IC_NA_1 激活报文
* 从站：返回激活确认、若干遥测/遥信 ASDU、结束报文
* COT 中激活/激活确认/激活终止的使用

### 8.3 周期上送与自发上传

* 周期召唤：主站定时向从站发特定命令
* 自发（spontaneous）：被控站主动上送变位/越限
* 工程上参数：周期、死区、压缩策略

### 8.4 遥信变位 & SOE（顺序事件）

* 变位触发上送条件（ON→OFF 等）
* 带时标遥信的时间精度与排序
* 主站的缓存 & 展示（SOE 列表）

### 8.5 遥控与遥调流程

* 遥控：选择 → 执行（SBO）或直接执行
* 正确/错误返回的 COT 表示
* 安全设计：闭锁、双确认、超时回退

### 8.6 对时流程

* 主站下发 C_CS_NA_1，对时从站([store.codesys.com][6])
* 时标 CP56Time2a 的使用场景

### 8.7 测试帧与心跳策略

* TESTFR 报文何时发送（空闲超时时）
* 主站/从站双方策略：防止 TCP 因长时间无数据被关闭

---

## 九、网络与工程参数

### 9.1 网络配置

* 端口：IEC104 默认使用 TCP 2404([CSDN博客][1])
* 单连接 vs 多连接：一个主站 ↔ 多个子站
* 防火墙、NAT、VPN 等对 104 的影响（长连接、心跳）

### 9.2 协议参数

* k、w、t0、t1、t2、t3 等参数含义与典型取值建议([ABB Library][2])
* 最大 APDU 长度、重传次数、失步处理

### 9.3 点表与工程配置

* IOA 与现场装置点位的映射表设计
* CA 的分配策略（一个站/一套设备等）
* 多通道/冗余链路的配置思路

---

## 十、实现视角（面向 C++ 开发）

> 这块就是你未来真正要写的东西，可以作为“工程实践”大纲。

### 10.1 报文解析器设计

* Buffer 处理：环形缓冲区 vs 一帧一缓冲
* 字节序 & 对齐：统一封装读写函数
* 分层抽象：

  * ByteStream → APDU → APCI/ASDU → InfoObject

### 10.2 状态机 & 发送队列

* 连接状态机：DISCONNECTED / CONNECTING / STARTING / RUNNING / STOPPING
* 发送缓存、重发队列、确认处理（基于 SN/RN & 窗口）([博客][4])
* 定时器处理（t1/t2/t3）

### 10.3 异步 IO / 多线程模型

* 单线程事件循环（如 Boost.Asio）
* 接收解析与应用逻辑的解耦（producer/consumer）
* 日志与诊断：每帧报文十六进制 + 解析后结构化日志

### 10.4 配置与点表管理

* 用 JSON/YAML/配置文件描述：

  * 通道、对端 IP、端口、参数
  * 点表：IOA ↔ 内部点名/数据类型
* 将解析出的值写入内部实时库 / 共享内存 / 消息队列

### 10.5 错误处理与健壮性

* 对异常 COT 的处理（UNKNOWN TYPE/COT/IOA）
* 防止 buffer 溢出、格式错误导致崩溃
* 断线重连策略、限速机制

---

## 十一、工具与调试实践

### 11.1 抓包与分析

* 使用 Wireshark 查看 IEC104 报文：

  * 过滤条件 `tcp.port==2404`
  * 观察 APDU 解码结果（I/S/U、ASDU 类型、COT 等）

### 11.2 仿真工具 & 测试工具

* 104 master/slave 工具（如许继 104master 等）([CSDN博客][7])
* 厂家自带调试工具（ABB/CODESYS 等）([ABB Library][2])
* 常见测试项目：

  * 测试总召、遥信变位、遥测变化
  * 测试对时、断线重连、心跳

### 11.3 自建测试体系

* 构建一组标准测试帧（十六进制样本库）
* 自动化回归测试：跑解析器/协议栈，看输出是否一致
* 长时间运行（soak test）：观察是否有内存泄漏、连接异常

---

## 十二、与其他规约的对比与网关设计（进阶）

### 12.1 与 IEC101 的对比

* 101 的链路层（FT1.2 帧） vs 104 的 TCP/APDU
* 适用场景：远程、串行线路 vs IP 网络

### 12.2 与 IEC61850 的关系

* 61850 是对象建模 + MMS/GOOSE/SV；104 仍是“点表 + 报文”风格
* 典型网关：104 ↔ 61850 的点表映射、事件转发

### 12.3 与其他工业协议（Modbus、DNP3）对比

* 报文风格、可靠性机制、时间标签、应用场景

---

## 十三、标准与厂商文档阅读

### 13.1 如何读 IEC60870-5-104 标准

* 优先阅读的章节：

  * 报文结构
  * 控制字段
  * ASDU 类型与 COT 定义
  * 传输控制（序列号、窗口、定时器）([ABB Library][2])

### 13.2 厂商互操作性文档（Interoperability）

* 厂家 profile：哪些 Type ID / COT 组合被使用、方向（标准向/反向）([store.codesys.com][6])
* 特定实现差异：保留值扩展、自定义 COT、额外诊断信息

### 13.3 结合规范与实测报文

* 一边看标准，一边用 Wireshark / 仿真工具抓包对照
* 形成自己的“报文手册”：基于真实项目整理的样例

---

### 最后小提醒

这份大纲你可以直接拿来当“**学习地图**”：

* 每一小条（比如“CP56Time2a 时标解析”、“I/S/U 控制字段”），都可以作为一个**知识点**，用你那套 **“看 → 拆 → 写 → 测 → 讲”** 去啃；
* 每一大节（比如“报文结构”、“典型业务流程”）可以当成**一周或两周的阶段主题**来安排计划。

如果你想下一步更落地，我可以基于这个大纲，帮你**选出“初学必学 20 个知识点”**，排成一个优先级清单，让你知道先啃哪几个、哪些放到后面再说。

[1]: https://blog.csdn.net/icterxx/article/details/143863948?utm_source=chatgpt.com "IEC60870-5-104通信规约 | 报文解析-CSDN博客"
[2]: https://library.e.abb.com/public/6b950e925f04485f85c740cec21b2680/SSC600_IEC60870-5-104_prot_2NGA000789_ENc.pdf?x-sign=VmpBdh%2BeQxzZbmoLzYpOAK9G9LJW4S201vdzV5Z4b3d6BgGOW144G53rhW2%2B449g&utm_source=chatgpt.com "Manual IEC 60870-5-104 Communication Protocol"
[3]: https://infosys.beckhoff.com/content/1033/tf6500_tc3_iec60870_5_10x/984444939.html?utm_source=chatgpt.com "IEC 60870-5-104 telegram structure - Beckhoff Automation"
[4]: https://blog.redisant.cn/docs/iec104-tutorial/chapter10/?utm_source=chatgpt.com "第十章：APDU 序列号 | 博客"
[5]: https://gitcode.com/Open-source-documentation-tutorial/e0e02/overview?utm_source=chatgpt.com "104规约报文详解-掌握IEC-60870-5-104规约的最佳实践指南 ..."
[6]: https://store.codesys.com/media/n98_media_assets/files/2312000014-F/4/Interoperability.pdf?utm_source=chatgpt.com "IEC 60870-5-104 Interoperability - CODESYS"
[7]: https://blog.csdn.net/weixin_42298254/article/details/149722439?utm_source=chatgpt.com "IEC 60870-5-104规约解析与实践：许继电气104master工具 ..."
