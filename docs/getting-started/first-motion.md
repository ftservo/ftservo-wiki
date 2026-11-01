# 第一次运动

[返回入门路线](index.md) · [总线舵机入门](bus.md)

本页适用于已确认应用层的总线舵机，从**通信已建立**开始：上电顺序、PING 确认与记录 ID/波特率见[总线舵机入门](bus.md)。本页的目标：动作能停、输出能关闭，并留下记录，才算通过。

首次动作按应用层各走一张示例图：TTL / RS-485 型号发送写指令帧（图 2），Modbus-RTU 型号写单个寄存器（图 3），**CAN / FU 系列**用 UAVCAN 调试助手（图 4，通信设置见[总线舵机入门](bus.md#can-fu)）；也可以运行对应 SDK 自带的示例。PWM 舵机没有可建立的通信，其首次动作验证在 [PWM 舵机入门](pwm.md) 一页完成。

## 安全步骤

1. 让舵机空载（卸下负载），并清空舵机运动空间。
2. 确认型号与 ID 就是要控制的那只。
3. 先读取当前位置，不要一上来就把目标位置设到离当前位置很远的地方。
4. 设定较低速度（仅当该型号支持这些寄存器，是否支持见该系列[内存表参数](../reference/parameter/index.md)）。
5. 目标位置只偏移一个很小的量。
6. 观察电流、温度、声音和反馈；异常时立即断开动力电源。
7. 验证关闭输出的方法，再逐步扩大运动范围。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 180" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="小幅偏移示意：从当前位置只偏移很小一段（角度或位置计数两种单位），并在目标位置与行程上限之间留出机械余量">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<line x1="120" y1="96" x2="560" y2="96" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="120" y1="90" x2="120" y2="102" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="560" y1="90" x2="560" y2="102" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="120" y="120" font-size="11.5" text-anchor="middle" opacity="0.85">行程下限</text>
<text x="560" y="120" font-size="11.5" text-anchor="middle" opacity="0.85">行程上限</text>

<circle cx="424" cy="96" r="5" fill="none" stroke="currentColor" stroke-width="2" opacity="0.9"/>
<circle cx="470" cy="96" r="5" fill="currentColor" opacity="0.9"/>
<text x="424" y="58" font-size="11.5" text-anchor="middle" opacity="0.85">当前</text>
<text x="470" y="58" font-size="11.5" text-anchor="middle" opacity="0.85">目标</text>

<line x1="432" y1="78" x2="462" y2="78" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<polygon points="428,78 436,74 436,82" fill="currentColor" opacity="0.6"/>
<polygon points="466,78 458,74 458,82" fill="currentColor" opacity="0.6"/>
<text x="480" y="82" font-size="11.5" opacity="0.85">小幅</text>

<line x1="470" y1="146" x2="560" y2="146" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<line x1="470" y1="141" x2="470" y2="151" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<line x1="560" y1="141" x2="560" y2="151" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<text x="515" y="163" font-size="11.5" text-anchor="middle" opacity="0.85">机械余量</text>
<text x="24" y="163" font-size="11.5" opacity="0.65">角度模式为度，位置模式为计数</text>
</g>
</svg>
</div>

图 1（安全步骤 · 小幅偏移示意）：空心圈是当前位置、实心圈是目标位置；只走一小段，并给目标位置与行程上限之间的机械余量留出空间。

![串口调试助手 UartAssist：串口设置区选好参数并已打开（按钮显示红色「关闭」），数据接收区有上一页 PING 的应答，数据发送区填入写指令帧 FF FF 01 09 03 2A 00 08 64 00 E8 03 71](../assets/images/uartassist/uartassist-write-move.webp){ .ft-wiring-photo }

图 2（TTL / RS-485 总线 · 发送写指令帧）：打开 UartAssist（与[总线舵机入门](bus.md)同一工具）。

1. 串口设置区选对串口号（图中 COM21）、波特率、校验位 NONE、数据位 8、停止位 1、流控制 NONE，与[总线舵机入门](bus.md)里验证连接时用的一致。
2. 点「打开」，按钮随即变成红色「关闭」，表示串口已占用；**发送前确认舵机动力电源已接好**（串口本身不供电）。
3. 在「数据发送」区填入写指令 WRITE DATA 帧 `FF FF 01 09 03 2A 00 08 64 00 E8 03 71`，点「发送」。
4. 该帧基于 [HLS 内存表](../reference/parameter/memory-hls.md) 写成：`03` 为写数据指令（WRITE DATA），`2A` 为起始地址 0x2A（「目标位置」），随后从该地址起连续写入 6 个字节——`00 08` 为目标位置 0x0800、`64 00` 为目标电流 0x0064、`E8 03` 为运行速度 0x03E8（每个 16 位寄存器低字节在前），`71` 为校验和；三个寄存器在内存表中恰好连续（0x2A / 0x2C / 0x2E）。**HLS 型号这三个寄存器要一起写：只写目标位置、不给目标电流与运行速度，舵机不会动作。**
5. 「数据接收」区收到应答帧、且舵机转动，第一次运动即成功。接收区上方的 `FF FF 01 02 00 FC` 是上一页 PING 的应答。
6. 目标值只偏移一小段。**型号不是 HLS 时，按自己型号的内存表改写地址与数据**，帧结构与校验和算法见[FT-SCS自定义协议](../reference/protocol/ft-scs.md)。

![串口调试助手 UartAssist 的 Modbus 调试面板：协议类型 Modbus-RTU、从机设备 ID 0x01、功能号 06 写单个寄存器、寄存器地址 0x80、寄存器数据 4095，生成报文 01 06 00 80 0F FF CD 92，数据接收区为同帧回显](../assets/images/uartassist/uartassist-modbus-write-move.webp){ .ft-wiring-photo }

图 3（Modbus-RTU · 发送写指令帧）：「自动应答」→「Modbus调试」面板的入口见[总线舵机入门](bus.md)图 6~图 8，此处从面板填参数开始：

1. 协议类型选 **Modbus-RTU**；**功能号选 06 写单个寄存器**。
2. **从机设备 ID 号**＝舵机 ID（图中 0x01，即默认站号）。
3. **寄存器地址**填 0x80——[SMSMB 内存表](../reference/parameter/memory-smsmb.md)的「目标位置」。
4. **寄存器数据**填想写入的值：图中 4095，即让舵机转动到 4095 的位置。
5. 点「更新」，「生成报文」区生成十六进制帧 `01 06 00 80 0F FF CD 92`，复制到「数据发送」区点「发送」——**发送前确认舵机动力电源已接好**（串口本身不供电）。
6. 「数据接收」区收到应答帧、且舵机转动，第一次运动即成功；06 写单个寄存器的应答是原帧回显，所以图中收、发两区是同一帧。
7. Modbus 的地址与数据都是**高字节在前**（0x0080 写作 `00 80`、4095 写作 `0F FF`），与图 2 的 FT-SCS 帧正好相反；寄存器地址与取值范围以 [SMSMB 内存表](../reference/parameter/memory-smsmb.md) 为准。

![UAVCAN 调试助手：电机操作区选中「单电机位置指令」，滑块右移使「目标」值变为 2730，反馈区仍在回传位置与状态](../assets/images/uavcan/uavcan-assistant-move.webp){ .ft-wiring-photo }

图 4（CAN / FU 系列 · 发送位置指令）：在 UAVCAN 调试助手里完成第一次运动，通信设置见[总线舵机入门](bus.md#can-fu)：

1. 「电机操作」区选「单电机位置指令」，填好通道与 NODE(舵机)，保持勾选「扭矩输出」。
2. **只把滑块挪一小段**（或在「目标」填一个邻近值后点「设置」），舵机随即转到该位置值。
3. 反馈区里的「目标」是你要求的值、「位置」是舵机回读的值。
4. **取消勾选「扭矩输出」即停止驱动**。
5. 图中数值均为示例，以本型号资料为准。

## 位置值不是通用角度

上面图 2、图 3 两个示例分属不同型号与应用层——图 2 是 FT-SCS 的 HLS、图 3 是 Modbus-RTU 的 SMSMB；地址、字节序、取值范围都不同，**只能照自己型号的内存表写，示例之间不可互抄**（CAN 示例图 4 同理）。

不同系列可能采用不同位置分辨率、中心值、范围和方向编码。 `0`、`512`、`2048` 或 `4095` 等位置值不能脱离具体型号内存表解释；部分型号（如 UAVCAN 系列）使用**有符号计数**，位置值会出现负数。把角度转换成位置值之前，先确认：

- 有效原始位置范围（是否为有符号计数、负数代表哪一端）
- 一圈或额定行程对应的计数
- 多圈/连续旋转模式
- 方向位或有符号速度的表达方式
- 机械软限位和零位

换算前先查该系列[内存表参数](../reference/parameter/index.md)中**目标位置**与**当前位置**的寄存器地址、单位与读写权限；各系列地址结构互不通用，不要把某个系列的数值直接套到另一型号。

**常见形态之一（只作参照，不能当通用公式）**——部分型号的行程取 `0`–`4095`、单位约 0.088 度，即 **0–4095 对应约 0–360°**（中位 2048 约 180°）。其他系列的记法并不相同，例如：

- SCSCL 系列的目标位置是 `0`–`1023`「步」
- UAVCAN 系列是 `-8192`~`8192`（1 = 0.02197 度，对应输出轴 ±180°）

具体取值范围与单位见该系列内存表的「目标位置」一行（[内存表参数](../reference/parameter/index.md)）。

!!! warning "校准或设零位前先关闭输出"
    设置零位/中位或做校准前，先发送停止或关闭输出指令让舵机处于**自由状态**，再手动找中位并写入持久化参数；带力状态下校准会引入偏置。各系列对应的中位/零位校准位与写法见该系列内存表（[内存表参数](../reference/parameter/index.md) 目录）——SHC、SMSMB 称「中位设置」，UAVCAN 称「零位校准」。

## 完成后应有的记录

在[总线舵机入门](bus.md)的记录基础上追加：当前位置值基准、速度与加速度设置、关闭输出与停止方法、空载结果、异常与日期。换用其他型号或固件版本时重新验证，不沿用本次记录。

## 下一步

- [协议与参数](../reference/index.md)
- [SDK 总览](../sdk/index.md)
- [FT-SCS自定义协议](../reference/protocol/ft-scs.md)：写指令帧的结构与校验和算法，图 2 帧的完整出处
- [故障排查](../troubleshooting.md)
- [结构与装配](../mechanical/index.md)
