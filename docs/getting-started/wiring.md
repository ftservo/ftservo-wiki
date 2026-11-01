# 供电与接线

[返回入门路线](index.md)

本页是[总线舵机入门](bus.md)与 [PWM 舵机入门](pwm.md)两条路线**共用的物理层**：先认接口，再接线，最后才通电。具体工艺与参数一律以该型号资料为准（若已选定参考型号，页面顶部的「当前参考型号」横幅即查表入口；未选定时先在[产品选型](../products/index.md)找到该型号，再进型号页的「资料下载与完整性」查看）。

## 备料清单 {#checklist}

下面列出两条路线共用的备料，路线专有项在表内注明；型号相关参数一律以资料为准。

| 物料 | 要点 |
| --- | --- |
| 电源 | 电压落在该完整型号范围内；电流按「同时动作数量 × 单机峰值需求」估算并留余量；USB 口不承担动力供电 |
| 线束与端子线 | 与舵机接口匹配，长度按布局预留；过细、过长或接触不良会造成压降与通信错误 |
| 调试板或控制器 | 总线路线用匹配的 USB 调试板，PWM 路线用主控 PWM 输出或遥控接收机（见[调试板与适配器](../tools/adapters.md)） |
| 上位机与驱动（总线路线） | 串口调试助手 [UartAssist](https://gitee.com/ftservo/fddebug/blob/master/UartAssist.zip)（上位机＝电脑上的调试软件，进入下载页点「下载」）与调试板驱动 |
| 参数设定工具（PWM 路线，可选） | 仅可编程型号需要，用于写入参数（行程限制等）；工具与做法见 [PWM 舵机入门](pwm.md) |
| 可选：万用表、限流电源 | 上电前后测电压与极性；首次空载可用限流电源，限流值不能低到一启动就跌压 |

第一次上电只接一只舵机，接法与检查见下文。

## 接口归类

先看型号前缀确定所属系列与控制接口（见[系列与接口](../products/series.md)），再数线束交叉复核；本节只列常见的几类接口与线束，实际接口形态与针序、线序以实物与随附图纸为准。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 215" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="四类接口的线束构成：TTL 总线 3 线（信号、V+、GND）、RS-485 总线 4 线（A、B、V+、GND）、PWM 3 线（信号、V+、GND）、CAN 总线 3 线（CAN_H、CAN_L、GND；电源正由同接头 Vcc 针接入）">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif">
<text x="24" y="40" font-size="13" fill="currentColor">TTL 总线</text>
<text x="24" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 线</text>
<line x1="24" y1="82" x2="80" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="86" font-size="11.5" fill="currentColor" opacity="0.9">SIGNAL</text>
<line x1="24" y1="104" x2="80" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="108" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="24" y1="126" x2="80" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="190" y="40" font-size="13" fill="currentColor">RS-485 总线</text>
<text x="190" y="58" font-size="11.5" fill="currentColor" opacity="0.65">4 线</text>
<line x1="190" y1="82" x2="246" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="86" font-size="11.5" fill="currentColor" opacity="0.9">A</text>
<line x1="190" y1="104" x2="246" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="108" font-size="11.5" fill="currentColor" opacity="0.9">B</text>
<line x1="190" y1="126" x2="246" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="130" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="190" y1="148" x2="246" y2="148" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="152" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="356" y="40" font-size="13" fill="currentColor">PWM</text>
<text x="356" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 线</text>
<line x1="356" y1="82" x2="412" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="86" font-size="11.5" fill="currentColor" opacity="0.9">SIGNAL</text>
<line x1="356" y1="104" x2="412" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="108" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="356" y1="126" x2="412" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="522" y="40" font-size="13" fill="currentColor">CAN 总线</text>
<text x="522" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 线</text>
<line x1="522" y1="82" x2="578" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="86" font-size="11.5" fill="currentColor" opacity="0.9">CAN_H</text>
<line x1="522" y1="104" x2="578" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="108" font-size="11.5" fill="currentColor" opacity="0.9">CAN_L</text>
<line x1="522" y1="126" x2="578" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>
<text x="522" y="154" font-size="11" fill="currentColor" opacity="0.65">电源正由同接头 Vcc 针接入</text>

<text x="24" y="190" font-size="11.5" fill="currentColor" opacity="0.65">以实物与随附图纸为准</text>
</g>
</svg>
</div>

图 1（接口归类 · 四类接口线束）：判定方法与线束构成：

1. 先用线数把接口归到某一类；同为 3 根线的 TTL 与 PWM 还要用型号前缀区分（见[系列与接口](../products/series.md)）。
2. 数线只能确认「属于哪一类」，不能确认「哪一根是哪一个」——**线色与针序一律以实物与随附图纸为准，不要凭颜色推算**。
3. CAN 接头（FU-8830）为 6 针分两组：CAN 组的 GND、CAN-L、CAN-H 用于通信，电源正取同接头的 Vcc 针（针序见[开始使用](index.md#can-fu)）。

## 接线拓扑

两条路线的接法不同，共同点是：**通信与动力分开供电，而且必须共地。**

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 220" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="总线路线接线示意：电脑经 USB 调试板接总线舵机，动力由外部电源提供，调试板与电源共地">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="40" width="96" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="72" y="62" font-size="12" text-anchor="middle">电脑</text>

<line x1="122" y1="57" x2="150" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="160,57 148,52 148,62" fill="currentColor" opacity="0.8"/>

<rect x="162" y="40" width="164" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="244" y="62" font-size="12" text-anchor="middle">USB 调试板</text>

<line x1="328" y1="57" x2="414" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="424,57 412,52 412,62" fill="currentColor" opacity="0.8"/>
<text x="376" y="49" font-size="11.5" text-anchor="middle" opacity="0.85">数据</text>

<rect x="426" y="40" width="150" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="501" y="62" font-size="12" text-anchor="middle">舵机</text>

<polyline points="244,74 244,152 122,152 122,168" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>
<text x="258" y="120" font-size="11.5" opacity="0.85">共地（必需）</text>

<rect x="24" y="168" width="196" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="122" y="190" font-size="12" text-anchor="middle">外接电源</text>

<line x1="222" y1="185" x2="489" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="499,185 487,180 487,190" fill="currentColor" opacity="0.8"/>
<text x="318" y="177" font-size="11.5" text-anchor="middle" opacity="0.85">V+ / GND</text>

<line x1="501" y1="74" x2="501" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="501" cy="185" r="3" fill="currentColor" opacity="0.8"/>
</g>
</svg>
</div>

图 2（总线路线 · 基本接法）：USB 负责通信与调试板自身供电，不承担舵机动力；舵机动力必须由外部稳压电源供给，调试板与电源的地要连在一起。

URT-2 调试板把图 2 的抽象链路落成实物：TYPE-C 一侧连电脑（串口调试助手，见备料清单的 UartAssist）或 MCU（二选一，见图中注），另一侧按接口类型接 TTL 或 RS-485 舵机链，动力由端子外接电源供给，通信与动力依旧分路。

![URT-2 转 TTL 转换接法示意](../assets/images/wiring/urt-2-ttl-wiring.webp){ .ft-wiring-photo }

图 3（总线路线 · 实例）：URT-2 转 TTL 接法：

1. TYPE-C 一侧接电脑或 MCU（二选一）。
2. 另一侧接 TTL 舵机链。
3. 动力由电源端子外接供给。
4. 若 MCU 为 3.3 V，应另从 USB 处给调试板供电。

![URT-2 转 RS-485 转换接法示意](../assets/images/wiring/urt-2-rs485-wiring.webp){ .ft-wiring-photo }

图 4（总线路线 · 实例）：URT-2 转 RS-485 接法：

1. TYPE-C 一侧接电脑或 MCU（二选一）。
2. 另一侧接 RS-485 舵机链。
3. 动力由电源端子外接供给。
4. 若 MCU 为 3.3 V，应另从 USB 处给调试板供电。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 220" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="PWM 路线接线示意：控制器 PWM 信号接舵机信号线，动力由独立电源提供，控制器与电源共地">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="40" width="200" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="124" y="62" font-size="12" text-anchor="middle">控制器 PWM 输出</text>

<line x1="228" y1="57" x2="354" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="364,57 352,52 352,62" fill="currentColor" opacity="0.8"/>
<text x="292" y="49" font-size="11.5" text-anchor="middle" opacity="0.85">信号</text>

<rect x="366" y="40" width="150" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="441" y="62" font-size="12" text-anchor="middle">舵机</text>

<polyline points="124,74 124,168" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>
<text x="140" y="120" font-size="11.5" opacity="0.85">共地（必需）</text>

<rect x="24" y="168" width="196" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="122" y="190" font-size="12" text-anchor="middle">外接电源</text>

<line x1="222" y1="185" x2="429" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="439,185 427,180 427,190" fill="currentColor" opacity="0.8"/>
<text x="292" y="177" font-size="11.5" text-anchor="middle" opacity="0.85">V+ / GND</text>

<line x1="441" y1="74" x2="441" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="441" cy="185" r="3" fill="currentColor" opacity="0.8"/>
</g>
</svg>
</div>

图 5（PWM 路线 · 基本接法）：信号只来自控制器的 PWM 输出（或遥控接收机），动力独立供给，地必须共通。

![PWM 舵机的 MCU 实例接线图](../assets/images/wiring/pwm-mcu-wiring.webp){ .ft-wiring-photo }

图 6（PWM 路线 · 实例）：PWM 的 MCU 实例接法：

1. 黄线为 PWM 信号线，从 MCU 的 PWM 输出接舵机信号端。
2. 动力 V、G 由外接直流电源供给。
3. 电源 G 与 MCU 的 GND 共地（必需）。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 250" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CAN 路线接线示意：电脑经 USB 转 CAN 调试板（内含收发器）接入差分总线 CAN_H 与 CAN_L，总线两端各接一个 120 Ω 终端电阻，两台舵机作为节点挂在总线中段">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">

<rect x="24" y="26" width="86" height="46" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="67" y="54" font-size="12" text-anchor="middle">电脑</text>

<line x1="112" y1="49" x2="126" y2="49" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="138,49 125,44 125,54" fill="currentColor" opacity="0.8"/>

<rect x="140" y="26" width="216" height="46" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="248" y="47" font-size="12" text-anchor="middle">USB 转 CAN 调试板</text>
<text x="248" y="63" font-size="11.5" text-anchor="middle" opacity="0.65">内含收发器</text>

<line x1="222" y1="72" x2="222" y2="116" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="222" cy="116" r="3" fill="currentColor" opacity="0.8"/>
<line x1="270" y1="72" x2="270" y2="146" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="270" cy="146" r="3" fill="currentColor" opacity="0.8"/>

<line x1="150" y1="116" x2="610" y2="116" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<line x1="150" y1="146" x2="610" y2="146" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="160" y="108" font-size="11.5" opacity="0.85">CAN_H</text>
<text x="160" y="166" font-size="11.5" opacity="0.85">CAN_L</text>

<line x1="150" y1="116" x2="150" y2="146" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<rect x="144" y="125" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1" opacity="0.8"/>
<text x="138" y="137" font-size="11.5" text-anchor="end" opacity="0.85">120 Ω</text>

<line x1="610" y1="116" x2="610" y2="146" stroke="currentColor" stroke-width="1" opacity="0.6"/>
<rect x="604" y="125" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1" opacity="0.8"/>
<text x="622" y="137" font-size="11.5" opacity="0.85">120 Ω</text>

<line x1="372" y1="116" x2="372" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="372" cy="116" r="3" fill="currentColor" opacity="0.8"/>
<line x1="396" y1="146" x2="396" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="396" cy="146" r="3" fill="currentColor" opacity="0.8"/>
<rect x="336" y="186" width="118" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="395" y="208" font-size="12" text-anchor="middle">舵机</text>

<line x1="500" y1="116" x2="500" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="500" cy="116" r="3" fill="currentColor" opacity="0.8"/>
<line x1="524" y1="146" x2="524" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="524" cy="146" r="3" fill="currentColor" opacity="0.8"/>
<rect x="470" y="186" width="118" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="529" y="208" font-size="12" text-anchor="middle">舵机</text>

</g>
</svg>
</div>

图 7（CAN · 基本接法）：CAN 在总线之上多一层收发器与两个终端电阻——总线两端各一个 120 Ω，节点挂在总线中段；图中只画差分线对，地线与动力怎么接见下方图 8 的实物示例，FU-8830 的针序见[开始使用](index.md#can-fu)。

![SCPC-3 调试板的 CAN 实例接线图](../assets/images/wiring/scpc-3-can-wiring.webp){ .ft-wiring-photo }

图 8（CAN · 实例）：SCPC-3（FE-SCPC-C003）的 CAN 实例接法：

1. USB-A 直连电脑，由上位机软件控制。
2. CAN 接口三线 G、CAN-L、CAN-H 接舵机（对应 FU-8830 的 CAN 组）。
3. 动力 V 由外接直流电源供给、与 G 共地。
4. 舵机下排的黄色 S 线空置不接。
5. 板上 120 Ω 终端电阻按总线需求开启（见[调试板与适配器](../tools/adapters.md)）。

## 电源容量

### 各系列工作电压速查

| 系列 | 型号间常见电压区间 | 说明 |
| --- | --- | --- |
| SCS（SC） | 3.7–8.4 V，多为 4.8–7.4 V | 小扭矩串口总线 |
| STS（ST） | 4.8–14 V，常见 4.8–12 V | 主流通用款 |
| SMS（SM） | 9–25.2 V，以 12 V 与 24 V 两档为主 | RS-485 |
| HLS（HL） | 4.5–14 V，常见 9–12.6 V | 恒力 |
| HD（HD） | 4–8.4 V | <small>当前 1 款</small> |
| FU（FU） | 6–8.4 V | CAN |
| PWM（FT / FB / FS / FR / FI） | 3–9 V 为主，另有 12 V 与 16–28 V 档 | 结构差异大 |

同一系列内不同型号的允许范围并不相同，上表只是分布；**务必逐个型号核对数据表**，官网参数表与随附 PDF 不一致时以型号页标注为准。

- 多舵机项目建议分组供电，在总线附近做适当去耦，并保持可靠共地。
- 首次测试使用限流电源时，限流值不能低到一启动就跌压，也不要在未核实前盲目放大。

## 总线规则 {#bus-rules}

- 同一总线上的 ID 必须唯一，波特率必须一致。
- TTL、RS-485、CAN 必须使用对应的物理接口，不能互接。
- 避免星形长分支和松动接头；复杂 RS-485 网络需要结合线长与速率设计终端。
- CAN 需要收发器，使用 USB 转 CAN 调试板（如 FE-SCPC-C003）；节点地址（NODE_ID）必须唯一，相关差异见[总线舵机入门](bus.md#can-fu)。
- 插拔舵机、电源或改接线前先断电。

## 上电前检查

**两条路线共同项**

| 检查项 | 应确认 |
| --- | --- |
| 型号 | 完整后缀与标签一致 |
| 电压 | 电源输出符合该型号数据表 |
| 极性 | V+、GND、信号/A/B 的接入方向与实物与随附图纸一致 |
| 机械 | 输出轴可安全运动，不会夹手或撞限位 |
| 数量 | 第一次只接一只舵机 |

**按路线追加**

| 路线 | 追加检查 |
| --- | --- |
| 总线（TTL / RS-485 / CAN） | 调试板与接口类型匹配；ID 唯一；波特率一致；CAN 的节点地址已确认 |
| PWM | 接线时主控 PWM 输出处于关闭状态；周期与脉宽参数已按资料设定；信号电平与主控匹配 |

两张表全部确认后再上电，即完成接线自检。

## 完成后应有的记录

记录完整型号与后缀、电源型号与实测输出电压、接口类型与实物接线照片、上电前检查的逐项结论，以及日期。更换电源、线缆或接口类型后重新检查，不沿用本次记录。

## 下一步

- [总线舵机入门](bus.md) · [PWM 舵机入门](pwm.md)
- [调试板与适配器](../tools/adapters.md)
- [故障排查](../troubleshooting.md)
