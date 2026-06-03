# DX-CT01-A 4G Cat.1 DTU 对接文档

版本：v0.1  
整理日期：2026-06-02  
适用对象：DX-CT01-A/B 4G+BLE 模块，当前开发板为 CT01-A 宽压供电版本  

## 1. 资料来源

本文件根据以下资料和本机实测结果整理：

| 类型 | 文件 |
| --- | --- |
| 模块技术手册 | `/Users/zebo/Downloads/DX-CT01-A资料包 20250725/01 模块技术手册/DX-CT01_模块技术手册.pdf` |
| SIM 流量示例 | `/Users/zebo/Downloads/DX-CT01-A资料包 20250725/02 模块功能应用指导/DX-CT01_SIM卡流量操作示例.pdf` |
| UART/AT 指令指导 | `/Users/zebo/Downloads/DX-CT01-A资料包 20250725/02 模块功能应用指导/DX-CT01-A&B_串口UART_应用指导.pdf` |
| TCP/UDP/HTTP 测试地址 | `/Users/zebo/Downloads/DX-CT01-A资料包 20250725/03 模块测试工具/TCP&UDP&HTTP 测试网址.txt` |
| AD/PADS 封装和原理图库 | `/Users/zebo/Downloads/DX-CT01-A资料包 20250725/04 模块‌硬件资料/` |

## 2. 模块概览

DX-CT01-A&B 是 4G Cat.1 + BLE 二合一模块，支持 BLE、TCP、UDP、HTTP、MQTT 等协议。模块尺寸为 `28mm x 34mm x 11.6mm`，硬件接口包含 UART、SIM 卡接口和 4G 天线接口。

型号差异：

| 型号 | 供电范围 | 典型供电 |
| --- | --- | --- |
| DX-CT01-A | 5-16V | 5V |
| DX-CT01-B | 3.3-4.5V | 3.8V |

关键射频能力：

| 项目 | 参数 |
| --- | --- |
| 蜂窝网络 | LTE Rel-13 Cat.1bis |
| 频段 | B1/B3/B5/B8/B34/B38/B39/B40/B41 |
| 发射功率 | 23dBm ±2dB |
| 天线接口 | IPEX，50ohm |
| 推荐 4G-FPC 天线 | 700-960/1700-2700MHz，5dBi，IPEX |
| BLE | Bluetooth 5.2，默认名称 `CT01` |

## 3. 当前开发板实测状态

当前电脑识别到开发板 USB 转串口：

| 项目 | 实测值 |
| --- | --- |
| macOS 串口 | `/dev/cu.wchusbserial110` |
| USB 桥 | WCH/CH340，Vendor `0x1A86`，Product `0x7523` |
| 串口参数 | `115200 8N1` |
| AT 通信 | `AT` 返回 `OK` |
| 模块回包 | `LYNQ_L511CN_2C` |
| 固件版本 | `L511CN_2Cv04.01b04.00` |
| SIM 状态 | `AT+ICCID` 已返回 ICCID |
| 注册状态 | `AT+CEREG?` 返回 `+CEREG: 0,1`，已注册本地网络 |
| 小区状态 | LTE Online，中国移动 `460-00`，Band 8 |
| 信号质量 | `AT+CSQ` 返回 `+CSQ: 23,99`，信号较好 |
| 数据链路 | `AT+NETOPEN?` 返回 `+NETOPEN:1` |
| DNS/Ping | `www.qq.com` 解析和 ping 成功 |
| TCP 实测 | `AT+TCPNUM=0,"45.79.112.203",4242` 成功，`AT+CIPSEND=0,5` 发送 `hello` 成功 |
| MQTT 实测 | `broker.emqx.io:1883` 连接成功，订阅/发布/回环接收成功 |
| GPS/GNSS 实测 | 室内 90 秒未定位；窗边复测 38 秒获得有效定位，约 `30.2452,119.9326` |
| BLE 实测 | 串口 AT 查询正常，蓝牙名 `CT02`，地址 `88db100009fa`，广播 `+BLEADV=1` |

注意：当前固件不支持通用 `AT+CIPOPEN` 建连命令，返回 `ERROR=104`。按 DX-CT01 UART 文档，TCP/UDP 建连应使用 `AT+TCPNUM`、`AT+TCPCONN`、`AT+UDPNUM`、`AT+UDPCONN`。

补充实测：资料示例中的 `112.125.89.8:45210/45230/45651` 当前返回 `ERROR=202`，属于服务器连接失败；换用公网 TCP echo 服务 `tcpbin.com:4242` 后 `AT+TCPNUM`、`AT+CIPSEND`、`AT+CIPCLOSE` 均验证通过。

GPS/GNSS 补充实测：`AT+MGPSC?` 初始为 `+MGPSC: 0`；执行 `AT+MGPSC=1` 返回 `OK` 后持续输出 NMEA。首次室内 90 秒采样中 `GNRMC` 状态为 `V`，`GNGGA` fix quality 为 `0`，卫星数 `00`，未获得有效经纬度。将 GPS/北斗天线放到窗边后复测，38 秒获得有效定位：`GNRMC` 状态为 `A`，`GNGGA` fix quality 为 `1`，卫星数 `04`，HDOP `4.46`，经纬度约 `30.2452,119.9326`。测试结束后已执行 `AT+MGPSC=0` 关闭 GPS 输出。

BLE 补充实测：通过串口执行 `AT+BLENAME` 返回 `+BLENAME=CT02`，`AT+LADDR` 返回 `+LADDR=88db100009fa`，`AT+BLEADV` 返回 `+BLEADV=1`，`AT+BLUFISEND` 返回 `+BLUFISEND=0`；再次执行 `AT+BLEADV=1` 返回 `OK`，说明模块侧 BLE AT 命令、蓝牙地址读取和广播开关均正常。macOS 侧 CoreBluetooth 临时扫描器未拿到系统蓝牙状态回调，`system_profiler SPBluetoothDataType` 也返回 controllerInfo 为空，因此电脑侧空中扫描未形成有效结论。建议用手机 BLE 扫描工具或资料包 APP 搜索 `CT02` 继续确认空中广播和连接。

## 4. 硬件对接

### 4.1 供电

CT01-A 的 `VIN` 为主电源输入，范围 `5-16V`，推荐 `5V`。网络较差时射频会以最大功率发射，电源需要至少 `1.2A` 电流能力。

CT01-B 的 `VBAT` 范围 `3.3-4.5V`，推荐 `3.8V`，同样需要至少 `1.2A` 电流能力。

硬件注意事项：

- 电压过低可能无法正常开机。
- 电压过高或上电过冲可能永久损坏模块。
- 电源走线要短、粗，靠近模块放置足够的低 ESR 储能电容。
- LTE 天线必须接好再做弱网、联网、MQTT 稳定性测试。

### 4.2 UART 接线

模块默认 UART 参数：

```text
115200 bps, 8 data bits, no parity, 1 stop bit
命令结束符：CRLF，即 \r\n
AT 命令字符建议全部大写
```

主控 MCU 对接时：

| 主控侧 | 模块侧 | 说明 |
| --- | --- | --- |
| TXD | RX | 主控发送到模块 |
| RXD | TX | 模块发送到主控 |
| GND | GND | 必须共地 |
| GPIO 可选 | EN | 模块异常时复位用 |
| GPIO 可选 | DTR | 低功耗唤醒控制 |

### 4.3 EN 与 DTR

`EN` 是硬件使能/复位输入，低电平有效。拉低 `EN` 持续 `1s` 后释放可使模块使能重启。该脚对干扰敏感，建议走线尽量短并包地，仅在模块无响应等紧急情况下使用。

`DTR` 默认高电平，用于低功耗唤醒控制：

- `AT+PWRM=1`：正常工作模式，模块不进入低功耗。
- `AT+PWRM=0`：允许低功耗。
- BLE 未连接且 DTR 为高电平时进入低功耗。
- DTR 为低电平时退出低功耗。
- 低功耗模式下串口不可用。

### 4.4 SIM 卡和指示灯

模块支持 `1.8V/3.0V` SIM 自动检测，开发板卡槽为 Nano SIM。

网络状态灯含义：

| LED 状态 | 模块状态 |
| --- | --- |
| 熄灭 | 关机 |
| 常亮 | SIM 卡未识别 |
| 64ms 亮 / 800ms 灭 | 未注册网络 |
| 64ms 亮 / 3000ms 灭 | 已注册网络 |

SIM 流量查询/充值：微信搜索“大夏龙雀通信专家”，进入“拿样攻略”，选择“4G 数传流量充值”。流量查询通常约有 3 小时延迟，充值叠加包月末清零。

## 5. 上电和基础调试流程

建议每次上电后按以下顺序确认：

```text
AT
ATI
AT+ICCID
AT+CEREG?
AT+CSQ
AT+MDNSGIP=baidu.com
AT+MPING=baidu.com,1
```

判断标准：

| 步骤 | 命令 | 正常响应 |
| --- | --- | --- |
| AT 通信 | `AT` | `OK` |
| 模块信息 | `ATI` | 返回 Manufacturer/Model/Revision/IMEI |
| SIM 识别 | `AT+ICCID` | `+ICCID:<iccid>` |
| 网络注册 | `AT+CEREG?` | `<stat>` 为 `1` 或 `5` |
| 信号质量 | `AT+CSQ` | `<rssi>` 不为 `99`，一般大于 `10` 更稳 |
| DNS | `AT+MDNSGIP=baidu.com` | 返回域名对应 IP |
| Ping | `AT+MPING=baidu.com,1` | 最终 `+MPING:3,<sent>,<recv>,<lost>,...`，`recv>0` |

`AT+ICCID` 返回 `+CME ERROR: 10` 表示模块未识别到 SIM 卡，需要检查卡方向、卡托接触、SIM 是否启用。

`AT+CEREG?` 的 `<stat>` 含义：

| stat | 含义 |
| --- | --- |
| 0 | 未注册，且不尝试搜索 |
| 1 | 已注册，本地网络 |
| 2 | 未注册，正在尝试注册 |
| 3 | 注册被拒绝 |
| 4 | 未知状态 |
| 5 | 已注册，漫游网络 |

## 6. APN 和数据链路

国内使用时，资料说明 APN 配置步骤通常可省略。如需配置，可使用：

```text
AT+QICSGP=1,1,"","",""
```

中国移动物联网卡可尝试：

```text
AT+QICSGP=1,1,"CMIOT","",""
```

当前开发板实测时，数据链路已经打开：

```text
AT+NETOPEN?
+NETOPEN:1
OK
```

说明：`AT+NETOPEN?`、`AT+NETOPEN` 属于当前固件可用的诊断/联网命令，但 DX-CT01 UART 文档里的协议示例主要从 `AT+QICSGP` 后直接进入 TCP/UDP/MQTT/HTTP 命令。

## 7. TCP 对接流程

资料包给出的 TCP/UDP 测试网址：

```text
TCP&UDP 测试网址：http://netlab.luatos.com/
HTTP 测试网址：https://httpbin.org/
```

当前实测可用的 TCP echo 服务：

```text
tcpbin.com:4242
45.79.112.203:4242
```

实测命令：

```text
AT+MDNSGIP=tcpbin.com
AT+TCPNUM=0,"45.79.112.203",4242
AT+CIPSEND=0,5
hello
AT+CIPCLOSE=0
```

实测关键响应：

```text
+MDNSGIP:tcpbin.com,45.79.112.203
+CIPOPEN: SUCCESS,0
+CIPSEND:SUCCESS,0,5,5
+CIPCLOSE: SUCCESS,0
```

TCP 单连接流程：

```text
AT+QICSGP=1,1,"","",""
AT+TCPNUM=0,"112.125.89.8",45210
AT+CIPSEND=0
```

收到提示符 `>` 后发送业务数据，例如：

```text
222
```

正常返回示例：

```text
OK
+CIPSEND:SUCCESS,0,3,3
```

关闭连接：

```text
AT+CIPCLOSE=0
```

TCP 透传模式：

```text
AT+QICSGP=1,1,"","",""
AT+TCPCONN="112.125.89.8",45210
```

进入透传后可持续收发数据。退出透传发送 `+++`，注意没有 `\r\n`。退出后可发送 `ATO` 重新进入透传。

## 8. UDP 对接流程

UDP 单连接/单包发送：

```text
AT+QICSGP=1,1,"","",""
AT+UDPNUM=0,"112.125.89.8",44539,5
```

收到提示符 `>` 后发送长度匹配的数据：

```text
55555
```

正常返回示例：

```text
OK
+CIPSEND:SUCCESS,0,5,5
```

UDP 透传模式：

```text
AT+UDPCONN="112.125.89.8",45210
```

退出透传同样发送无结束符的 `+++`。

## 9. MQTT 对接流程

公开测试服务器示例：

```text
broker.emqx.io:1883
```

当前实测参数：

```text
Client ID: DX_CT01_1780415997
Topic: dxct01/test/1780415997
Message: hello_mqtt_1780415997
Broker DNS: broker.emqx.io -> 35.172.255.228
```

实测完整回包：

```text
>>> AT+MQTTSTATU
+MQTTSTATU: 0

OK

>>> AT+MDISCONNECT
OK

>>> AT+MQTTCLIENT="DX_CT01_1780415997"
OK

>>> AT+MIPSTART="broker.emqx.io",1883,3
OK

>>> AT+MCONNECT=1,60
OK

+MCONNECT: SUCCESS

>>> AT+MQTTSTATU
+MQTTSTATU: 1

OK

>>> AT+MSUB="dxct01/test/1780415997",0
OK

>>> AT+MPUB="dxct01/test/1780415997",0,0,"hello_mqtt_1780415997"
OK

+MPUB: SUCCESS
+MSUB: "dxct01/test/1780415997",21 bytes,"hello_mqtt_1780415997"

>>> AT+MQTTSTATU
+MQTTSTATU: 1

OK

>>> AT+MDISCONNECT
OK

>>> AT+MQTTSTATU
+MQTTSTATU: 0

OK
```

实测结论：

- `AT+MIPSTART` 在当前固件上仅返回 `OK`，未单独观察到 `+MIPSTART: SUCCESS`；后续 `AT+MCONNECT` 返回 `+MCONNECT: SUCCESS`，说明 MQTT 服务器连接建立成功。
- `AT+MSUB` 返回 `OK`，订阅成功。
- `AT+MPUB` 返回 `+MPUB: SUCCESS`，发布成功。
- 发布到同一订阅 topic 后收到 `+MSUB: ... "hello_mqtt_1780415997"`，说明下行接收也正常。
- 连接后 `AT+MQTTSTATU` 为 `1`，断开后为 `0`。

无账号密码的最小流程：

```text
AT+QICSGP=1,1,"","",""
AT+MQTTCLIENT="DX_CT01_${IMEI_OR_RANDOM}"
AT+MIPSTART="broker.emqx.io",1883,3
AT+MCONNECT=1,60
AT+MQTTSTATU
```

订阅与发布：

```text
AT+MSUB="phone",0
AT+MPUB="4G",0,0,"hello world"
AT+MUNSUB="phone"
AT+MDISCONNECT
```

需要账号密码时，在连接前设置：

```text
AT+MQTTACC="USER","PASSWORD"
```

MQTT 版本参数：

| version | 协议 |
| --- | --- |
| 3 | MQTT 3.1 |
| 4 | MQTT 3.1.1 |

连接状态：

```text
AT+MQTTSTATU
```

返回：

| 状态 | 含义 |
| --- | --- |
| `+MQTTSTATU:0` | 未建立连接 |
| `+MQTTSTATU:1` | 已建立连接 |

注意：如果反复出现 `+MQTT:RECONNECT`，文档建议更换 MQTT Client ID。上线产品中 Client ID 应保证唯一，推荐使用 `产品前缀 + IMEI`。

## 10. HTTP 对接流程

资料中的 HTTP 示例使用明文 HTTP 80 端口：

```text
AT+QICSGP=1,1,"","",""
AT$HTTPSERVE=1
AT$HTTPPARA=http://httpbin.org/get,80
AT$HTTPACTION=0
AT$HTTPSERVE=0
```

小数据 POST：

```text
AT+QICSGP=1,1,"","",""
AT$HTTPSERVE=1
AT$HTTPPARA=http://httpbin.org/post,80
AT$HTTPRQH=Content-Length,10
AT$HTTPDATAEX=10,"ABCDE12345"
AT$HTTPACTION=3
AT$HTTPSERVE=0
```

大数据 POST：

```text
AT$HTTPSERVE=1
AT$HTTPPARA=http://httpbin.org/post,80
AT$HTTPRQH=Content-Length,10
AT$HTTPRQH=Connection,keep-alive
AT$HTTPACTION=1
AT$HTTPDATA=5
ABCDE
AT$HTTPDATA=5
12345
AT$HTTPDATA=0
AT$HTTPSEND
AT$HTTPSERVE=0
```

说明：测试地址文件写的是 `https://httpbin.org/`，但 UART 指导中的命令示例使用 `http://httpbin.org/...` 和端口 `80`。若业务必须使用 HTTPS，需要另行确认当前固件的 TLS/证书命令支持情况。

## 11. 自动回连模式

模块支持 TCP/UDP/MQTT 回连。设置回连模式后模块会自动重启，后续上电恢复后自动连接服务器。

| 模式 | 命令 | 含义 |
| --- | --- | --- |
| 0 | `AT+SIMPLEMODE=0` | 正常模式 |
| 1 | `AT+SIMPLEMODE=1` | TCP 回连 |
| 2 | `AT+SIMPLEMODE=2` | UDP 回连 |
| 3 | `AT+SIMPLEMODE=3` | MQTT 回连 |

TCP 回连示例：

```text
AT+SIMPLEMODE=1
AT+TCPCONN="112.125.89.8",45210
```

MQTT 回连示例：

```text
AT+SIMPLEMODE=3
AT+MQTTCLIENT="DX_CT01_${IMEI_OR_RANDOM}"
AT+MIPSTART="broker.emqx.io",1883,3
AT+MCONNECT=1,60
AT+MSUB="phone0",0
```

## 12. BLE 简要对接

默认 BLE 参数：

| 项目 | 默认值 |
| --- | --- |
| BLE 名称 | `CT01` |
| Service UUID | `FFE0` |
| NOTIFY/WRITE UUID | `FFE1` |
| WRITE UUID | `FFE2` |

常用命令：

```text
AT+BLENAME
AT+BLENAME=NEW_NAME
AT+LADDR
AT+BLEADV
AT+BLEADV=1
AT+BLUFISEND
AT+BLUFISEND=1
```

`AT+BLUFISEND=1` 进入 BLE 透传模式后，退出方式为发送无结束符的 `+++`。

当前串口侧 BLE 实测回包：

```text
>>> AT+BLENAME
+BLENAME=CT02

>>> AT+LADDR
+LADDR=88db100009fa

>>> AT+BLEADV
+BLEADV=1

>>> AT+BLUFISEND
+BLUFISEND=0

>>> AT+BLEADV=1
OK
```

手机侧验证建议：

1. 使用资料包中的“大夏龙雀”手机 APP，或任意 BLE 扫描工具。
2. 搜索设备名 `CT02`。
3. 连接后确认服务 UUID `FFE0`，特征 UUID `FFE1/FFE2`。
4. 如需测试 BLE 透传，再执行 `AT+BLUFISEND=1`；退出透传发送无结束符 `+++`。

## 13. 主控软件建议

### 13.1 串口驱动

主控侧建议实现一个 AT 命令状态机：

1. 发送命令前清空接收缓冲。
2. 命令统一以 `\r\n` 结束。
3. 等待 `OK`、`ERROR`、`ERROR=<err>`、`+CME ERROR:<err>` 或业务异步回调。
4. 对 MQTT/TCP/UDP 等命令保留较长超时，例如 `10-30s`。
5. 对 `>` 数据提示符单独处理，进入数据发送状态。
6. 透传模式下不要自动追加 `\r\n` 到 `+++`。

### 13.2 推荐初始化流程

```text
AT
ATI
AT+PWRM=1
AT+ICCID
AT+CEREG?
AT+CSQ
AT+QICSGP=1,1,"","",""
AT+MDNSGIP=baidu.com
AT+MPING=baidu.com,1
```

### 13.3 业务连接流程

普通上报业务推荐 MQTT：

```text
AT+MQTTCLIENT="DX_CT01_${IMEI}"
AT+MQTTACC="${USERNAME}","${PASSWORD}"
AT+MIPSTART="${HOST}",${PORT},4
AT+MCONNECT=1,60
AT+MSUB="${DOWN_TOPIC}",0
AT+MPUB="${UP_TOPIC}",0,0,"${PAYLOAD}"
```

若服务端只支持裸 TCP：

```text
AT+TCPNUM=0,"${HOST_OR_IP}",${PORT}
AT+CIPSEND=0,${LEN}
${PAYLOAD}
AT+CIPCLOSE=0
```

## 14. 常见错误和排查

| 现象/错误 | 含义 | 排查方向 |
| --- | --- | --- |
| `AT` 无响应 | 串口不通或模块未运行 | 检查串口号、波特率、TX/RX 交叉、供电、DTR/低功耗 |
| `+CME ERROR: 10` | SIM 卡未识别 | 检查 SIM 方向、卡托接触、SIM 是否启用 |
| `AT+CEREG?` 返回 `0,0` | 未注册网络 | 检查天线、SIM 套餐、信号、供电电流能力 |
| `AT+CEREG?` 返回 `0,3` | 注册被拒绝 | 检查 SIM 是否欠费/禁用、是否允许当前网络 |
| `AT+CSQ` 返回 `99,99` | 无信号或未知 | 检查天线、位置、模块射频状态 |
| `ERROR=104` | 指令错误 | 命令不支持或格式不符合当前固件 |
| `ERROR=103` | 参数数据异常 | 检查参数数量、引号、范围 |
| `ERROR=151` | AT 指令超时 | 拉长超时，确认网络命令是否还在执行 |
| `ERROR=202` | 服务器连接失败 | 检查 DNS、服务器地址、端口、防火墙、APN |
| `ERROR=203` | MQTT 长消息未按时发送指定长度 | 确认 `MPUBEX` 长度和实际发送字节一致 |
| `ERROR=902` | 网络已开启 | 数据网络已打开，不一定是故障 |
| HTTP `ERROR 202` | 网络子系统不可用 | 先 `AT$HTTPSERVE=0`，再 `AT$HTTPSERVE=1` 重启 HTTP 服务 |
| HTTP `315` | 连接服务器失败 | 检查 URL、端口、DNS、服务器可达性 |

## 15. 联调验收清单

硬件：

- CT01-A 使用稳定 `5V` 供电，电源能力不低于 `1.2A`。
- MCU 与模块 UART 交叉连接并共地。
- LTE IPEX 天线连接可靠，天线远离强干扰源。
- SIM 卡插入方向正确，卡托接触可靠。
- EN 仅用于异常复位，DTR 低功耗逻辑明确。

基础通信：

- `AT` 返回 `OK`。
- `ATI` 可读到模块信息和 IMEI。
- `AT+ICCID` 可读到 ICCID。
- `AT+CEREG?` 为 `0,1` 或 `0,5`。
- `AT+CSQ` 的 rssi 不为 `99`。

联网：

- `AT+MDNSGIP=baidu.com` 可解析 IP。
- `AT+MPING=baidu.com,1` 有响应。
- TCP 使用 `AT+TCPNUM` 成功建立连接。
- UDP 使用 `AT+UDPNUM` 成功发送。
- MQTT 使用 `AT+MIPSTART` + `AT+MCONNECT` 成功连接。
- HTTP GET 可收到 `$HTTPRECV`。

服务端：

- MQTT Client ID 唯一。
- 上行/下行 topic 命名固定。
- 保活时间、重连策略、QoS、遗嘱消息策略明确。
- 业务 payload 长度和编码明确，建议 JSON 或二进制 TLV 二选一，不混用。

## 16. 后续建议

1. `AT+TCPNUM` TCP 测试已完成：公网 TCP echo 服务连接、发送、关闭均成功。
2. MQTT 测试已完成：`MIPSTART/MCONNECT/MSUB/MPUB/MQTTSTATU` 完整回包已记录在第 9 节。
3. 如果产品端需要 HTTPS 或 TLS MQTT，需继续确认固件是否开放 TLS/证书相关 AT 命令。
4. 若要做低功耗产品，需单独验证 `AT+PWRM=0`、DTR 唤醒、电流和 BLE 连接状态之间的关系。
