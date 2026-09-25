# Crestron 驱动说明

[English](README.en.md)

> **驱动版本** v1.0（预发布，尚未在真实处理器 / 播放器上运行验证）
> **适用处理器** Crestron **4 系列**
> **适用米悦型号**（待确认 —— 本仓库未记录已验证的型号列表；协议与米悦 Control4 驱动 / Home Assistant 集成一致，理论上覆盖同一批 UPnP/SOAP 固件的机型）
> **SIMPL Windows / SIMPL+ 最低版本**（待确认 —— 仓库中没有记录）
> **编译环境** `Crestron.SimplSharp.SDK.Library` 2.21.274、.NET 8 SDK 或 Visual Studio 2022（仅编译机需要，处理器本身不需要装 .NET 8）

米悦(MiYue)背景音乐播放器的 Crestron 4 系列驱动，通过播放器的 **UPnP/SOAP** 接口
(MiyueLibrary / MiyueQueue / MiyueAudioSource / MiyueSystem / MiyueSensor / MiyueGroup +
标准 AVTransport / RenderingControl) 通信,协议行为与米悦 Control4 驱动、Home Assistant
集成保持一致。驱动由三部分组成:纯逻辑核心(不依赖 Crestron SDK,已用单元测试验证)、
SIMPL# 库(Crestron 适配层)、两个 SIMPL+ 模块(播放器控制 + 触摸屏列表浏览)。

> ⚠️ **在生产项目中使用前请务必阅读第 10 节「已知限制」**。本驱动尚未在真实的 4 系列
> 处理器和真实米悦播放器上联调过,`.usp` 也从未被 SIMPL+ 编译器编译过。首次导入时预留
> 排错时间。

---

## 目录

1. [兼容性](#1-兼容性)
2. [需要的文件](#2-需要的文件)
3. [导入与编译步骤](#3-导入与编译步骤)
4. [设置 IP 地址](#4-设置-ip-地址)
5. [Offline 排查](#5-offline-排查)
6. [信号说明](#6-信号说明)
7. [触摸屏列表接线示例](#7-触摸屏列表接线示例)
8. [场景调用](#8-场景调用)
9. [TTS 播报](#9-tts-播报)
10. [多房间同步组](#10-多房间同步组)
11. [中文显示与编码参数](#11-中文显示与编码参数)
12. [已知限制](#12-已知限制)
13. [相关文档](#13-相关文档)

---

## 1. 兼容性

| 项目 | 要求 |
| --- | --- |
| Crestron 处理器 | **4 系列**(SIMPL# / SIMPL+ 用户模块架构;非 4 系列处理器不支持) |
| SIMPL Windows / SIMPL+ 版本 | **(待确认)** —— 仓库中没有针对具体版本验证的记录 |
| 处理器固件版本 | **(待确认)** |
| 米悦播放器型号 | **(待确认)** —— 参照 Control4 / Home Assistant 集成支持的型号范围,尚未在本驱动上逐一验证 |
| 编译机环境 | Windows + **.NET 8 SDK**(或 Visual Studio 2022)+ `Crestron.SimplSharp.SDK.Library` 2.21.274,用于生成 `.clz` |

### 各文件的验证状态(务必先读)

本驱动是在没有 SIMPL Windows / SIMPL+ 编译器的环境下开发的,以下几项在正式项目中使用前
**必须**由持有 SIMPL+ 授权的工程师在 Windows 上完成验证:

| 文件 | 状态 | 需要做什么 |
| --- | --- | --- |
| `MiYue.Crestron.clz` | 已用真实 Crestron SDK 2.21.274 编译,但**从未在 4 系列主机和真实播放器上跑过** | 在测试环境里先跑通一台播放器,确认 HTTP 传输、定时器、SIMPL+ 回调、UTF-16 字符串都正常,再上生产项目 |
| `MiYue Player v1.0.usp` `MiYue Browser v1.0.usp` | **从未被 SIMPL+ 编译器编译过**(手写文本文件) | 在 SIMPL+ 中打开,`Build > Save and Compile`,根据编译器报错逐一修正 |
| `MiYue Player.umc` | 参照一份真实 SIMPL Windows 4.02 宏文件的文本格式生成,但**宏参数定义(DefineArguments)的对象格式未知,当前是空的** | 按第 12 节「重建用户宏」的步骤在 SIMPL Windows 里手工补上参数定义,或直接不用宏,改为在程序里直接拖入 `MiYue Player v1.0` |

---

## 2. 需要的文件

| 文件 | 作用 | 放置位置 |
| --- | --- | --- |
| `MiYue.Crestron.clz` | SIMPL# 库:全部网络通信、SOAP 报文解析、轮询与状态机逻辑。两个 `.usp` 通过 `#USER_SIMPLSHARP_LIBRARY "MiYue.Crestron"` 加载它 | SIMPL Windows 程序目录,或全局 **User Modules** 目录(与下面两个 `.usp` 放在一起,处理器才能解析引用) |
| `MiYue Player v1.0.usp` | 播放器控制模块:一台米悦播放器对应一个实例(播放/音量/进度/音源/情景/同步组等) | SIMPL+ 程序库或用户模块目录 |
| `MiYue Browser v1.0.usp` | 触摸屏列表浏览模块:收藏 / 歌单 / 榜单 / 电台 / 当前队列 / 情景的分页列表。需要与某个 `MiYue Player v1.0` 实例配对(相同 IP) | 同上 |
| `MiYue Player.umc` | 把 `MiYue Player v1.0` 连同其参数打包成的用户宏,便于成套复制(**当前宏参数为空,见上表**) | SIMPL Windows 的 **User Macro** 目录 |

`.clz` 由源码编译得到,不在仓库里直接提供成品;见下一节的编译步骤。

---

## 3. 导入与编译步骤

1. **编译 SIMPL# 库**(Windows,装有 .NET 8 SDK 或 Visual Studio 2022):

   ```
   dotnet build src/MiYue.Crestron/MiYue.Crestron.csproj -c Release
   ```

   产出 `src/MiYue.Crestron/bin/Release/net472/MiYue.Crestron.clz`。这个 `.clz` 是自包含的
   (核心逻辑代码已直接编译进同一个程序集),处理器上不需要额外安装 netstandard 运行库。

2. 把 `MiYue.Crestron.clz` 与两个 `.usp` 一起复制到 SIMPL Windows 程序目录(或 User Modules
   目录)。

   ![搜索并添加 SIMPL# 库/模块](README.assets/import-search-library.png)
   <!-- 需要截图:SIMPL Windows 中搜索/浏览到 MiYue.Crestron.clz 和两个 .usp 并添加到程序库的界面 -->

3. 分别用 **SIMPL+** 打开两个 `.usp`,目标平台选 **4 系列**,执行
   `Build > Save and Compile`。

   > ⚠️ 这两个 `.usp` 是手写的、从未被编译器实际编译过(见第 1 节的验证状态表)。请把编译器
   > 报出的每一条错误/警告都修正掉 —— 单元测试只保证了 `#DEFINE_CONSTANT` 编号与 C# 端一致、
   > 模块调用的每个方法/委托在 SIMPL# 外观类里存在、文件是纯 ASCII,并不能替代真正的编译。

   ![SIMPL+ 编译结果](README.assets/simplplus-compile-result.png)
   <!-- 需要截图:SIMPL+ 编译两个 .usp 后的输出/错误列表窗口 -->

4. 在 SIMPL Windows 中,给每台播放器拖入一个 `MiYue Player v1.0`;需要触摸屏列表时,
   再拖入 `MiYue Browser v1.0`,并把它的 `Player_IP_Address` 参数设为**同一台**播放器
   对应的 `MiYue Player v1.0` 的 IP。

   ![Player 模块参数属性页](README.assets/player-parameters.png)
   <!-- 需要截图:MiYue Player v1.0 的 Parameters 属性页,能看到 IP_Address / Poll_Interval /
        Volume_Step / Debug_Mode / Unicode_Text 五个参数 -->

5. 程序整体的字符串编码:程序设为 `Unicode_Text=1`(UTF-16)才能正常显示中文歌名/歌手名;
   ASCII 编码的工程把两个模块的 `Unicode_Text` 参数都设为 `0`,模块改为发送 UTF-16LE
   字节串(与旧版米悦 Control4 模块相同的做法)。详见第 11 节。

6. 需要调试时把 `Debug_Mode` 设为 `1`,模块会在处理器控制台打印带 `[MiYue]` 前缀的日志;
   出错时同时写入处理器的 ErrorLog。

7. 运行单元测试验证核心逻辑(任何操作系统均可,不需要真实设备,也不需要 SIMPL+):

   ```
   dotnet test tests/MiYue.Core.Tests
   ```

---

## 4. 设置 IP 地址

在 `MiYue Player v1.0` 的 `IP_Address` 参数里填入米悦播放器的局域网 IP;HTTP 端口
(49495~49520)由驱动自动探测,不需要手工填写。

> **必须给播放器做 DHCP 保留地址或 ARP/IP 绑定,不要在播放器本机上设置固定 IP。**
> 播放器固件在每次重启后 UPnP 服务监听的端口会漂移(pupnp 的已知问题),驱动依赖
> `description.xml` 里的控制地址自动跟随;但如果播放器的 IP 本身发生变化,驱动并不会
> 自己重新发现设备,只能等下一次手动 `Reconnect` 或重启处理器程序。

`MiYue Browser v1.0` 不单独连接播放器,它的 `Player_IP_Address` 参数必须填**同一程序内**
某个 `MiYue Player v1.0` 实例正在使用的 IP,浏览模块借用该实例已经建立的连接。

IP 填写完成后,观察 `Online_Fb` 是否变高,`Status_Fb` 会给出中英双语的连接状态文字
(如"已连接 / Online ... " 或 "未找到设备 / Not found at ... (retry in N s)")。

---

## 5. Offline 排查

`Status_Fb` / `Last_Error_Fb` 是首选的排查入口;二者都是中英双语文字。以下按优先级列出常见
原因:

1. **VLAN 划分** —— 处理器与播放器不在同一网段/VLAN 时,`description.xml` 的探测请求可能被
   路由策略拦截或产生额外延迟。首选把两者放在同一个不做 VLAN 划分的网段。
2. **AP 隔离 / 客户端隔离** —— 米悦播放器与处理器之间如果隔着做了客户端隔离的无线 AP,
   两者互相看不到,必须关闭隔离。
3. **网络延迟 / 丢包** —— 驱动的探测请求超时是 **2 秒**、正式 SOAP 请求超时是 **6 秒**
   (超时后另有 10 秒宽限期由看门狗判定"传输丢失"),网络质量差会导致频繁掉线重连。
4. **端口范围 49495–49520** —— 播放器的 UPnP HTTP 服务监听端口从 **49495** 起,每次重启会
   缓慢上漂(最高到 49520,pupnp 文件描述符泄漏导致),驱动会依次探测这个区间、优先尝试上次
   成功的端口。**这个范围内的 TCP 端口不能被防火墙/ACL 挡住**。
5. **离线判定与重连节奏** —— 连续 **3 次**传输失败(而不是单次超时)才会判为离线;判定离线
   后会以 **5 / 15 / 30 / 60 秒**的退避间隔依次重试端口探测,命中一次就恢复在线并把该端口
   记为"上次成功端口"。**该端口只保存在内存里**,处理器程序重启或重新加载后会从 49495
   重新探测(最多探测 26 个端口,每个 2 秒超时,即最坏情况下约 52 秒才能重新连上)。
6. 老款固件在从机角色下会隐藏 MediaRenderer 服务(HTTP 404),此时音量/静音读取会暂停约
   10 个轮询周期后自动重试,**这不会被判定为离线**,是正常现象。

> **提交故障时请附上完整的网络拓扑图**(处理器、播放器、交换机、AP 的品牌型号与连接关系),
> 并注明 `Status_Fb` / `Last_Error_Fb` 当时显示的文字,否则很难远程定位问题。

---

## 6. 信号说明

### 6.1 模块参数

| 模块 | 参数 | 说明 | 取值范围 | 默认值 |
| --- | --- | --- | --- | --- |
| Player | `IP_Address` | 播放器 IP | 字符串 | — |
| Player | `Poll_Interval` | 状态轮询周期(秒) | 1..60 | 3 |
| Player | `Volume_Step` | `Vol_Up`/`Vol_Down` 每次步进 | 1..20 | 5 |
| Player / Browser | `Debug_Mode` | 1 = 处理器控制台输出诊断日志(`[MiYue] ...`) | 0/1 | 0 |
| Player / Browser | `Unicode_Text` | 1 = 按 UTF-16 字符串发送;0 = 按 UTF-16LE 字节串发送(ASCII 编码工程用) | 0/1 | 1 |
| Browser | `Player_IP_Address` | 要浏览的 `MiYue Player v1.0` 实例的 IP(必须同程序内存在) | 字符串 | — |
| Browser | `Page_Size` | 每页行数,需与触摸屏列表的行数一致 | 1..20 | 10 |

### 6.2 播放器模块(MiYue Player v1.0)

数字输入除注明为"电平"外均为**脉冲、上升沿有效**。

| 分组 | 信号 | 类型 | 方向 | 说明 |
| --- | --- | --- | --- | --- |
| 连接 / 诊断 | `Refresh` | D | 输入 | 重新发送全部输出并重读设备一次 |
| 连接 / 诊断 | `Reconnect` | D | 输入 | 立即重新探测端口(不等退避计时) |
| 连接 / 诊断 | `Online_Fb` | D | 输出 | 已连接到播放器 |
| 连接 / 诊断 | `Port_Fb` | A | 输出 | 当前使用的 HTTP 端口(49495..49520) |
| 连接 / 诊断 | `Status_Fb` | S | 输出 | 连接状态文字(中/英),供面板显示 |
| 连接 / 诊断 | `Last_Error_Fb` | S | 输出 | 最近一次命令出错的说明文字 |
| 播放控制 | `Play` `Pause` `Play_Pause` `Stop` | D | 输入 | AVTransport Play/Pause/Stop;`Play_Pause` 按当前状态二选一 |
| 播放控制 | `Next_Track` `Previous_Track` | D | 输入 | AVTransport Next/Previous;收音机/AUX/SPDIF/DLNA 投放等场景下会被忽略,看 `Can_Skip_Fb` |
| 播放控制 | `Playing_Fb` `Paused_Fb` `Stopped_Fb` | D | 输出 | 当前传输状态(TRANSITIONING 时保持上一个状态不变) |
| 播放控制 | `Can_Skip_Fb` | D | 输出 | 上/下一首当前是否可用 |
| 播放控制 | `Transport_State_Fb` | S | 输出 | 原始传输状态文字(PLAYING / PAUSED_PLAYBACK / STOPPED / … / OFFLINE) |
| 音量 | `Vol_Up` `Vol_Down` | D(电平) | 输入 | 按下先走一步,持续按住每 400 ms 再走一步(步进量 = `Volume_Step`);音量未知时忽略 |
| 音量 | `Volume_Set` | A | 输入 | 设置音量,0..100 |
| 音量 | `Volume_Set_Raw` | A | 输入 | 设置音量,0..65535(给带原始滑条的面板用) |
| 音量 | `Mute_On` `Mute_Off` `Mute_Toggle` | D | 输入 | 静音控制 |
| 音量 | `Volume_Fb` | A | 输出 | 当前音量,0..100 |
| 音量 | `Volume_Raw_Fb` | A | 输出 | 当前音量,0..65535 |
| 音量 | `Muted_Fb` | D | 输出 | 是否静音 |
| 进度 | `Seek_Seconds` | A | 输入 | 在当前曲目内定位(秒) |
| 进度 | `Position_Fb` `Duration_Fb` | A | 输出 | 当前位置 / 总时长(秒);播放中每秒在两次轮询之间插值 |
| 进度 | `Progress_Raw_Fb` | A | 输出 | 位置进度条原始值,0..65535 |
| 进度 | `Position_Text_Fb` `Duration_Text_Fb` | S | 输出 | 位置 / 时长文字(m:ss) |
| 正在播放 | `Title_Fb` `Artist_Fb` `Album_Fb` | S | 输出 | 曲目信息;歌手取 `upnp:artist`,取不到时退回 `dc:creator`(安卓固件) |
| 正在播放 | `Cover_URL_Fb` | S | 输出 | 封面图片 URL,可直接接面板动态图片 |
| 正在播放 | `Queue_Index_Fb` | A | 输出 | 当前队列序号,**1 起**;0 = 无队列或来自外部音源 |
| 正在播放 | `Queue_Total_Fb` | A | 输出 | 当前队列曲目总数 |
| 播放模式 | `Mode_Normal` `Mode_Repeat_All` `Mode_Repeat_One` `Mode_Shuffle` | D | 输入 | 设为对应播放模式 |
| 播放模式 | `Mode_Cycle` | D | 输入 | 顺序切换 NORMAL → REPEAT_ALL → REPEAT_ONE → SHUFFLE → NORMAL |
| 播放模式 | `Mode_Normal_Fb` `Mode_Repeat_All_Fb` `Mode_Repeat_One_Fb` `Mode_Shuffle_Fb` | D | 输出 | 当前播放模式(互斥) |
| 播放模式 | `Play_Mode_Fb` | S | 输出 | 当前播放模式文字 |
| 音源 / 外部输入 | `Source_Music` `Source_SPDIF` `Source_Bluetooth` `Source_AUX` | D | 输入 | 切换音源(`SelectSource`);切到 Music 会关闭外部输入,但不会自动续播队列 |
| 音源 / 外部输入 | `Input_SPDIF_On/Off` `Input_Bluetooth_On/Off` `Input_AUX_On/Off` | D | 输入 | 打开/关闭对应外部输入(`SetInputOpen`);**安卓固件是异步的**,可能延迟十几秒才在反馈上体现,只发一次即可,不要重复按 |
| 音源 / 外部输入 | `Source_Music_Fb` `Source_SPDIF_Fb` `Source_Bluetooth_Fb` `Source_AUX_Fb` | D | 输出 | 当前激活的音源 |
| 音源 / 外部输入 | `Has_SPDIF_Fb` `Has_Bluetooth_Fb` `Has_AUX_Fb` | D | 输出 | 该硬件输入是否存在(不同型号配置不同) |
| 音源 / 外部输入 | `Source_Fb` | S | 输出 | 当前音源文字 |
| 音源 / 外部输入 | `Bluetooth_Status_Fb` | A | 输出 | 蓝牙状态原始值(`GetExternalInputs.BluetoothStatus`) |
| 投流 | `Play_URL` | S | 输入 | 投放一个流媒体 URL;本机若为同步组从机,会自动改投给组长 |
| 情景 | `Scene[1..16]` | D | 输入 | 执行设备上第 n 个已启用的情景(名称见 `Scene_Name[n]`);情景只做**执行**,驱动不提供编辑功能 |
| 情景 | `Scene_Execute` | S | 输入 | 用情景 id、名称或触发码执行情景 |
| 情景 | `Scene_Count_Fb` | A | 输出 | 设备上已启用的情景数量 |
| 情景 | `Scene_Name[1..16]` | S | 输出 | 对应槽位的情景名称(未使用的槽位为空) |
| TTS | `TTS_Text` | S | 输入 | 播报文字(`PlayTTS` 请求永远带 1..100 的显式音量,避免老固件收到空/0 音量后永久静音) |
| TTS | `TTS_Volume` | A | 输入 | 播报音量,1..100;0 = 使用当前播放音量(当前音量也是 0 时用 30) |
| TTS | `TTS_To_Group` | D(电平) | 输入 | 为高电平时,播报会同时发给本机所在同步组的**每一个**成员 |
| 同步组 | `Group_Become_Master` | D | 输入 | 让本机成为同步组主机 |
| 同步组 | `Group_Leave` | D | 输入 | 退出所在同步组;若退出后组内成员会少于 2 台,则解散整个组 |
| 同步组 | `Group_Dissolve` | D | 输入 | 对组内每一台成员分别执行 LeaveGroup |
| 同步组 | `Group_Join_Master` | S | 输入 | 填**本程序内**另一台播放器的 IP:本机作为从机加入它的组 |
| 同步组 | `Group_Add_Slave` | S | 输入 | 填**本程序内**另一台播放器的 IP:把它加入本机的组 |
| 同步组 | `Group_Master_Fb` `Group_Slave_Fb` | D | 输出 | 当前在组内的角色(来自 `GetGroupInfo`) |
| 同步组 | `Grouped_Fb` | D | 输出 | 处于一个 ≥2 台的组中,或本机是从机 |
| 同步组 | `Group_Busy_Fb` | D | 输出 | 有一个同步组操作正在进行(此时不要重复下发组命令) |
| 同步组 | `Group_Member_Count_Fb` | A | 输出 | 组内成员数量 |
| 同步组 | `Group_Role_Fb` `Group_Master_IP_Fb` `Group_ID_Fb` | S | 输出 | 角色 / 组长 IP / 组 ID 文字 |
| 同步组 | `Group_Members_Fb` | S | 输出 | 组员名称列表,组长在前,逗号分隔(仅统计本程序内的播放器) |
| 设备信息 | `Device_Name_Fb` `Model_Fb` `Firmware_Fb` `UDN_Fb` | S | 输出 | 设备名称 / 型号 / 固件版本 / UPnP UDN |

### 6.3 触摸屏列表浏览模块(MiYue Browser v1.0)

| 分组 | 信号 | 类型 | 方向 | 说明 |
| --- | --- | --- | --- | --- |
| 打开列表 | `List_Liked` `List_Songlists` `List_Boards` `List_Radios` `List_Queue` `List_Scenes` | D | 输入 | 分别打开"收藏 / 自建歌单 / 榜单 / 电台 / 当前队列 / 情景"列表,回到第 1 页 |
| 打开列表 | `List_Title_Fb` | S | 输出 | 当前列表标题 |
| 打开列表 | `Player_Found_Fb` | D | 输出 | `Player_IP_Address` 对应的 Player 模块存在且在本程序内 |
| 导航 | `Back` | D | 输入 | 从歌单/榜单的曲目列表返回上一级 |
| 导航 | `Can_Back_Fb` | D | 输出 | 当前是否可以返回上一级 |
| 导航 | `Refresh` | D | 输入 | 重新读取当前页 |
| 导航 | `Busy_Fb` | D | 输出 | 正在读取数据(用于遮罩/loading 提示) |
| 翻页 | `Page_Next` `Page_Prev` `Page_First` | D | 输入 | 下一页 / 上一页 / 回到第一页 |
| 翻页 | `Goto_Page` | A | 输入 | 跳到第 n 页(1 起) |
| 翻页 | `Has_Prev_Page_Fb` `Has_Next_Page_Fb` | D | 输出 | 是否存在上一页/下一页 |
| 翻页 | `Page_Fb` `Page_Count_Fb` | A | 输出 | 当前页码(1 起)/ 总页数 |
| 翻页 | `Items_On_Page_Fb` | A | 输出 | 当前页的行数,接列表的 "Set Number of Items" |
| 翻页 | `Total_Items_Fb` | A | 输出 | 当前列表的总条目数 |
| 播放 / 选择 | `Item_Select[1..20]` | D | 输入 | 按下本页第 n 行:曲目列表 → 用整份列表 `ReplaceQueue` 并从该曲开始播放;歌单/榜单 → 打开其曲目;当前队列 → `SeekToTrack`;情景 → `ExecuteSensor` |
| 播放 / 选择 | `Item_Clicked` | A | 输入 | 与 `Item_Select[n]` 等价,适配 Smart Graphics 列表的 "Item Clicked" 反馈 |
| 播放 / 选择 | `Play_All` | D | 输入 | 从第 1 首播放整个列表(当前队列列表:回到第 1 首) |
| 播放 / 选择 | `Item_Is_Current[1..20]` | D | 输出 | 仅当前队列列表下有效:本页第 n 行是否正在播放 |
| 行内容 | `Item_Text[1..20]` | S | 输出 | 行主标题(曲目名 / 歌单名 / 电台名 / 情景名) |
| 行内容 | `Item_Sub[1..20]` | S | 输出 | 行副标题(歌手,或歌单/榜单的曲目数) |
| 行内容 | `Item_Icon[1..20]` | S | 输出 | 行封面图 URL,可直接接面板动态图片 |
| 状态 | `Status_Fb` | S | 输出 | 状态提示文字(中/英) |

---

## 7. 触摸屏列表接线示例

面板上放一个 Smart Graphics **Subpage Reference List**,行数与 `Page_Size` 一致(默认 10),
每行放一个按钮、两行文字、一个动态图片:

```
按钮 List_Liked / List_Songlists / List_Queue ...   → Browser 同名数字输入
列表 "Set Number of Items"        (模拟) ← Items_On_Page_Fb
列表第 n 行 按钮按下               (数字) → Item_Select[n]   或   列表 "Item Clicked" → Item_Clicked
列表第 n 行 文字 1                 (串行) ← Item_Text[n]
列表第 n 行 文字 2                 (串行) ← Item_Sub[n]
列表第 n 行 图片 URL                (串行) ← Item_Icon[n]
列表第 n 行 高亮                   (数字) ← Item_Is_Current[n]
上一页 / 下一页按钮 → Page_Prev / Page_Next,可见性 ← Has_Prev_Page_Fb / Has_Next_Page_Fb
返回按钮 → Back,可见性 ← Can_Back_Fb;标题 ← List_Title_Fb;页码 ← Page_Fb / Page_Count_Fb
```

正在播放页:`Title_Fb` / `Artist_Fb` 接文字,`Cover_URL_Fb` 接动态图片 URL,
`Progress_Raw_Fb` 接进度条,`Volume_Raw_Fb` 接音量滑条显示(滑条输出接回
`Volume_Set_Raw`),`Can_Skip_Fb` 控制上/下一首按钮的可用状态。

![触摸屏列表属性配置](README.assets/panel-list-properties.png)
<!-- 需要截图:Smart Graphics Subpage Reference List 的属性面板,能看到 Number of Items /
     每行 Serial Join / Digital Join 的配置 -->

![触摸屏运行效果 - 正在播放页](README.assets/panel-now-playing.png)
<!-- 需要截图:面板运行时的正在播放页面(标题/歌手/封面/进度条/音量) -->

![触摸屏运行效果 - 列表浏览页](README.assets/panel-browse-list.png)
<!-- 需要截图:面板运行时的歌单/收藏列表浏览页面,含翻页按钮 -->

---

## 8. 场景调用

情景(Scene)只能**执行**,不支持在本驱动里新建或编辑情景 —— 与 Home Assistant 集成一致
(HA 已经去掉了情景编辑功能),情景本身仍需要在米悦 App 或播放器上预先配置好并启用。

- `MiYue Player v1.0` 提供 `Scene[1..16]` 共 16 个直连按钮,按下即执行设备上**第 n 个已启用**
  的情景;对应名称在 `Scene_Name[n]` 上,配合面板按钮标签动态命名。
- 设备上启用的情景数量反映在 `Scene_Count_Fb`;超过 16 个时,后面的用 `Scene_Execute`
  (串行输入,填情景 id、名称或设备的触发码)或 `MiYue Browser v1.0` 的 `List_Scenes`
  列表(带分页,`Item_Select[n]` 执行对应情景)调用。
- 情景轮询周期为 30 秒(或在拓扑变化时立即刷新),名称/数量的变化会自动反映到
  `Scene_Name[n]` / `Scene_Count_Fb`,不需要手动 `Refresh`。

![情景按钮与 Scene_Name 反馈](README.assets/scene-buttons.png)
<!-- 需要截图:面板上场景按钮及其动态命名效果(按钮文字接 Scene_Name_Fb) -->

---

## 9. TTS 播报

- 把要播报的文字写到 `TTS_Text`(串行输入)即可触发一次播报,不需要额外的"执行"信号。
- `TTS_Volume`(模拟输入,1..100)设置播报音量;填 0 表示使用**当前播放音量**,如果当前
  音量也是 0 则使用 **30**。驱动发给设备的 `PlayTTS` 请求**永远带一个 1..100 的显式音量**,
  这是刻意为之 —— 部分老固件收到空音量或 0 音量后会永久静音,不会自行恢复。
- 播报期间设备会短暂把传输状态汇报成 PLAYING,驱动内部会忽略紧随 TTS 之后的 **2 个轮询
  周期**,避免面板短暂显示"正在播放"或打断正常的暂停/停止状态判断。
- `TTS_To_Group`(数字输入,**电平**,不是脉冲)为高电平时,后续的 `TTS_Text` 会同时发给
  本机所在同步组的**每一个成员**(设备没有"组内广播"这个动作,只能逐台调用 `PlayTTS`)。
  正常单播报只需要保持这个信号为低电平。

---

## 10. 多房间同步组

同步组语义与 Home Assistant 集成保持一致(HA `group.py`),**只能在同一个 SIMPL 程序内**
的播放器之间编排:

- `Group_Join_Master`(串行输入,填另一个 `MiYue Player v1.0` 实例的 IP)让本机作为从机
  加入该 IP 所在组;`Group_Add_Slave`(串行输入,填 IP)则是把对方拉进本机的组。填的 IP
  **必须是本程序里某个 `MiYue Player v1.0` 实例正在使用的 IP**,否则驱动无法编排 —— 组员
  名单也只统计本程序内能看到的播放器,米悦 App 里配置的组仍然会被每台播放器各自的
  `GetGroupInfo` 轮询看到,但不在本程序内的组员不会出现在 `Group_Members_Fb` 里。
- 内部编排顺序:先读主机的权威 `GetGroupInfo`(GroupID / MulticastAddr / MasterIp),对
  **主机自己**先下发 `SetGroupConfig(..., Role=Master)`,再依次对每个从机下发同样的
  GroupID / MulticastAddr / 主机自己的 IP、`Role=Slave`;下发完成后等待约 **900 ms**
  (设备内部异步生效),再重新读取 `GetGroupInfo` 确认 —— SOAP 调用成功不代表组已经生效。
  组操作期间 `Group_Busy_Fb` 保持高电平,所有组命令都会排队执行、不会被丢弃,不需要等
  `Group_Busy_Fb` 变低再点下一步,但避免同时对同一批设备连续点多个组命令。
- `Group_Leave` 退出所在组;如果退出后组内剩余成员会不足 2 台,则会对**所有**剩余成员
  执行 `LeaveGroup`,整组解散(不会保留一个"单人组")。`Group_Dissolve` 直接对组内每一台
  下发 `LeaveGroup`。
- 命令语义与 HA 一致:普通的播放/暂停/音量等命令始终发给**被按下的那台设备本身**,
  只有 `Play_URL` 会在本机是从机时自动改投给组长。安卓固件的 `SeekToTrack` 会把从机拉出
  同步组,所以**从机的上/下一首**只在 Linux 固件报告 `CurrentIndex = -105`(同步从机哨兵值)
  时才允许执行,其余情况下 `Can_Skip_Fb` 会保持低电平。
- 老款固件的从机可能隐藏 MediaRenderer 服务(HTTP 404),此时该台设备的音量/静音读数会
  暂停约 10 个轮询周期后再重试,这是预期行为,不代表离线。

---

## 11. 中文显示与编码参数

- 每个模块都有一个 `Unicode_Text` 参数:整段程序按 **UTF-16** 处理字符串时(SIMPL Windows
  工程属性里的 `Unicode_Text=1`),把两个模块的 `Unicode_Text` 参数都设为 **1**,歌名、
  歌手名、场景名等中文文本会正常显示。
- 如果工程是 **ASCII** 编码(`Unicode_Text=0`),把模块参数也设为 **0**:模块会改为发送
  **UTF-16LE 字节串**,这与米悦旧版 Control4 模块的处理方式相同,面板端需要按同样的方式
  解码/显示。**两处的 `Unicode_Text` 设置必须一致**,否则中文会变成乱码或空白。
- `Cover_URL_Fb` / `Item_Icon[1..20]` 直接是可访问的图片 URL 字符串,接到面板"动态图片"
  的 URL 属性即可,不需要额外转码。
- 本地曲库(NAS/U 盘)在部分固件上返回的元数据带有 GBK 编码残留,核心库内置了自动修复
  逻辑,正常情况下不需要面板或用户做任何处理;如果发现个别曲目标题仍然显示异常,请连同
  `Status_Fb` / `Last_Error_Fb` 当时的文字一起反馈。

---

## 12. 已知限制

- **同步组只能在同一 SIMPL 程序内的播放器之间编排**,`Group_Join_Master` /
  `Group_Add_Slave` 填的 IP 必须对应本程序里的一个 `MiYue Player v1.0` 实例。
- **从机上的普通命令发给从机本身**,只有 `Play_URL` 改投组长;安卓从机的
  `SeekToTrack` 会把它拉出组,因此从机的上/下一首只在 Linux 固件报告 `-105` 时才允许。
- **上次成功连接的端口只保存在内存里**,处理器程序重启/重新加载后会从 49495 重新探测
  (最多 26 次,每次 2 秒超时)。
- **SOAP 请求不会自动重发**,连续 3 次传输失败才判定离线并触发重新探测。
- **未实现**:收藏/取消收藏、本地曲库(歌手/专辑/文件夹)与 NAS/DMS 浏览、闹钟、情景
  编辑、基于旧版 TCP 协议的语音文件播放。这些均是 Home Assistant 集成本身也未提供的
  能力,按仓库的既定原则(以 HA 行为为准)未在本驱动中实现。
- **每台播放器同一时刻最多 2 个在途 SOAP 请求**,轮询绝不重叠;轮询周期看门狗 60 秒、
  单次请求看门狗 16 秒(6 秒请求超时 + 10 秒宽限)。
- **以下三项尚未在真实环境验证**(见第 1 节):`MiYue.Crestron.clz` 未上过 4 系列真机;
  两个 `.usp` 从未被 SIMPL+ 编译器编译过;`MiYue Player.umc` 的宏参数定义为空。

### 重建用户宏(如果 `.umc` 打不开,或缺少参数定义)

1. 在 SIMPL Windows 中选择 `File → New User Macro`。
2. 在 Logic 里放入 `MiYue Player v1.0`。
3. 在 Argument Definition 里按第 6.2 节表格的顺序,依次加入全部输入、输出信号和 5 个参数
   (`IP_Address` `Poll_Interval` `Volume_Step` `Debug_Mode` `Unicode_Text`),并与模块上
   同名的引脚逐一连接;模块的每个参数填入对应的宏参数(`#IP_Address` 等)。
4. 另存为 `MiYue Player.umc`。

`.usp` 改动后,可以运行 `python macro/gen_umc.py` 重新生成这个文本文件的骨架(宏参数定义
部分仍然需要手工在 SIMPL Windows 里补齐)。

![用户宏图标与引脚](README.assets/macro-icon.png)
<!-- 需要截图:重建完成后 MiYue Player.umc 在 SIMPL Windows 程序树里的图标,以及展开后的
     输入/输出引脚列表 -->

---

## 13. 相关文档

- [刷机说明](../../firmware/flashing-guide.md) —— 米悦播放器固件升级步骤
- 协议层细节(SOAP 参数、契约差异)请联系米悦技术支持获取内部资料

---

## 交付说明中列出的「待确认」事项汇总

以下内容在本仓库(代码、`.usp`、`.umc`、`README.md`、`CLAUDE.md`、`tests/`)中找不到依据,
文档中均已标注为「(待确认)」,请技术支持在发布前补充:

1. 本驱动已验证支持的米悦播放器具体型号(参照 Control4/HA 支持的型号列表,但未在本驱动上
   逐一验证)。
2. 播放器要求的最低固件版本号。
3. SIMPL Windows / SIMPL+ 的最低版本要求。
4. Crestron 4 系列处理器的最低固件版本要求。
