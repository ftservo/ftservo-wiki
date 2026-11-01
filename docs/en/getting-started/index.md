# Get started

Confirm the complete physical model and its document status first, then choose the control path; whether you are about to integrate software or design mechanics, start from the entries below.

If you already have the hardware, **the model printed on the label is the model used on this site** (written as "series-code-sequence", e.g. `ST-3215-C001`) — type it into the site search at the top right to jump to its model page. If it does not match (some older PWM names carry no `-C00x`), look it up by prefix in [Series and Interfaces](../products/series.md), or filter it with the selector in [Product Selection](../products/index.md).

[Find my model](../products/index.md){ .md-button .md-button--primary }
[I am designing mechanics](../mechanical/index.md){ .md-button }

## Choose a control path

Four things must match: the interface, the debug board or controller, the supply and the signal source. Check them in this order — "servo interface → debug board or controller → supply → signal source (host software, SDK, MCU PWM output or RC receiver)" — and look up the documents as soon as any step fails to match.

**Both routes — the bus (TTL / RS-485 / CAN) and PWM — go through [Power and Wiring](wiring.md) first** (bill of materials → interface categorisation → wiring topology → supply capacity → bus rules → pre-power checks). Once the pre-power checks pass, follow the interface you confirmed into the route page below.

| Interface confirmed by the model documents | Route page | First completion check |
| --- | --- | --- |
| TTL / RS-485 bus | [Bus servo setup](bus.md) | One servo's identity and read-only communication confirmed, before a small motion |
| PWM | [PWM servo setup](pwm.md) | Period, pulse width and pinout confirmed, before neutral/stop and small-response checks |
| CAN bus | [Bus servo setup](bus.md) | Baud rate and node address confirmed, before node status and command response |
| Interface or complete model unknown | [Series and Interfaces](../products/series.md) | Obtain the documents matching the physical suffix; do not probe the wiring or send commands yet |

## How to read this group

| Page | Covers | Read it when |
| --- | --- | --- |
| [Power and Wiring](wiring.md) | Bill of materials, interface categorisation, wiring topology, supply capacity, bus rules, pre-power checks | Shared by both routes — for parts, wiring and pre-power |
| [Bus servo setup](bus.md) | Prepare → power up → establish communication → record ID and baud rate | Your interface is TTL / RS-485 / CAN |
| [PWM servo setup](pwm.md) | Information before power-up → where the signal comes from → first-motion validation → how the program drives it → record (all on this page) | Your interface is PWM |
| [First Motion](first-motion.md) | One controlled motion and the stop method after communication is established | A bus servo's communication is stable |

## Common servo interfaces {#interfaces}

This section lists only the common interface types and harnesses; the actual interface shape, pinout and wire order follow the physical unit and the supplied drawings. Start from the model prefix to determine the family and control interface (complete table in [Series and Interfaces](../products/series.md)):

- `SC-` / `ST-` / `HL-` / `HD-` and similar are TTL bus
- `SM-` is RS-485 bus (including MODBUS-RTU models)
- `FU-` is CAN bus
- `FT-` / `FB-` / `FS-` / `FR-` / `FI-` are PWM

Cross-check against the harness as well — 3-wire TTL and PWM cannot be told apart by wire count alone.

### TTL bus (UART) {#ttl-uart}

TTL is the electrical layer and UART the frame format; what this site and most vendors call a "TTL bus servo" runs UART frames, so the two are one and the same entry. There are four common pinouts below — identical pin order, different connector styles only; follow the physical unit and the supplied drawings.

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 344" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UART to TTL single-bus conversion: the host UART's TX and RX are time-multiplexed by the debug board's transceiver circuit onto the servo's one Signal wire, with common GND; the servo power V+ comes from an external supply per model (6 V / 7.4 V / 12 V…), not from the host">
<defs><marker id="arrow-fig1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="36" width="150" height="120" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="99" y="82" font-size="13" text-anchor="middle">Host UART</text>
<text x="99" y="99" font-size="11" text-anchor="middle" opacity="0.65">TX / RX lines</text>
<text x="99" y="143" font-size="10" text-anchor="middle" opacity="0.55">No power from here</text>

<line x1="174" y1="96" x2="250" y2="96" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="90" font-size="11" text-anchor="middle" opacity="0.9">TX</text>
<line x1="174" y1="118" x2="250" y2="118" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="112" font-size="11" text-anchor="middle" opacity="0.9">RX</text>
<line x1="174" y1="140" x2="250" y2="140" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="212" y="134" font-size="11" text-anchor="middle" opacity="0.9">GND</text>

<rect x="250" y="36" width="180" height="120" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="340" y="62" font-size="12" text-anchor="middle">Transceiver circuit</text>
<text x="340" y="78" font-size="10.5" text-anchor="middle" opacity="0.65">Debug board, e.g. FE-URT2-C001</text>
<text x="340" y="92" font-size="10.5" text-anchor="middle" opacity="0.85">TX / RX auto-switched</text>
<text x="340" y="146" font-size="10" text-anchor="middle" opacity="0.55">Power terminals are on this board, not on the host side</text>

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
<text x="581" y="100" font-size="12" text-anchor="middle">TTL single-bus servo</text>

<line x1="340" y1="156" x2="340" y2="226" stroke="currentColor" stroke-width="2" opacity="0.8" marker-end="url(#arrow-fig1)"/>
<text x="354" y="196" font-size="11" opacity="0.9">V+ / GND</text>

<rect x="250" y="232" width="180" height="48" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="340" y="252" font-size="12" text-anchor="middle">External power supply</text>
<text x="340" y="269" font-size="10.5" text-anchor="middle" opacity="0.65">6 V / 7.4 V / 12 V… per model</text>

<polyline points="99,156 99,252 246,252" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.55"/>
<text x="107" y="210" font-size="10.5" opacity="0.65">Common ground (required)</text>

<text x="340" y="308" font-size="11.5" text-anchor="middle" opacity="0.85">V+ is the servo's power, supplied by the external supply per model — not the host's 3.3 / 5 V</text>
<text x="340" y="324" font-size="11" text-anchor="middle" opacity="0.75">The join is made by the transceiver circuit — do not short TX to RX without confirming against the model documents</text>
</g>
</svg>
</div>

Figure 1 (TTL bus · Conversion): UART to a TTL single bus — TX and RX are time-multiplexed onto the one Signal wire (half duplex), with GND common; V+ is the servo power, supplied by an external supply per model (6 V / 7.4 V / 12 V…), not the host's 3.3 / 5 V; the join is made by the transceiver circuit inside the debug board.

??? tip "Advanced: level-shifting schematics between an MCU UART and the bus"
    The Signal in Figure 1 is not a level an MCU UART pin can drive directly: a TTL single bus is half duplex, so the same wire both sends and receives, while RS-485 is a differential bus (A, B). The schematics are below:

    ![Level-shifting schematic for a TTL single bus (official drawing): two buffers, SN74LVC1G126/125, interlock the transmit and receive directions](../../assets/images/interfaces/ttl-transceiver-circuit.webp){ .ft-wiring-photo }

    TTL single-bus conversion: the transmit direction drives the DATA line through a 74LVC1G126 buffer, the receive direction reads back through a 74LVC1G125, and TXEN interlocks the two directions; the VCC level follows the MCU UART level, and the lines that come out are DATA, power and GND.

    ![Level-shifting schematic for RS-485 (official drawing): MAX485 transceiver](../../assets/images/interfaces/rs485-transceiver-circuit.webp){ .ft-wiring-photo }

    RS-485 conversion: a MAX485 converts the MCU UART's TXD/RXD into the differential pair A / B, TXEN controls the direction, and A / B / GND go to the bus.

    If you would rather not build the circuit yourself, use a ready-made debug board (see [Debug Boards and Adapters](../tools/adapters.md)); CAN needs a dedicated transceiver and termination resistors (see [Bus servo setup](bus.md)) and is outside the two schematics above.

#### Pinout 1: SH 1.25 terminal {#ttl-type-1}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/ttl-1-connector.webp" alt="SH 1.25 terminal connector, pinout 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL serial signal (TTL Command)</td></tr>
            <tr><td>2</td><td>Vcc</td><td>Supply positive (Supply Voltage)</td></tr>
            <tr><td>3</td><td>GND</td><td>Supply negative, signal ground (Supply Ground)</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A 3-pin micro connector with a latch (SH 1.25, 1.25 mm pitch family). Wire colours and applicable models follow the physical unit and the supplied drawings.

#### Pinout 2: AMP-3P terminal {#ttl-type-2}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/ttl-2-drawing.webp" alt="AMP-3P terminal connector drawing, pinout 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL serial signal (TTL Command)</td></tr>
            <tr><td>2</td><td>Vcc</td><td>Supply positive (Supply Voltage)</td></tr>
            <tr><td>3</td><td>GND</td><td>Supply negative, signal ground (Supply Ground)</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A white 3-pin connector (AMP-3P, 2.0 mm pitch family). It shares the 2.0 mm pitch with pinout 3 but belongs to a different terminal family, so **the two must not be interchanged**. Wire colours and applicable models follow the physical unit and the supplied drawings.

#### Pinout 3: PH3AW-2.0 terminal {#ttl-type-3}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/ttl-3-connector.webp" alt="PH3AW-2.0 terminal connector, pinout 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL serial signal (TTL Command)</td></tr>
            <tr><td>2</td><td>Vcc</td><td>Supply positive (Supply Voltage)</td></tr>
            <tr><td>3</td><td>GND</td><td>Supply negative, signal ground (Supply Ground)</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A white 3-pin connector (PH3AW-2.0, PH family, 2.0 mm pitch). It shares the 2.0 mm pitch with pinout 2 but belongs to a different terminal family, so **the two must not be interchanged**. Wire colours and applicable models follow the physical unit and the supplied drawings.

#### Pinout 4: 5264-3P terminal {#ttl-type-4}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/ttl-4-connector.webp" alt="5264-3P terminal connector, pinout 1 = Signal · 2 = Vcc · 3 = GND"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Signal</td><td>TTL serial signal (TTL Command)</td></tr>
            <tr><td>2</td><td>Vcc</td><td>Supply positive (Supply Voltage)</td></tr>
            <tr><td>3</td><td>GND</td><td>Supply negative, signal ground (Supply Ground)</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A black 3-pin connector (5264-3P, 2.5 mm pitch family). Wire colours and applicable models follow the physical unit and the supplied drawings.

All four pinouts share the same electrical and bus characteristics, summarised below:

| Item | Notes |
| --- | --- |
| Wires | 3: Signal (serial signal), Vcc (supply positive), GND (supply negative, signal ground) |
| Pinout | Identical across the four: 1 = Signal (TTL serial signal) · 2 = Vcc (supply positive) · 3 = GND (supply negative, signal ground) |
| How the signal travels | Single-ended half duplex, one data wire shared by transmit and receive (how the UART side becomes one Signal wire is shown in Figure 1); avoid star branches |
| Addressing | By ID; several servos are daisy-chained on one bus |
| Read-back | Yes — position, speed, voltage, temperature and more (see the memory table) |
| Matching debug board | `FE-URT2-C001` (see [Debug Boards and Adapters](../tools/adapters.md)) |
| Models on this site | SCS (`SC-` <small>18 models</small>), STS (`ST-` <small>20 models</small>), HLS (`HL-` <small>17 models</small>), HD (`HD-` <small>1 model</small>), <small>56 TTL models in total</small> |
| Read more | [Bus servo setup](bus.md) · [Protocol and parameters](../reference/index.md) |

### RS-485 bus {#rs-485}

RS-485 bus servos have two common pinouts with an identical harness: 4 wires, pinout 1 = A · 2 = B · 3 = V · 4 = G.

#### Pinout 1: 5264-4P terminal {#rs-485-conn-1}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/rs-485-connector.webp" alt="5264-4P terminal connector, pinout 1 = A · 2 = B · 3 = V · 4 = G"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>A</td><td>Differential signal wire, forming a pair with B</td></tr>
            <tr><td>2</td><td>B</td><td>Differential signal wire, forming a pair with A</td></tr>
            <tr><td>3</td><td>V</td><td>Supply positive</td></tr>
            <tr><td>4</td><td>G</td><td>Supply negative, signal ground</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A 4-pin connector (5264-4P, 2.5 mm pitch family).

#### Pinout 2: TJC25020-4P terminal {#rs-485-conn-2}

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/rs-485-connector-2.webp" alt="TJC25020-4P terminal connector, pinout 1 = A · 2 = B · 3 = V · 4 = G"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>A</td><td>Differential signal wire, forming a pair with B</td></tr>
            <tr><td>2</td><td>B</td><td>Differential signal wire, forming a pair with A</td></tr>
            <tr><td>3</td><td>V</td><td>Supply positive</td></tr>
            <tr><td>4</td><td>G</td><td>Supply negative, signal ground</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

A 4-pin connector (TJC25020-4P, 2.5 mm pitch family). It belongs to a different terminal family from pinout 1, so **the two must not be interchanged**.

The two pinouts have exactly the same pin order and harness; if an individual model differs, follow the physical unit and the supplied drawings.

| Item | Notes |
| --- | --- |
| Wires | 4: A, B (differential pair), supply positive (V), ground (G) |
| Connector | 5264-4P or TJC25020-4P (both 2.5 mm) — same pin order, different terminal families, **must not be interchanged** |
| Pinout | 1 = A · 2 = B · 3 = V · 4 = G; **A/B must not be swapped**; if an individual model differs, follow the physical unit and the supplied drawings |
| How the signal travels | Differential half duplex — logic read from the voltage difference between A and B; strong common-mode immunity, works over long runs |
| Addressing | By address (station number). The SMS protocol uses the same frame format as TTL and differs only in the physical layer, but `SM-` also contains MODBUS-RTU models with a different frame format, so **the model page's marking decides** (protocol details in [Protocol and parameters](../reference/index.md)) |
| Read-back | Yes, with the same capabilities as TTL |
| Matching debug board | `FE-URT2-C001` (the same board carries an RS-485 port; see [Debug Boards and Adapters](../tools/adapters.md)) |
| Models on this site | `SM-` family, <small>27 models in total</small> (mostly SMS protocol, plus MODBUS-RTU models) |
| Read more | [Bus servo setup](bus.md) · [SMS memory table](../reference/parameter/memory-sms.md) · [MODBUS-RTU Protocol](../reference/protocol/modbus.md) |

The V and G in the table above mean the same as Vcc and GND on the TTL side; the wording simply follows the model documents.

### PWM (pulse-width modulation) {#pwm-interface}

The PWM interface is shown here as the common 3-pin connector:

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/pwm-connector.webp" alt="PWM interface 3-pin connector, pinout 1 = GND · 2 = Vcc · 3 = Signal"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>GND</td><td>Supply negative, signal ground (black, brown)</td></tr>
            <tr><td>2</td><td>Vcc</td><td>Supply positive (red)</td></tr>
            <tr><td>3</td><td>Signal</td><td>PWM signal wire; pulse width sets the position (orange, yellow, white)</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

The PWM harness and pinout **vary by model**, with no common standard; follow your model's documents and the controller it is paired with.

| Item | Notes |
| --- | --- |
| Wires | Commonly 3: supply positive (V+), ground (GND), signal; **the actual set follows your model's documents** |
| Pinout | **Decided by the specific model and controller documents**; do not apply another model's |
| How the signal travels | A pulse with a period of about 20 ms, where pulse width sets the position (commonly 0.5–2.5 ms; see your model) |
| Addressing | No ID — one signal wire controls one servo, so several servos mean several wires |
| Read-back | No (some models can read back one-way on the signal wire; follow the documents) |
| Matching debug board | Programmable models can take parameters (travel limits and so on) from `FE-FRS1-C001` / `FE-SCPC-C003`; the procedure and tools are in [PWM servo setup](pwm.md); the signal comes from an MCU PWM output or an RC receiver |
| Models on this site | PWM family (`FT` / `FB` / `FS` / `FR` / `FI` prefixes), <small>86 models in total</small> |
| Read more | [PWM servo setup](pwm.md) · [PWM series specifications](../products/datasheets/pwm.md) |

### CAN bus (UAVCAN) {#can-fu}

The CAN interface is shown here with FU-8830: the harness has 6 pins in two groups — CAN group (pins 1–3) and PWM group (pins 4–6).

<table class="ft-pinout-wrap">
  <tbody>
    <tr>
      <td class="ft-pinout-imgcell"><img class="ft-pinout-img" src="../../assets/images/interfaces/can-connector.webp" alt="FU-8830 CAN-PWM combined connector, pinout 1 = GND · 2 = CAN-L · 3 = CAN-H · 4 = GND · 5 = Vcc · 6 = Signal"></td>
      <td class="ft-pinout-tabcell">
        <table class="ft-pinout-pins">
          <thead>
            <tr><th>Pin</th><th>Signal</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>GND</td><td>CAN group ground</td></tr>
            <tr><td>2</td><td>CAN-L</td><td>CAN differential signal wire, forming a pair with CAN-H</td></tr>
            <tr><td>3</td><td>CAN-H</td><td>CAN differential signal wire, forming a pair with CAN-L</td></tr>
            <tr><td>4</td><td>GND</td><td>PWM group ground</td></tr>
            <tr><td>5</td><td>Vcc</td><td>Supply positive</td></tr>
            <tr><td>6</td><td>Signal</td><td>PWM signal wire</td></tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

CAN communication uses the CAN group (the CAN-H / CAN-L pair and ground); power comes from Vcc and GND.

The CAN harness and pinout **vary by model**; follow the specific model's documents.

| Item | Notes |
| --- | --- |
| Wires | FU-8830 as an example: 6 pins in two groups of 3 — CAN group (GND, CAN-L, CAN-H) and PWM group (GND, Vcc, Signal); **other models follow their documents** |
| Pinout | 1 GND · 2 CAN-L · 3 CAN-H · 4 GND · 5 Vcc · 6 Signal (FU-8830, matching the image above) |
| How the signal travels | Differential bus with multi-master arbitration; the controller side needs a transceiver, and each end of the bus needs a 120 Ω termination resistor |
| Addressing | Every node has a unique NODE_ID |
| Baud rate | 1M from the factory, configurable 20K–1M (follow your model's documents) |
| Read-back | Yes, through UAVCAN paged registers; not compatible with SCS/STS/HLS memory tables |
| Matching debug board | `FE-SCPC-C003` (USB to CAN; see [Debug Boards and Adapters](../tools/adapters.md)) |
| Models on this site | FU family (`FU-`), <small>1 model in total</small> |
| Read more | [Bus servo setup](bus.md) · [UAVCAN Protocol](../reference/protocol/uavcan.md) |

!!! note "Pinout and harness follow the physical unit and the supplied drawings"
    Interface identification and wiring details are in [Power and Wiring](wiring.md); the pinout, wire colours and harness composition follow the physical unit and the supplied drawings, and you photograph the actual wiring as your record. The document status of a model and the entry point for requesting missing items are in [Product Selection](../products/index.md).

## Keep a result at each stage

| Stage | What this step needs | Record on completion | Main landing page | If it fails |
| --- | --- | --- | --- | --- |
| Model identification | Label, suffix and document revision | How the hardware maps to the documents | [Series and Interfaces](../products/series.md) | Request the missing documents from the model page |
| Wiring preparation | Supply, pinout, adapter/controller, common ground | Wiring photos and the actual configuration | [Power and Wiring](wiring.md) | Go through the pre-power checks item by item |
| Establishing communication | A matching debug board and interface, this model's factory baud rate | Identity response, raw ID and baud rate | [Bus servo setup](bus.md) | [Troubleshooting](../troubleshooting.md) |
| First-motion validation | No load, servo travel space cleared, accurate control parameters | Motion response, faults and the stop method | [First Motion](first-motion.md) · [PWM servo setup](pwm.md) | [Troubleshooting](../troubleshooting.md) |
| Software integration | A validated configuration and a matching example | Platform, code revision and a reproducible record | [SDK Overview](../sdk/index.md) · [PWM servo setup](pwm.md) | Go back to the validated example and compare item by item |
| Mechanical integration | Drawings, model, zero position and permitted travel | Assembly and interference validation record | [Mechanics and assembly](../mechanical/index.md) | Re-check the zero position and software limits |

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 205" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Order of stages 1 to 6; the dashed line is the PWM route, which skips the establishing-communication stage">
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

Figure 2 (Getting-started path · Stage order): the order of stages 1 to 6; the dashed line is the PWM route, which skips establishing communication; the stage names are in the table above.

"Establishing communication" applies to the bus routes only; the PWM route has no communication to establish, and both its signal confirmation and its first motion happen on the [PWM servo setup](pwm.md) page.

Some models currently have only a specification summary; dedicated pinouts, CAD or examples are not supplied. Check the model's document status rather than substituting generic parameters for missing information.
