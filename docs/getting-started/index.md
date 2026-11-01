# 开始使用

先核对实物完整型号与资料状态，再选择控制路线；无论准备接入程序还是设计结构，都可从下方入口开始。

手里已有实物时，**标签上印的就是站内型号**（写作「系列-编码-序列」，如 `ST-3215-C001`），把它输入右上角的站内搜索即可定位到型号页。对不上时（部分旧式 PWM 命名不带 `-C00x`），按[系列与接口](../products/series.md)的前缀对照查找，或在[产品选型](../products/index.md)里用选型器筛选。

[查找我的型号](../products/index.md){ .md-button .md-button--primary }
[我要设计结构](../mechanical/index.md){ .md-button }

## 选择控制路线

接口、调试板或控制器、电源、控制信号源四者必须匹配：按「舵机接口 → 调试板或控制器 → 电源 → 控制信号源（上位机、SDK、主控 PWM 输出或遥控接收机）」的顺序逐项核对，任何一步对不上就先查资料。

**总线（TTL / RS-485 / CAN）与 PWM 两条路线都要先过[供电与接线](wiring.md)**（备料清单 → 接口归类 → 接线拓扑 → 电源容量 → 总线规则 → 上电前检查），完成上电前检查后再按你确认的接口进入下表的路线页。

| 实物资料确认的接口 | 路线页 | 首个完成标志 |
| --- | --- | --- |
| TTL / RS-485 总线 | [总线舵机入门](bus.md) | 单机身份与只读通信已确认，再验证小动作 |
| PWM | [PWM 舵机入门](pwm.md) | 周期、脉宽与针序已确认，再验证中位/停止及小幅响应 |
| CAN 总线 | [总线舵机入门](bus.md) | 波特率与节点地址已确认，再验证节点状态与指令响应 |
| 接口或完整型号不确定 | [系列与接口](../products/series.md) | 获取匹配实物后缀的资料，暂不试探接线或发送动作 |

## 本组页面怎么读

| 页面 | 覆盖内容 | 什么时候读 |
| --- | --- | --- |
| [供电与接线](wiring.md) | 备料清单、接口归类、接线拓扑、电源容量、总线规则、上电前检查 | 两条路线共用，备料、接线与上电前 |
| [总线舵机入门](bus.md) | 准备物料 → 上电 → 建立通信 → 记录 ID 与波特率 | 接口是 TTL / RS-485 / CAN |
| [PWM 舵机入门](pwm.md) | 上电前拿到这些信息 → 信号从哪来 → 首次动作验证 → 程序里怎么给信号 → 记录（全部在本页完成） | 接口是 PWM |
| [第一次运动](first-motion.md) | 通信建立后的一次受控动作与停止方法 | 总线舵机通信稳定之后 |

## 常见舵机接口 {#interfaces}

本节只列常见的几类接口与线束，实际接口形态、针序与线序以实物与随附图纸为准。先看型号前缀判断所属系列与控制接口（完整对照见[系列与接口](../products/series.md)）：

- `SC-` / `ST-` / `HL-` / `HD-` 等为 TTL 总线
- `SM-` 为 RS-485 总线（含 Modbus-RTU 型号）
- `FU-` 为 CAN 总线
- `FT-` / `FB-` / `FS-` / `FR-` / `FI-` 为 PWM

前缀之外再用线束交叉复核——注意 3 根线的 TTL 与 PWM 不能只靠线数区分。

<!-- 图片约定：接口图统一放在 docs/assets/images/interfaces/，页面内以相对本页路径引用。
     已就位：四种 TTL 针脚均走「图左 + 针序表右」HTML 表格版式（ft-pinout-wrap，CSS 在 stylesheets/extra.css；图与针脚一一对应：针脚 1 SH 1.25→ttl-1-connector.png、针脚 2 AMP-3P→ttl-2-drawing.png、针脚 3 PH3AW-2.0→ttl-3-connector.png、针脚 4 5264-3P→ttl-4-connector.png）、rs-485-connector.png / rs-485-connector-2.png（RS-485 两种针脚，同走该版式）。ttl-1~4-official.png 官方表截图、旧版（2026-10-08 前后）ttl-1-connector.png 与 ttl-2/4-connector.jpg 均已删除（如需找回见仓库外备份 backup-getting-started-2026-10-08/）。
     已就位（全部走「图左 + 针序表右」ft-pinout-wrap 版式）：TTL 四针脚、RS-485 两针脚、CAN can-connector.png（FU-8830 CAN-PWM 复合接头照片版）、PWM pwm-connector.png（常见 3 针接头照片，针序 1 GND · 2 Vcc · 3 Signal；PWM 针序随型号而异，表中为实例）。待补图位：无。
     新增图建议宽度 640 px 以内、高度 360 px 以内；alt 写「<接口名> 连接器，针序 1 = … · 2 = …」，与页内现有 alt 保持一致。
     `img.ft-interface-photo`（居中单图）已在 stylesheets/extra.css 中定义，当前无使用页。 -->

### TTL 总线（UART） {#ttl-uart}

TTL 是电气层、UART 是帧格式，本站与多数厂商的「TTL 总线舵机」跑的就是 UART 帧，属同一条目。常见针脚有下面四种，针序一致，仅连接器形态不同；以实物与随附图纸为准。

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 344" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UART 到 TTL 单总线的转换示意：主控 UART 的 TX、RX 经调试板内的转接电路分时复用为舵机的一根 Signal 信号线，GND 共地；舵机电源 V+ 由外部电源按型号（6V / 7.4V / 12V…）独立供给，不经主控">
<defs><marker id="arrow-fig1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="36" width="150" height="120" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="99" y="82" font-size="13" text-anchor="middle">主控 UART</text>
<text x="99" y="99" font-size="11" text-anchor="middle" opacity="0.65">TX / RX 分线</text>
<text x="99" y="143" font-size="10" text-anchor="middle" opacity="0.55">不接电源</text>

<line x1="174" y1="96" x2="250" y2="96" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="90" font-size="11" text-anchor="middle" opacity="0.9">TX</text>
<line x1="174" y1="118" x2="250" y2="118" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="112" font-size="11" text-anchor="middle" opacity="0.9">RX</text>
<line x1="174" y1="140" x2="250" y2="140" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="134" font-size="11" text-anchor="middle" opacity="0.9">GND</text>

<rect x="250" y="36" width="180" height="120" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="340" y="62" font-size="12" text-anchor="middle">转接电路</text>
<text x="340" y="78" font-size="10.5" text-anchor="middle" opacity="0.65">调试板，如 FE-URT2-C001</text>
<text x="340" y="92" font-size="10.5" text-anchor="middle" opacity="0.85">TX、RX 自动切换（分时复用）</text>
<text x="340" y="146" font-size="10" text-anchor="middle" opacity="0.55">电源端子在本板，不在主控侧</text>

<polyline points="250,96 330,96 330,107" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polyline points="250,118 330,118 330,107" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="330" cy="107" r="3" fill="currentColor" opacity="0.8"/>
<line x1="330" y1="107" x2="430" y2="107" stroke="currentColor" stroke-width="2" opacity="0.8"/>

<line x1="430" y1="107" x2="506" y2="107" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="468" y="101" font-size="11" text-anchor="middle" opacity="0.9">Signal</text>
<line x1="430" y1="126" x2="506" y2="126" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="468" y="120" font-size="11" text-anchor="middle" opacity="0.9">V+</text>
<line x1="430" y1="144" x2="506" y2="144" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="468" y="138" font-size="11" text-anchor="middle" opacity="0.9">GND</text>

<rect x="506" y="36" width="150" height="120" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="581" y="100" font-size="12" text-anchor="middle">TTL 单总线舵机</text>

<line x1="340" y1="156" x2="340" y2="226" stroke="currentColor" stroke-width="2" opacity="0.8" marker-end="url(#arrow-fig1)"/>
<text x="354" y="196" font-size="11" opacity="0.9">V+ / GND</text>

<rect x="250" y="232" width="180" height="48" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="340" y="252" font-size="12" text-anchor="middle">外部电源（独立供电）</text>
<text x="340" y="269" font-size="10.5" text-anchor="middle" opacity="0.65">6V / 7.4V / 12V…按型号</text>

<polyline points="99,156 99,252 246,252" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.55"/>
<text x="107" y="210" font-size="10.5" opacity="0.65">共地（必须）</text>

<text x="340" y="308" font-size="11.5" text-anchor="middle" opacity="0.85">V+ 为舵机电源，由外部电源按型号供给——不是主控的 3.3 / 5V</text>
<text x="340" y="324" font-size="11" text-anchor="middle" opacity="0.75">汇接由转接电路完成——未经型号资料确认，不要把 TX 与 RX 直接短接</text>
</g>
</svg>
</div>

图 1（TTL 总线 · 转换示意）：UART 转 TTL 单总线——TX、RX 分时复用为同一根 Signal 线（半双工），GND 共地；V+ 是舵机电源，由外部电源按型号供给（6V / 7.4V / 12V…），不是主控的 3.3 / 5V；汇接由调试板内的转接电路完成。

??? tip "进阶：MCU 串口与总线之间的电平转换电路原理图"
    图 1 中的 Signal 不是 MCU 串口能直接驱动的电平：TTL 单总线是半双工的，同一根信号线既要发送又要接收；RS-485 则是差分总线（A、B）。下面为转换电路原理图：

    ![TTL 单总线的电平转换原理图（官方图纸）：SN74LVC1G126/125 两片缓冲器做收发方向互锁](../assets/images/interfaces/ttl-transceiver-circuit.webp){ .ft-wiring-photo }

    TTL 单总线转换：发送方向经 74LVC1G126 缓冲器驱动 DATA 线，接收方向经 74LVC1G125 读回，TXEN 互锁两个方向；VCC 电平取决于 MCU 串口的电平，转换后出线为 DATA、电源与 GND。

    ![RS-485 的电平转换原理图（官方图纸）：MAX485 收发器](../assets/images/interfaces/rs485-transceiver-circuit.webp){ .ft-wiring-photo }

    RS-485 转换：MAX485 把 MCU 串口的 TXD/RXD 转成差分 A / B，TXEN 控制收发方向，A / B / GND 接总线。

    不想自己搭电路就直接用成品调试板（见[调试板与适配器](../tools/adapters.md)）；CAN 需要专用收发器与终端电阻（见[总线舵机入门](bus.md#can-fu)），不在上述两图范围内。

#### 针脚 1：SH 1.25 端子 {#ttl-type-1}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/ttl-1-connector.webp" alt="SH 1.25 端子连接器，针序 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL 串口信号（TTL Command）</td></tr>
            <tr><td>2</td><td>Vcc</td><td>供电电源正极（Supply Voltage）</td></tr>
            <tr><td>3</td><td>GND</td><td>供电电源负极、信号地（Supply Ground）</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

3 孔带锁扣的微型连接器（SH 1.25，1.25 mm 间距系）。线色与适用型号以实物与随附图纸为准。

#### 针脚 2：AMP-3P 端子 {#ttl-type-2}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/ttl-2-drawing.webp" alt="AMP-3P 端子连接器图纸，针序 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL 串口信号（TTL Command）</td></tr>
            <tr><td>2</td><td>Vcc</td><td>供电电源正极（Supply Voltage）</td></tr>
            <tr><td>3</td><td>GND</td><td>供电电源负极、信号地（Supply Ground）</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

白色 3 孔连接器（AMP-3P，2.0 mm 间距系）。与针脚 3 同为 2.0 mm 间距，但端子系列不同，**不可混插**。线色与适用型号以实物与随附图纸为准。

#### 针脚 3：PH3AW-2.0 端子 {#ttl-type-3}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/ttl-3-connector.webp" alt="PH3AW-2.0 端子连接器，针序 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL 串口信号（TTL Command）</td></tr>
            <tr><td>2</td><td>Vcc</td><td>供电电源正极（Supply Voltage）</td></tr>
            <tr><td>3</td><td>GND</td><td>供电电源负极、信号地（Supply Ground）</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

白色 3 孔连接器（PH3AW-2.0，PH 系列 2.0 mm 间距系）。与针脚 2 同为 2.0 mm 间距，但端子系列不同，**不可混插**。线色与适用型号以实物与随附图纸为准。

#### 针脚 4：5264-3P 端子 {#ttl-type-4}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/ttl-4-connector.webp" alt="5264-3P 端子连接器，针序 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL 串口信号（TTL Command）</td></tr>
            <tr><td>2</td><td>Vcc</td><td>供电电源正极（Supply Voltage）</td></tr>
            <tr><td>3</td><td>GND</td><td>供电电源负极、信号地（Supply Ground）</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

黑色 3 孔连接器（5264-3P，2.5 mm 间距系）。线色与适用型号以实物与随附图纸为准。

四种针脚的电气与总线特性相同，汇总如下：

| 项目 | 说明 |
| --- | --- |
| 线数 | 3 根：Signal（串口信号）、Vcc（电源正极）、GND（电源负极、信号地） |
| 针序 | 四种针脚一致：1 = Signal（TTL 串口信号）· 2 = Vcc（供电电源正极）· 3 = GND（供电电源负极、信号地） |
| 信号怎么传 | 单端半双工，收发共用一根数据线（UART 侧怎么转成一根 Signal 见图 1），避免星形分支 |
| 寻址方式 | 按 ID 寻址，多只串联在同一总线上 |
| 能否读回 | 能，可读位置、速度、电压、温度等（以内存表为准） |
| 匹配的调试板 | `FE-URT2-C001`（见[调试板与适配器](../tools/adapters.md)） |
| 本站对应型号 | SCS（`SC-` <small>18 款</small>）、STS（`ST-` <small>20 款</small>）、HLS（`HL-` <small>17 款</small>）、HD（`HD-` <small>1 款</small>），<small>TTL 共 56 款</small> |
| 深入阅读 | [总线舵机入门](bus.md) · [协议与参数](../reference/index.md) |

<!-- 四种 TTL 线束的针序来源：官方「连接器和电缆 Connector and Cable」表（2026-10-08 提供）；
     官方表中的线色列未照录，线色一律以实物与型号资料为准 -->

### RS-485 总线 {#rs-485}

RS-485 总线舵机常见**两种针脚**，线束构成相同：4 针，针序 1 = A · 2 = B · 3 = V · 4 = G。

#### 针脚 1：5264-4P 端子 {#rs-485-conn-1}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/rs-485-connector.webp" alt="5264-4P 端子连接器，针序 1 = A · 2 = B · 3 = V · 4 = G"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>A</td><td>差分信号线，与 B 构成差分对</td></tr>
            <tr><td>2</td><td>B</td><td>差分信号线，与 A 构成差分对</td></tr>
            <tr><td>3</td><td>V</td><td>供电电源正极</td></tr>
            <tr><td>4</td><td>G</td><td>供电电源负极、信号地</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

4 孔连接器（5264-4P，2.5 mm 间距系）。

#### 针脚 2：TJC25020-4P 端子 {#rs-485-conn-2}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/rs-485-connector-2.webp" alt="TJC25020-4P 端子连接器，针序 1 = A · 2 = B · 3 = V · 4 = G"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>A</td><td>差分信号线，与 B 构成差分对</td></tr>
            <tr><td>2</td><td>B</td><td>差分信号线，与 A 构成差分对</td></tr>
            <tr><td>3</td><td>V</td><td>供电电源正极</td></tr>
            <tr><td>4</td><td>G</td><td>供电电源负极、信号地</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

4 孔连接器（TJC25020-4P，2.5 mm 间距系）。与针脚 1 的端子系列不同，**不可混插**。

两种针脚的针序与线束构成完全一致；个别型号若有差异，以实物与随附图纸为准。

| 项目 | 说明 |
| --- | --- |
| 线数 | 4 根：A、B（差分线对）、电源正（V）、地（G） |
| 针脚 | 5264-4P 或 TJC25020-4P（同为 2.5 mm 间距），针序相同、端子系列不同，**不可混插** |
| 针序 | 1 = A · 2 = B · 3 = V · 4 = G；**A/B 不可接反**；个别型号若有差异以实物与随附图纸为准 |
| 信号怎么传 | 差分半双工，靠 A、B 电压差判断逻辑，抗共模干扰、可长距离 |
| 寻址方式 | 按地址（站号）寻址；SMS 协议与 TTL 一样帧格式、仅物理层不同，但 `SM-` 下另有 Modbus-RTU 型号，帧格式不同，**以型号页标注为准**（协议细节见[协议与参数](../reference/index.md)） |
| 能否读回 | 能，能力与 TTL 一致 |
| 匹配的调试板 | `FE-URT2-C001`（同一块板带 RS-485 口，见[调试板与适配器](../tools/adapters.md)） |
| 本站对应型号 | `SM-` 系列，<small>共 27 款</small>（SMS 协议为主，另含 Modbus-RTU 型号） |
| 深入阅读 | [总线舵机入门](bus.md) · [SMS 内存表](../reference/parameter/memory-sms.md) · [MODBUS-RTU协议](../reference/protocol/modbus.md) |

上表的 V、G 与 TTL 一侧的 Vcc、GND 含义相同，仅沿用型号资料的标注用字。

### PWM（脉宽调制） {#pwm-interface}

PWM 接口以常见的 3 针接头为例：

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/pwm-connector.webp" alt="PWM 接口 3 针连接器，针序 1 = GND · 2 = Vcc · 3 = Signal"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>GND</td><td>供电电源负极、信号地（黑，棕）</td></tr>
            <tr><td>2</td><td>Vcc</td><td>供电电源正极（红）</td></tr>
            <tr><td>3</td><td>Signal</td><td>PWM 信号线，脉宽决定位置（橙，黄，白）</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

PWM 接口的线束构成与针序**随型号而异**，无统一标准；以本型号资料与所配控制器为准。

| 项目 | 说明 |
| --- | --- |
| 线数 | 常见 3 根：电源正（V+）、地（GND）、信号；**具体构成以本型号资料为准** |
| 针序 | **由具体型号资料与控制器资料决定**，不套用其他型号 |
| 信号怎么传 | 周期约 20 ms 的脉冲，脉宽决定位置（常见 0.5–2.5 ms，见具体型号） |
| 寻址方式 | 无 ID，一根信号线控制一只舵机，多只即多根线 |
| 能否读回 | 不能（部分型号可在信号线上单向回读，以资料为准） |
| 匹配的调试板 | 可编程型号可用 `FE-FRS1-C001` / `FE-SCPC-C003` 写入参数（行程限制等），设定方法与工具见 [PWM 舵机入门](pwm.md)；信号由主控 PWM 输出或遥控接收机产生 |
| 本站对应型号 | PWM 系列（`FT` / `FB` / `FS` / `FR` / `FI` 前缀），<small>共 86 款</small> |
| 深入阅读 | [PWM 舵机入门](pwm.md) · [PWM 系列规格](../products/datasheets/pwm.md) |

### CAN 总线（UAVCAN） {#can-fu}

CAN 接口以 FU-8830 为例：线束为 6 针分两组——CAN 组（针 1–3）与 PWM 组（针 4–6）。

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../assets/images/interfaces/can-connector.webp" alt="FU-8830 的 CAN-PWM 复合接头，针序 1 = GND · 2 = CAN-L · 3 = CAN-H · 4 = GND · 5 = Vcc · 6 = Signal"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>针</th><th>信号</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>GND</td><td>CAN 组地线</td></tr>
            <tr><td>2</td><td>CAN-L</td><td>CAN 差分信号线，与 CAN-H 构成差分对</td></tr>
            <tr><td>3</td><td>CAN-H</td><td>CAN 差分信号线，与 CAN-L 构成差分对</td></tr>
            <tr><td>4</td><td>GND</td><td>PWM 组地线</td></tr>
            <tr><td>5</td><td>Vcc</td><td>供电电源正极</td></tr>
            <tr><td>6</td><td>Signal</td><td>PWM 信号线</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

CAN 通信使用 CAN 组（差分对 CAN-H / CAN-L 与地），动力由 Vcc 与 GND 供给。

CAN 接口的线束构成与针序**随型号而异**，以具体型号资料为准。

| 项目 | 说明 |
| --- | --- |
| 线数 | 以 FU-8830 为例：接头共 6 针，分两组各 3 根——CAN 组（GND、CAN-L、CAN-H）与 PWM 组（GND、Vcc、Signal）；**其他型号以资料为准** |
| 针序 | 1 GND · 2 CAN-L · 3 CAN-H · 4 GND · 5 Vcc · 6 Signal（FU-8830，与上图对应） |
| 信号怎么传 | 差分总线，多主仲裁；控制器侧需收发器，总线两端各接一个 120 Ω 终端电阻 |
| 寻址方式 | 每个节点 NODE_ID 唯一 |
| 波特率 | 出厂默认 1M，可配置 20K–1M（以本型号资料为准） |
| 能否读回 | 能，使用 UAVCAN 分页寄存器，不兼容 SCS/STS/HLS 内存表 |
| 匹配的调试板 | `FE-SCPC-C003`（USB 转 CAN，见[调试板与适配器](../tools/adapters.md)） |
| 本站对应型号 | FU 系列（`FU-`），<small>共 1 款</small> |
| 深入阅读 | [总线舵机入门](bus.md#can-fu) · [UAVCAN通信协议](../reference/protocol/uavcan.md) |

!!! note "针序与线束以实物与随附图纸为准"
    接口识别与接线细节见[供电与接线](wiring.md)；针序、线色与线束构成以实物与随附图纸为准，接线后拍下实物接线照片作为记录。型号页的资料状态与缺失项申请入口见[产品选型](../products/index.md)。

## 每一步都留下结果

| 阶段 | 本步需要 | 完成后记录 | 主要落点 | 未通过时 |
| --- | --- | --- | --- | --- |
| 型号确认 | 标签、后缀和资料版本 | 实物与文档的对应关系 | [系列与接口](../products/series.md) | 从型号页申请缺失资料 |
| 接线准备 | 电源、针序、适配器/控制器、共地 | 接线照片及实际配置 | [供电与接线](wiring.md) | 对照上电前检查逐项复核 |
| 建立通信 | 匹配的调试板与接口、本型号出厂波特率 | 身份响应、原始 ID 与波特率 | [总线舵机入门](bus.md) | [故障排查](../troubleshooting.md) |
| 首次动作验证 | 空载、清空舵机运动空间、准确控制参数 | 动作响应、异常与停止方法 | [第一次运动](first-motion.md) · [PWM 舵机入门](pwm.md) | [故障排查](../troubleshooting.md) |
| 程序集成 | 已验证配置与匹配示例 | 平台、代码版本、可复现记录 | [SDK 总览](../sdk/index.md) · [PWM 舵机入门](pwm.md) | 回到已验证示例逐项对照 |
| 结构集成 | 图纸、模型、零位与允许行程 | 装配和干涉验证记录 | [结构与装配](../mechanical/index.md) | 复核零位与软件限位 |

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 205" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="阶段 1 到 6 的顺序；虚线为 PWM 路线，跳过建立通信阶段">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="56" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="95" y="80" font-size="13" text-anchor="middle">1</text>
<rect x="160" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="199" y="80" font-size="13" text-anchor="middle">2</text>
<rect x="264" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="303" y="80" font-size="13" text-anchor="middle">3</text>
<rect x="368" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="407" y="80" font-size="13" text-anchor="middle">4</text>
<rect x="472" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="511" y="80" font-size="13" text-anchor="middle">5</text>
<rect x="576" y="58" width="78" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="615" y="80" font-size="13" text-anchor="middle">6</text>

<line x1="136" y1="75" x2="150" y2="75" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="160,75 151,71 151,79" fill="currentColor" opacity="0.8"/>
<line x1="240" y1="75" x2="254" y2="75" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="264,75 255,71 255,79" fill="currentColor" opacity="0.8"/>
<line x1="344" y1="75" x2="358" y2="75" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="368,75 359,71 359,79" fill="currentColor" opacity="0.8"/>
<line x1="448" y1="75" x2="462" y2="75" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="472,75 463,71 463,79" fill="currentColor" opacity="0.8"/>
<line x1="552" y1="75" x2="566" y2="75" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="576,75 567,71 567,79" fill="currentColor" opacity="0.8"/>

<polyline points="251,78 251,152 407,152 407,100" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.5"/>
<polygon points="407,92 401,102 413,102" fill="currentColor" opacity="0.5"/>
<text x="329" y="168" font-size="11.5" text-anchor="middle" opacity="0.85">PWM</text>
</g>
</svg>
</div>

图 2（入门路线 · 阶段顺序）：阶段 1 到 6 的先后关系；虚线为 PWM 路线，跳过建立通信阶段；阶段名见上表。

「建立通信」只适用于总线路线；PWM 路线没有可建立的通信，其信号确认与首次动作都在 [PWM 舵机入门](pwm.md) 一页完成。

有些型号目前只有规格摘要，专用针序、CAD 或示例尚未收录。先看型号页的资料状态，缺失的专用参数不要用通用参数顶替。
