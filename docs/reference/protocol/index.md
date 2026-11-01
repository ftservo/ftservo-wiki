# 通信协议

飞特舵机的通信协议不止一种：串口总线系列（SCSCL、STS、SMS、HLS）共用 **FT-SCS 自定义协议**，SMSMB 系列使用标准 **MODBUS-RTU**，FU 系列使用 **UAVCAN**，SHC 系列使用 **CANopen**；另有把 FT-SCS 系列舵机接入 CAN 总线的转换协议。各协议的数据包格式互不相同，先按下表对号入座，再进入对应页面。本页只做协议归属与横向对照，帧格式、指令集和参数细节以各自页面为准。

## 协议总览

| 协议 | 适用系列 | 物理接口 | 详细页面 |
| --- | --- | --- | --- |
| FT-SCS 自定义协议 | SCSCL、STS、SMS、HLS | 半双工 TTL / RS-485 | [FT-SCS 自定义协议](ft-scs.md) |
| MODBUS-RTU | SMSMB | RS-485 | [MODBUS-RTU协议](modbus.md) |
| UAVCAN | FU | CAN | [UAVCAN通信协议](uavcan.md) |
| CANopen | SHC | CAN | [舵机CANOPEN完整通信协议](canopen.md) |
| CAN2.0A转FTSCS1.0 | FT-SCS 系列舵机经转换模块接入 CAN | CAN 2.0A | [CAN2.0A转FTSCS1.0 协议](can-ftscs.md) |

开发前请先根据[系列与接口](../../products/series.md)确认所用系列与协议，再核对内存表（见[内存表参数](../parameter/index.md)）。

## 应用层与字节顺序

同一个物理接口不等于同一个应用层：TTL、RS-485 和 CAN 上都不止跑一种协议，多字节字段的排列方式也随之不同。下表按协议列出各自的应用层与排列方式。

| 协议 | 适用系列 | 物理接口 | 应用层 / 官方 SDK 类 | 多字节数据排列 |
| --- | --- | --- | --- | --- |
| FT-SCS 自定义协议 | SCSCL | 半双工 TTL | `SCSCL` | 高字节在前 |
| FT-SCS 自定义协议 | STS | 半双工 TTL | `SMS_STS` | 低字节在前 |
| FT-SCS 自定义协议 | SMS | RS-485 | `SMS_STS` | 低字节在前 |
| FT-SCS 自定义协议 | HLS | 半双工 TTL | `HLSCL` | 低字节在前 |
| MODBUS-RTU | SMSMB | RS-485 | 标准 Modbus 主站，无专用类 | 寄存器地址与数据均高字节在前 |
| UAVCAN | FU | CAN | UAVCAN 指令集 | 寄存器读写 16 位大端；位置控制指令中的位置字段小端 |
| CANopen | SHC | CAN | CiA301 通信框架 + CiA402 驱动 | 按对象字典定义的数据类型解释 |
| CAN2.0A 转 FTSCS1.0 | 经转换模块接入的 FT-SCS 系列 | CAN 2.0A | 转换模块转发 FT-SCS 帧 | 随所接系列 |

- FT-SCS 内部判断字节序的依据不是系列名，而是编码器类型：电位器类高字节在前，磁编码类低字节在前，官方 SDK 的 `Host2SCS`/`SCS2Host` 序列化行为与此一致。设备在地址 2 的只读 `END` 寄存器里报告这一设定（1 = 大端，0 = 小端），读一次比按系列推断可靠。
- 一个类名可能覆盖两个系列：STS 与 SMS 都用 `SMS_STS`，接口不同但字节序相同。
- 同一条 CAN 总线上，CANopen 以对象字典（索引＋子索引）寻址，UAVCAN 以固定指令码寻址，两者的多字节排列也不通用。
- 直接处理寄存器时，调用所属应用层提供的读写接口，避免手动拼接造成高低字节颠倒。

## 内存表

不同应用层的同一地址可能具有不同含义，请进入对应页面查看：

- [SCSCL 内存表](../parameter/memory-scscl.md)
- [STS 内存表](../parameter/memory-sts.md)
- [HLS 内存表](../parameter/memory-hls.md)
- [SMS 内存表](../parameter/memory-sms.md)
- [SMSMB 内存表](../parameter/memory-smsmb.md)
- [SHC 内存表](../parameter/memory-shc.md)
- [UAVCAN 内存表](../parameter/memory-fu.md)

页面列出的地址来自官方 SDK 当前应用层头文件，适合程序对接和快速核对。型号专属的单位、量程、默认值、保护阈值和固件差异，应以该型号规格页及设备实际固件为准。

各系列的出厂波特率与可配置范围写在对应内存表页首段，本页不再重复列表。

## 开发建议

1. 先确认 TTL 或 RS-485 接口、供电范围、针序和共地。
2. 总线只连接一只舵机，先发 Ping 确认 ID 与应答通路。
3. 串口按该型号出厂值设置波特率，确认能稳定收发。
4. 读一个含义已知的寄存器，确认多字节数据的排列符合预期。
5. 写入 RAM 地址并进行低速、小位移测试。
6. 确认结果后，再修改 ID、波特率、模式和限位等持久化参数。
7. 多机控制时保证 ID 唯一，并使用独立供电和足够的线径。

!!! danger "写入前确认型号"
    不要把 SCSCL、SMS/STS 与 HLS 的内存表混用。错误写入持久化区域可能改变 ID、波特率、工作模式或保护参数，造成设备失联或意外运动。

## 官方资料

- [FTServo Arduino SDK](https://github.com/ftservo/FTServo_Arduino)
- [飞特通信协议与内存表服务页](https://www.feetechrc.com/en/letter-of-agreement.html)
- [调试板与适配器](../../tools/adapters.md)
