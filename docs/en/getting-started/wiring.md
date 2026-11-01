# Power and Wiring

[Back to the getting-started path](index.md)

This page is the **physical layer shared by both routes** — [Bus servo setup](bus.md) and [PWM servo setup](pwm.md): identify the interface first, then wire up, and power on last. Workmanship and parameters always follow that model's documents (if you have already picked a reference model, the "Current reference model" banner at the top of the page is the entry to its tables; if not, find the model in [Product Selection](../products/index.md) first, then open the model page's "Downloads and completeness" section).

## Bill of materials {#checklist}

The parts below are shared by both routes; route-specific items are marked in the table. Model-related parameters always follow the documents.

| Item | Key points |
| --- | --- |
| Power supply | Voltage within the complete model's range; estimate current as "number of servos moving at once × per-servo peak demand" and leave margin; a USB port never carries motor power |
| Harness and terminal wires | Match the servo's interface; reserve length for the layout; wires that are too thin, too long or poorly contacted cause voltage drop and communication errors |
| Debug board or controller | Bus route: a matching USB debug board; PWM route: an MCU PWM output or an RC receiver (see [Debug Boards and Adapters](../tools/adapters.md)) |
| Host software and drivers (bus route) | The serial debug tool [UartAssist](https://gitee.com/ftservo/fddebug/blob/master/UartAssist.zip) ("host software" means the debugging software on your PC — open the download page and click "Download") and the debug board's driver |
| Parameter tool (PWM route, optional) | Only programmable models need it, for writing parameters (travel limits and so on); the tools and procedure are in [PWM servo setup](pwm.md) |
| Optional: multimeter, current-limited supply | Measure voltage and polarity before and after power-up; a current-limited supply works for the first no-load test, but the limit must not be so low that the voltage sags the moment it starts |

For the first power-up connect only one servo; the wiring and the checks are below.

## Interface categorisation

Start from the model prefix to determine the family and control interface (see [Series and Interfaces](../products/series.md)), then cross-check by counting the harness wires; this section lists only the common interface types and harnesses, and the actual interface shape, pinout and wire order follow the physical unit and the supplied drawings.

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 215" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Harness composition of the four interface types: TTL bus 3 wires (signal, V+, GND), RS-485 bus 4 wires (A, B, V+, GND), PWM 3 wires (signal, V+, GND), CAN bus 3 wires (CAN_H, CAN_L, GND; supply positive enters on the same connector's Vcc pin)">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif">
<text x="24" y="40" font-size="13" fill="currentColor">TTL bus</text>
<text x="24" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 wires</text>
<line x1="24" y1="82" x2="80" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="86" font-size="11.5" fill="currentColor" opacity="0.9">SIGNAL</text>
<line x1="24" y1="104" x2="80" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="108" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="24" y1="126" x2="80" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="88" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="190" y="40" font-size="13" fill="currentColor">RS-485 bus</text>
<text x="190" y="58" font-size="11.5" fill="currentColor" opacity="0.65">4 wires</text>
<line x1="190" y1="82" x2="246" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="86" font-size="11.5" fill="currentColor" opacity="0.9">A</text>
<line x1="190" y1="104" x2="246" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="108" font-size="11.5" fill="currentColor" opacity="0.9">B</text>
<line x1="190" y1="126" x2="246" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="130" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="190" y1="148" x2="246" y2="148" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="254" y="152" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="356" y="40" font-size="13" fill="currentColor">PWM</text>
<text x="356" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 wires</text>
<line x1="356" y1="82" x2="412" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="86" font-size="11.5" fill="currentColor" opacity="0.9">SIGNAL</text>
<line x1="356" y1="104" x2="412" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="108" font-size="11.5" fill="currentColor" opacity="0.9">V+</text>
<line x1="356" y1="126" x2="412" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="420" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>

<text x="522" y="40" font-size="13" fill="currentColor">CAN bus</text>
<text x="522" y="58" font-size="11.5" fill="currentColor" opacity="0.65">3 wires</text>
<line x1="522" y1="82" x2="578" y2="82" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="86" font-size="11.5" fill="currentColor" opacity="0.9">CAN_H</text>
<line x1="522" y1="104" x2="578" y2="104" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="108" font-size="11.5" fill="currentColor" opacity="0.9">CAN_L</text>
<line x1="522" y1="126" x2="578" y2="126" stroke="currentColor" stroke-width="2" opacity="0.75"/>
<text x="586" y="130" font-size="11.5" fill="currentColor" opacity="0.9">GND</text>
<text x="522" y="154" font-size="11" fill="currentColor" opacity="0.65">Supply positive enters on the same connector's Vcc pin</text>

<text x="24" y="190" font-size="11.5" fill="currentColor" opacity="0.65">Follow the physical unit and the supplied drawings</text>
</g>
</svg>
</div>

Figure 1 (Interface categorisation · Four harness types): how to identify them and what each harness contains:

1. Use the wire count to place the interface in one class; TTL and PWM both have 3 wires, so separate them by model prefix as well (see [Series and Interfaces](../products/series.md)).
2. Counting wires only tells you "which class", not "which wire is which" — **wire colours and pin order always follow the physical unit and the supplied drawings; never infer them from colours**.
3. The CAN connector (FU-8830) has 6 pins in two groups: the CAN group's GND, CAN-L and CAN-H carry communication, and supply positive comes from the same connector's Vcc pin (pinout in [Get started](index.md#can-fu)).

## Wiring topology

The two routes wire differently but share one rule: **communication and power are supplied separately, and they must share a common ground.**

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 220" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bus route wiring sketch: a PC reaches the bus servo through a USB debug board, motor power comes from an external supply, and the board and the supply share a ground">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="40" width="96" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="72" y="62" font-size="12" text-anchor="middle">PC</text>

<line x1="122" y1="57" x2="150" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="160,57 148,52 148,62" fill="currentColor" opacity="0.8"/>

<rect x="162" y="40" width="164" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="244" y="62" font-size="12" text-anchor="middle">USB debug board</text>

<line x1="328" y1="57" x2="414" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="424,57 412,52 412,62" fill="currentColor" opacity="0.8"/>
<text x="376" y="49" font-size="11.5" text-anchor="middle" opacity="0.85">Data</text>

<rect x="426" y="40" width="150" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="501" y="62" font-size="12" text-anchor="middle">Servo</text>

<polyline points="244,74 244,152 122,152 122,168" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>
<text x="258" y="120" font-size="11.5" opacity="0.85">Common ground (required)</text>

<rect x="24" y="168" width="196" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="122" y="190" font-size="12" text-anchor="middle">External power supply</text>

<line x1="222" y1="185" x2="489" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="499,185 487,180 487,190" fill="currentColor" opacity="0.8"/>
<text x="318" y="177" font-size="11.5" text-anchor="middle" opacity="0.85">V+ / GND</text>

<line x1="501" y1="74" x2="501" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="501" cy="185" r="3" fill="currentColor" opacity="0.8"/>
</g>
</svg>
</div>

Figure 2 (Bus route · Basic wiring): USB carries communication and powers the debug board itself, but never the servo motors; motor power must come from an external regulated supply, and the debug board's ground and the supply's ground must be connected.

The URT-2 debug board turns Figure 2's abstract chain into hardware: the TYPE-C side connects to a PC (with the serial debug tool — UartAssist in the bill of materials) or an MCU (choose one; see the note in the images), and the other side connects a TTL or RS-485 servo chain by interface type; motor power comes from the terminal block's external supply, with communication and power still on separate paths.

![URT-2 to TTL wiring](../../assets/images/wiring/urt-2-ttl-wiring-en.webp){ .ft-wiring-photo }

Figure 3 (Bus route · Example): URT-2 to TTL wiring:

1. Connect the TYPE-C side to a PC or an MCU (choose one).
2. Connect the other side to the TTL servo chain.
3. Motor power comes from the external supply terminal.
4. If the MCU is 3.3 V, power the debug board from USB instead.

![URT-2 to RS-485 wiring](../../assets/images/wiring/urt-2-rs485-wiring-en.webp){ .ft-wiring-photo }

Figure 4 (Bus route · Example): URT-2 to RS-485 wiring:

1. Connect the TYPE-C side to a PC or an MCU (choose one).
2. Connect the other side to the RS-485 servo chain.
3. Motor power comes from the external supply terminal.
4. If the MCU is 3.3 V, power the debug board from USB instead.

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 220" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="PWM route wiring sketch: the controller's PWM signal goes to the servo's signal wire, power comes from an independent supply, and the controller and the supply share a ground">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">
<rect x="24" y="40" width="200" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="124" y="62" font-size="12" text-anchor="middle">Controller PWM output</text>

<line x1="228" y1="57" x2="354" y2="57" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="364,57 352,52 352,62" fill="currentColor" opacity="0.8"/>
<text x="292" y="49" font-size="11.5" text-anchor="middle" opacity="0.85">Signal</text>

<rect x="366" y="40" width="150" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="441" y="62" font-size="12" text-anchor="middle">Servo</text>

<polyline points="124,74 124,168" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>
<text x="140" y="120" font-size="11.5" opacity="0.85">Common ground (required)</text>

<rect x="24" y="168" width="196" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="122" y="190" font-size="12" text-anchor="middle">External power supply</text>

<line x1="222" y1="185" x2="429" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="439,185 427,180 427,190" fill="currentColor" opacity="0.8"/>
<text x="292" y="177" font-size="11.5" text-anchor="middle" opacity="0.85">V+ / GND</text>

<line x1="441" y1="74" x2="441" y2="185" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="441" cy="185" r="3" fill="currentColor" opacity="0.8"/>
</g>
</svg>
</div>

Figure 5 (PWM route · Basic wiring): the signal comes only from the controller's PWM output (or an RC receiver); power is supplied independently, and the grounds must be common.

![PWM servo MCU wiring example](../../assets/images/wiring/pwm-mcu-wiring-en.webp){ .ft-wiring-photo }

Figure 6 (PWM route · Example): PWM MCU wiring:

1. The yellow wire is the PWM signal line — run it from the MCU's PWM output to the servo's signal pin.
2. Power V and G come from an external DC supply.
3. The supply's G and the MCU's GND must share a common ground (required).

<div class="ft-figure" style="margin:1.1rem 0 .35rem">
<svg viewBox="0 0 680 250" width="100%" style="display:block;height:auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CAN route wiring sketch: a PC reaches the differential bus CAN_H and CAN_L through a USB-to-CAN debug board with a built-in transceiver, a 120 ohm termination resistor sits at each end of the bus, and two servos hang as nodes in the middle">
<g font-family="Segoe UI, Helvetica, Arial, sans-serif" fill="currentColor">

<rect x="24" y="26" width="86" height="46" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="67" y="54" font-size="12" text-anchor="middle">PC</text>

<line x1="112" y1="49" x2="126" y2="49" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<polygon points="138,49 125,44 125,54" fill="currentColor" opacity="0.8"/>

<rect x="140" y="26" width="216" height="46" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="248" y="47" font-size="12" text-anchor="middle">USB-to-CAN debug board</text>
<text x="248" y="63" font-size="11.5" text-anchor="middle" opacity="0.65">transceiver built in</text>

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
<text x="395" y="208" font-size="12" text-anchor="middle">Servo</text>

<line x1="500" y1="116" x2="500" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="500" cy="116" r="3" fill="currentColor" opacity="0.8"/>
<line x1="524" y1="146" x2="524" y2="186" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<circle cx="524" cy="146" r="3" fill="currentColor" opacity="0.8"/>
<rect x="470" y="186" width="118" height="34" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.8"/>
<text x="529" y="208" font-size="12" text-anchor="middle">Servo</text>

</g>
</svg>
</div>

Figure 7 (CAN · Basic wiring): CAN adds a transceiver and two termination resistors on top of the bus — one 120 Ω at each end, with the nodes in the middle of the bus; the drawing shows only the differential pair — for ground and power see the hardware example in Figure 8 below, and FU-8830's pinout is in [Get started](index.md#can-fu).

![SCPC-3 debug board CAN wiring example](../../assets/images/wiring/scpc-3-can-wiring-en.webp){ .ft-wiring-photo }

Figure 8 (CAN · Example): CAN wiring with the SCPC-3 (FE-SCPC-C003):

1. USB-A goes straight to the PC, controlled by the host software.
2. The CAN interface's three wires G, CAN-L and CAN-H go to the servo (matching FU-8830's CAN group).
3. Power V comes from an external DC supply and shares its ground with G.
4. The servo's bottom-row yellow S wires stay unconnected.
5. The board's 120 Ω termination resistor is switched on as the bus requires (see [Debug Boards and Adapters](../tools/adapters.md)).

## Supply capacity

### Working voltage ranges by family

| Family | Common range across models | Notes |
| --- | --- | --- |
| SCS (`SC-`) | 3.7–8.4 V, mostly 4.8–7.4 V | Entry-level serial bus |
| STS (`ST-`) | 4.8–14 V, commonly 4.8–12 V | Mainstream all-rounder |
| SMS (`SM-`) | 9–25.2 V, mainly 12 V and 24 V | RS-485 |
| HLS (`HL-`) | 4.5–14 V, commonly 9–12.6 V | Constant force |
| HD (`HD-`) | 4–8.4 V | <small>1 model for now</small> |
| FU (`FU-`) | 6–8.4 V | CAN |
| PWM (`FT` / `FB` / `FS` / `FR` / `FI`) | Mostly 3–9 V, plus 12 V and 16–28 V variants | Wide mechanical variety |

Allowed ranges differ between models within one family — the table only shows the distribution; **always check the datasheet for your exact model**, and when the website's parameter table and the supplied PDF disagree, the model page's marking decides.

- For multi-servo projects, supply in groups, add suitable decoupling near the bus, and keep a reliable common ground.
- When testing with a current-limited supply for the first time, the limit must not be so low that the voltage sags the moment it starts, and do not raise it blindly before verifying.

## Bus rules {#bus-rules}

- IDs on one bus must be unique, and the baud rate must match.
- TTL, RS-485 and CAN each need their own physical interface and must not be cross-connected.
- Avoid long star branches and loose connectors; complex RS-485 networks need termination designed against cable length and speed.
- CAN needs a transceiver — use a USB-to-CAN debug board (e.g. FE-SCPC-C003); node addresses (NODE_ID) must be unique, and the differences are in [Bus servo setup](bus.md).
- Cut the power before unplugging servos or the supply, or changing any wiring.

## Pre-power checks

**Shared by both routes**

| Check | Confirm |
| --- | --- |
| Model | The full suffix matches the label |
| Voltage | The supply output matches the model's datasheet |
| Polarity | V+, GND and signal/A/B follow the physical unit and the supplied drawings |
| Mechanical | The output shaft can move safely, without pinching or hitting a limit |
| Quantity | Only one servo connected the first time |

**Added per route**

| Route | Additional checks |
| --- | --- |
| Bus (TTL / RS-485 / CAN) | The debug board matches the interface type; IDs are unique; the baud rate matches; the CAN node address is confirmed |
| PWM | The MCU's PWM output is off while wiring; period and pulse width are set per the documents; the signal level matches the MCU |

Power up only after both tables check out — that completes the wiring self-check.

## Record when done

Record the complete model and suffix, the supply's model and measured output voltage, the interface type and photos of the actual wiring, the item-by-item pre-power check results, and the date. Re-check after changing the supply, the cables or the interface type; do not reuse this record.

## Next steps

- [Bus servo setup](bus.md) · [PWM servo setup](pwm.md)
- [Debug Boards and Adapters](../tools/adapters.md)
- [Troubleshooting](../troubleshooting.md)
