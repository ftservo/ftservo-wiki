# PWM 舵机入门

[返回入门路线](index.md)

本页是与[总线舵机入门](bus.md)并列的另一条路线入口，适用于正式资料确认使用 PWM 的完整型号。PWM 舵机没有可建立的通信，也没有总线 ID 与波特率，因此**上电准备与第一次动作都在本页完成**。

PWM 舵机的可编程性、参数写入方式与中位标定见下方「可编程型号：先设行程限制」；设备与软件见[调试板与适配器](../tools/adapters.md)。

## 准备物料

电源与线束、端子线见[供电与接线](wiring.md#checklist)的备料清单，本页只列 PWM 专有项。

- 一只已确认完整型号的 PWM 舵机（各型号外观与规格对照见 [PWM 系列规格](../products/datasheets/pwm.md)）
- 可输出该型号周期与脉宽的控制信号源（主控 PWM 输出或遥控接收机）

接线构成与电源容量要点见[供电与接线](wiring.md)。

## 可编程型号：先设行程限制

**本型号是否可编程，看出厂资料与型号页的标注**——型号页写「配套双模式切换板 FRS」的即属可编程，判据与工具见[调试板与适配器](../tools/adapters.md)。可编程型号先把行程限制设好再装进机构，两种工具二选一：

- `FE-FRS1-C001` 脱机按键标定：不需要电脑，起点按 L、终点按 R、确认按 P
- `FE-SCPC-C003` 连电脑，用配套上位机软件设定

中位以出厂标定为准。不可编程型号跳过这一步，行程改由控制器限制脉宽。

## 上电前拿到这些信息

| 必需信息 | 确认内容 |
| --- | --- |
| **资料** · 完整型号与工作方式 | 后缀、角度控制或转速控制、适用资料版本 |
| **物理层** · 供电与连接 | 允许输入范围、电流要求、连接器朝向、针序、共地 |
| **物理层** · 机械边界 | 允许行程、方向、清空舵机运动空间、负载状态与断电方式 |
| **信号层** · 控制信号 | 电平、周期、脉宽上下限、中位/停止值、丢信号行为（断开信号线时舵机怎么动） |

请在[产品选型](../products/index.md)找到本型号，进入型号页的「官网型号详细参数」看周期与脉宽、「资料下载与完整性」看针序等资料是否齐全。型号资料中脉宽常以 µs 给出（1 ms = 1000 µs），与本页的 ms 记法对照时先换算。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 230" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="PWM 信号时序：三档脉宽 0.5、1.5（中位与停止值）、2.5 ms，脉宽区间对应一个周期 T">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<text x="24" y="61" font-size="11.5">0.5 ms</text>
<text x="24" y="115" font-size="11.5">1.5 ms</text>
<text x="24" y="129" font-size="11.5" opacity="0.65">中位 / 停止</text>
<text x="24" y="169" font-size="11.5">2.5 ms</text>
<line x1="160" y1="70" x2="200" y2="70" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="200,70 200,44 228,44 228,70" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="228" y1="70" x2="560" y2="70" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="160" y1="124" x2="200" y2="124" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="200,124 200,98 260,98 260,124" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="260" y1="124" x2="560" y2="124" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="160" y1="178" x2="200" y2="178" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="200,178 200,152 300,152 300,178" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="300" y1="178" x2="560" y2="178" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="560" y1="70" x2="560" y2="44" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="560" y1="124" x2="560" y2="98" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="560" y1="178" x2="560" y2="152" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="200" y1="196" x2="200" y2="204" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<line x1="560" y1="196" x2="560" y2="204" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<line x1="200" y1="200" x2="560" y2="200" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<text x="380" y="194" font-size="11.5" text-anchor="middle" opacity="0.85">T（周期）</text>
<text x="24" y="222" font-size="11.5" opacity="0.65">脉宽决定位置 —— 宽度未按比例，取值以本型号资料为准</text>
</g>
</svg>
</div>

图 1（PWM · 脉宽时序）：脉宽决定位置；中位与停止值是同一档，具体数值以本型号资料为准。

## 信号从哪来

本路线没有上位机软件替你出信号，PWM 波由下列两类来源之一给出。两者的要点相同：**周期固定、只改脉宽**（占空比 = 脉宽 ÷ 周期），脉冲还要**持续重复**发送——只发一次就停，等于断开了信号线，舵机行为见『首次动作验证』第 5 步。

- **主控 PWM 输出**：Arduino、ESP32、STM32 等主控用 PWM 外设输出，周期取资料给出的数值，运行中只改脉宽。
- **遥控接收机**：航模接收机的舵机通道本身就输出舵机脉冲，**不必写程序**；接好信号线与电源线即可。接收机单通道电流能力通常有限，大功率舵机要单独供电，并与接收机共地。

无论用哪一种，信号电平与共地都要满足本型号资料的要求。

## 首次动作验证

下面 7 步分三段：**第 1~3 步空载、不驱动**——完成接线、空载与信号配置，舵机在这几步不产生动作；**第 4~6 步小幅实测**——从一次小幅偏离开始，逐一验证转向、量程、丢信号行为与脉宽上下限；**第 7 步装机**——实测全部通过后再把舵机接入机构。

1. 断电接线，主控 PWM 输出保持关闭；按正式资料确认极性、共地和信号电平。
2. 让舵机空载（卸下负载），预留可能的上电动作空间，并保证能立即切断动力电源。
3. 按已确认的周期与中位/停止值配置信号源。中位/停止值只是信号基准档：对角度控制型舵机，这个档位是**保持中位**，不是「角度归零」；对转速控制型舵机，这个档位才是**电机停止**。
4. 先输出中位/停止档确认舵机静止，再向一侧做小幅偏离，观察转向与量程是否符合资料描述。
5. 按资料确认丢信号行为并实测一次：断开信号线，观察舵机是保持、回中还是关闭输出。
6. 在资料给出的脉宽上下限内做小幅变化，记录转向、响应和异常。
7. 实测全部通过后，再把舵机接入机构——接入后信号线一旦松脱，你必须事先知道它会怎么动。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 205" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="丢信号行为对比：断开信号线后的三种常见结果——保持最后位置、回到中位或停止值、关闭输出">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="100" y="18" width="180" height="164" rx="8" fill="none" stroke="currentColor" stroke-width="1" opacity="0.3"/>
<rect x="296" y="18" width="180" height="164" rx="8" fill="none" stroke="currentColor" stroke-width="1" opacity="0.3"/>
<rect x="492" y="18" width="180" height="164" rx="8" fill="none" stroke="currentColor" stroke-width="1" opacity="0.3"/>
<text x="114" y="38" font-size="12">1 保持</text>
<text x="310" y="38" font-size="12">2 回中</text>
<text x="506" y="38" font-size="12">3 关闭输出</text>
<text x="24" y="76" font-size="11.5" opacity="0.65">SIGNAL</text>
<text x="24" y="144" font-size="11.5" opacity="0.65">OUTPUT</text>

<line x1="114" y1="78" x2="150" y2="78" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="150,78 150,62 174,62 174,78" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="174" y1="78" x2="252" y2="78" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" opacity="0.45"/>
<line x1="186" y1="56" x2="186" y2="86" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="114" y1="142" x2="252" y2="142" stroke="currentColor" stroke-width="2" opacity="0.8"/>

<line x1="310" y1="78" x2="346" y2="78" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="346,78 346,62 370,62 370,78" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="370" y1="78" x2="448" y2="78" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" opacity="0.45"/>
<line x1="382" y1="56" x2="382" y2="86" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="310" y1="132" x2="348" y2="132" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="348" y1="132" x2="348" y2="142" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="348" y1="142" x2="448" y2="142" stroke="currentColor" stroke-width="2" opacity="0.8"/>

<line x1="506" y1="78" x2="542" y2="78" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="542,78 542,62 566,62 566,78" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="566" y1="78" x2="644" y2="78" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" opacity="0.45"/>
<line x1="578" y1="56" x2="578" y2="86" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.35"/>
<line x1="506" y1="132" x2="544" y2="132" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="544" y1="132" x2="644" y2="132" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" opacity="0.45"/>
<circle cx="600" cy="142" r="9" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="594" y1="136" x2="606" y2="148" stroke="currentColor" stroke-width="2" opacity="0.8"/>

<text x="24" y="196" font-size="11.5" opacity="0.65">丢信号后的行为 —— 以本型号实测为准</text>
</g>
</svg>
</div>

图 2（PWM · 丢信号行为）：断开信号线后常见的三种结果（保持／回中／关闭输出）；实测到哪一种就按哪一种处理。

## 程序里怎么给信号

不管哪块主控、哪个平台，程序要做的都是同一件事：**在固定周期内输出一段与目标位置对应的脉冲，并持续重复**。PWM 舵机不接收指令也不回读状态——控制是开环的，位置到没到只能靠观察或外部传感器确认。这也是它不需要 SDK 的原因：没有协议，就没有需要封装的库。

程序里只有两个量要设定，两者都取自本型号资料：

- **周期**：脉冲重复的间隔。常见约 20 ms、脉宽 0.5–2.5 ms（中位约 1.5 ms）可作理解与初值的参照；各型号取值不一致，正式取值以本型号资料为准。
- **脉宽**：中位/停止值与上下限；运行中改脉宽就是改位置。

主控侧只要能产生稳定的周期脉冲即可，用哪个外设或库按你的平台选（多数平台自带舵机库，如 Arduino 的 Servo 库，或直接用主控的定时器 PWM 输出）。任何库都要先用它覆盖的周期与脉宽范围对照本型号资料，再决定能不能用。

还有一个容易忽略的时序点：主控上电、复位或程序启动的瞬间可能还没有脉冲输出，这段空档等同于断开信号线——舵机会按第 5 步的丢信号行为动作。接入机构前，先空载实测一次完整的启动过程。

## 完成后应有的记录

记录型号及后缀、控制器与工具链、供电、针序图版本、实际周期/脉宽、丢信号行为、空载结果、停止方式与日期。其他型号或通用库的默认值，不能作为本型号的验证记录。PWM 型号的验证记录留在本页，不并入总线 SDK 流程；改用总线型号时从[总线舵机入门](bus.md)重新开始。

## 下一步

- [故障排查](../troubleshooting.md#pwm)
- [结构与装配](../mechanical/index.md)
