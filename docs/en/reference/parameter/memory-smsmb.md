# Magnetically Encoded SMSMB Servo - Memory Table

For SMSMB series servos, which use the standard MODBUS-RTU protocol. MODBUS holding registers are 16-bit and two-byte fields are transmitted with the **high byte first**; "Address (PLC)" is the corresponding MODBUS holding-register address (4xxxx).

<style>
  .md-typeset table:not([class]) { display: table; width: 100%; table-layout: fixed; }
  .md-typeset table:not([class]) th { min-width: 0; padding: .6em .4em; }
  .md-typeset table:not([class]) td { min-width: 0; padding: .6em .4em; }
  .md-typeset table:not([class]) td, .md-typeset table:not([class]) th { overflow-wrap: anywhere; }
  .md-typeset table:not([class]) th:nth-child(1), .md-typeset table:not([class]) td:nth-child(1) { width: 44px; }
  .md-typeset table:not([class]) th:nth-child(2), .md-typeset table:not([class]) td:nth-child(2) { width: 49px; }
  .md-typeset table:not([class]) th:nth-child(3), .md-typeset table:not([class]) td:nth-child(3) { width: 54px; }
  .md-typeset table:not([class]) th:nth-child(4), .md-typeset table:not([class]) td:nth-child(4) { width: 72px; }
  .md-typeset table:not([class]) th:nth-child(5), .md-typeset table:not([class]) td:nth-child(5) { width: 38px; }
  .md-typeset table:not([class]) th:nth-child(6), .md-typeset table:not([class]) td:nth-child(6) { width: 60px; }
  .md-typeset table:not([class]) th:nth-child(7), .md-typeset table:not([class]) td:nth-child(7) { width: 30px; }
  .md-typeset table:not([class]) th:nth-child(8), .md-typeset table:not([class]) td:nth-child(8) { width: 60px; }
  .md-typeset table:not([class]) th:nth-child(9), .md-typeset table:not([class]) td:nth-child(9) { width: 58px; }
  /* §4 workflow tables: column widths by content, not the memory table widths above */
  .md-typeset .ft-t4 table:not([class]) th:nth-child(1), .md-typeset .ft-t4 table:not([class]) td:nth-child(1) { width: 8%; }
  .md-typeset .ft-t4 table:not([class]) th:nth-child(3), .md-typeset .ft-t4 table:not([class]) td:nth-child(3) { width: 22%; }
  .md-typeset .ft-t3a table:not([class]) th:nth-child(1), .md-typeset .ft-t3a table:not([class]) td:nth-child(1) { width: 28%; }
  .md-typeset .ft-t3a table:not([class]) th:nth-child(3), .md-typeset .ft-t3a table:not([class]) td:nth-child(3) { width: 18%; }
  .md-typeset .ft-t3b table:not([class]) th:nth-child(1), .md-typeset .ft-t3b table:not([class]) td:nth-child(1) { width: 14%; }
  .md-typeset .ft-t3b table:not([class]) th:nth-child(2), .md-typeset .ft-t3b table:not([class]) td:nth-child(2) { width: 34%; }
  @media screen and (max-width: 40em) {
    .md-typeset table:not([class]) { table-layout: auto; }
    .md-typeset table:not([class]) th, .md-typeset table:not([class]) td { width: auto; }
  }
</style>

## 1 Servo Communication Protocol

Servos use the standard MODBUS-RTU protocol. Factory serial defaults: baud rate 115200, 8 data bits, no parity, 1 stop bit; configurable baud rate range 4800~256Kbps, default communication address (station number) 1.

For the frame layout and function codes, see [MODBUS-RTU Protocol](../protocol/modbus.md).

## 2 Servo Memory Table Definition

### 2.1 Version Information

| Address (DEC) | Address (HEX) | Address (PLC) | Function | Bytes | Initial value | Access | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0x0 | 40001 | Firmware version | 2 | – | R | – | – |  |
| 1 | 0x1 | 40002 | Servo version | 2 | – | R | – | – |  |
| 2 | 0x2 | 40003 | Firmware release date (year) | 2 | – | R | – | – |  |
| 3 | 0x3 | 40004 | Firmware release date (month) | 2 | – | R | – | – |  |

### 2.2 EEPROM Configuration

| Address (DEC) | Address (HEX) | Address (PLC) | Function | Bytes | Initial value | Access | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="reg-10"></a>10 | 0x0A | 40011 | ID | 2 | 1 | R/W | 1~247 | ID | Unique identifier on the bus; no duplicate ID may appear on the same bus; ID 0 (0x00) is the broadcast ID |
| <a id="reg-11"></a>11 | 0x0B | 40012 | Baud rate | 2 | 2 | R/W | 0~9 | None | 0-9 correspond to baud rates: 256000(0), 128000(1), 115200(2), 57600(3), 56000(4), 38400(5), 19200(6), 14400(7), 9600(8), 4800(9) |
| <a id="reg-12"></a>12 | 0x0C | 40013 | Return delay | 2 | 500 | R/W | 0~500 | 1us | 0 means the minimum return delay; the maximum settable return delay is 500us |
| <a id="reg-13"></a>13 | 0x0D | 40014 | Minimum angle limit | 2 | 0 | R/W | 0~4095 | 0.0879° | Sets the lower limit of the travel range; the value must be smaller than the maximum angle limit; 0 in multi-turn absolute position control |
| <a id="reg-14"></a>14 | 0x0E | 40015 | Maximum angle limit | 2 | 4095 | R/W | 0~4095 | 0.0879° | Sets the upper limit of the travel range; the value must be greater than the minimum angle limit; 0 in multi-turn absolute position control |
| <a id="reg-15"></a>15 | 0x0F | 40016 | Position calibration | 2 | 0 | R/W | -2047~2047 | 0.0879° | Calibration range -2047~2047; writing 4 to fault reset (134) auto-computes the centre (2048) calibration value and stores it in this address |
| <a id="reg-16"></a>16 | 0x10 | 40017 | Operating mode | 2 | 0 | R/W | 0~4 | None | 0: servo mode 1: constant-speed mode 2: reserved 3: special mode (torque is switched off automatically when the goal position is reached) 4: stepper mode |
| 17 | 0x11 | 40018 | Position closed-loop P coefficient | 2 | – | R/W | 0~254 | None | Controls the proportional coefficient of the motor |
| 18 | 0x12 | 40019 | Position closed-loop D coefficient | 2 | – | R/W | 0~254 | None | Controls the derivative coefficient of the motor |
| 19 | 0x13 | 40020 | Position closed-loop I coefficient | 2 | 0 | R/W | 0~254 | None | Controls the integral coefficient of the motor |
| 20 | 0x14 | 40021 | Velocity loop P coefficient | 2 | – | R/W | 0~254 | None | Speed-loop proportional coefficient in constant-speed motor mode (mode 1) |
| 21 | 0x15 | 40022 | Velocity loop I coefficient | 2 | – | R/W | 0~254 | None | Speed-loop integral coefficient in constant-speed motor mode (mode 1) |

### 2.3 SRAM Control

| Address (DEC) | Address (HEX) | Address (PLC) | Function | Bytes | Initial value | Access | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="reg-128"></a>128 | 0x80 | 40129 | Goal position | 2 | 0 | R/W | -32768~32767 | 0.0879° | Absolute position control; the maximum corresponds to the maximum effective angle |
| <a id="reg-129"></a>129 | 0x81 | 40130 | Torque switch | 2 | 0 | R/W | 0~1 | None | Write 0: torque output off; write 1: torque output on |
| <a id="reg-130"></a>130 | 0x82 | 40131 | Acceleration | 2 | Acceleration default value | R/W | 0~65535 | 8.79°/s² | If set to 0 the servo accelerates at its maximum acceleration; assigned at power-on from the "acceleration default value (405)" |
| <a id="reg-131"></a>131 | 0x83 | 40132 | Running speed | 2 | Speed default value | R/W | 0~65535 | 0.732RPM | Assigned at power-on from the "speed default value (406)" |
| <a id="reg-132"></a>132 | 0x84 | 40133 | Torque limit | 2 | Torque limit default value | R/W | 0~1000 | 0.1% | The initial value is assigned at power-on from the torque limit default value (404); you can modify it to control the maximum torque output. Note that changing this torque limit also affects the rotation speed, reducing the maximum no-load speed proportionally |
| <a id="reg-133"></a>133 | 0x85 | 40134 | Lock flag | 2 | 1 | R/W | 0~1/128 | None | Write 0 to close the EEPROM write lock: values written to EEPROM addresses persist after power-off; write 1 to open the write lock: values written to EEPROM addresses do not persist; write 128 to close the factory-parameter write lock |
| <a id="reg-134"></a>134 | 0x86 | 40135 | Fault reset | 2 | 0 | R/W | 0~65535 | None | Setting the corresponding bit to 1 resets that fault; on success the corresponding bit is cleared; see Special Byte Explanation for details |

### 2.4 SRAM Feedback

| Address (DEC) | Address (HEX) | Address (PLC) | Function | Bytes | Initial value | Access | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="reg-256"></a>256 | 0x100 | 40257 | Servo status | 2 | 0 | R | – | None | A bit set to 1 indicates the corresponding error; see Special Byte Explanation for details |
| <a id="reg-257"></a>257 | 0x101 | 40258 | Present position | 2 | 0 | R | – | 0.0879° | Feedback of the present position; in absolute position control the maximum corresponds to the maximum effective angle |
| <a id="reg-258"></a>258 | 0x102 | 40259 | Present speed | 2 | 0 | R | – | 0.732RPM | Rotational speed feedback of the motor |
| <a id="reg-259"></a>259 | 0x103 | 40260 | Output PWM | 2 | 0 | R | – | 0.1% | Duty cycle of the output driving the motor |
| <a id="reg-260"></a>260 | 0x104 | 40261 | Present voltage | 2 | 0 | R | – | 0.1V | Current working voltage of the servo |
| <a id="reg-261"></a>261 | 0x105 | 40262 | Present temperature | 2 | 0 | R | – | °C | Current internal working temperature of the servo |
| <a id="reg-262"></a>262 | 0x106 | 40263 | Moving flag | 2 | 0 | R | – | None | 1 while the servo is moving, 0 when the goal is reached and the servo stops |
| <a id="reg-263"></a>263 | 0x107 | 40264 | Present current | 2 | 0 | R | – | 6.5mA | Maximum measurable current is 500 * 6.5mA = 3250mA |

### 2.5 Factory Parameters

| Address (DEC) | Address (HEX) | Address (PLC) | Function | Bytes | Initial value | Access | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="reg-384"></a>384 | 0x180 | 40385 | Moving detection threshold | 2 | – | Default | – | None | Servo factory default parameter |
| 385 | 0x181 | 40386 | D control time | 2 | – | Default | – | None | Servo factory default parameter |
| <a id="reg-386"></a>386 | 0x182 | 40387 | Maximum speed limit | 2 | – | Default | 0~32767 | 0.732RPM | Servo factory default parameter |
| 387 | 0x183 | 40388 | H-bridge dead time | 2 | – | Default | – | – | Servo factory default parameter |
| 388 | 0x184 | 40389 | Acceleration limit | 2 | – | Default | 0~65535 | 8.79°/s² | Servo factory default parameter |
| 389 | 0x185 | 40390 | Startup torque | 2 | – | Default | 0~1000 | 0.1% | Sets the minimum output startup torque of the servo; 1000 = 100% * stall torque |
| 390 | 0x186 | 40391 | Clockwise deadband | 2 | – | Default | 0~32 | 0.0879° |  |
| 391 | 0x187 | 40392 | Counter-clockwise deadband | 2 | – | Default | 0~32 | 0.0879° |  |
| 392 | 0x188 | 40393 | Phase | 2 | – | Default | 0~255 | None | Special function byte; do not modify unless specifically required, see Special Byte Explanation for details |
| <a id="reg-393"></a>393 | 0x189 | 40394 | Protection switch | 2 | – | Default | 0~255 | None | Set a bit to 1 to enable the corresponding protection, set it to 0 to disable it; see Special Byte Explanation for details |
| <a id="reg-394"></a>394 | 0x18A | 40395 | LED alarm condition | 2 | – | Default | 0~255 | None | Set a bit to 1 to enable the flashing alarm, set it to 0 to disable it; see Special Byte Explanation for details |
| <a id="reg-395"></a>395 | 0x18B | 40396 | Maximum temperature limit | 2 | – | Default | 0~100 | °C | Maximum working temperature limit; if set to 70 the maximum temperature is 70 °C; the setting resolution is 1 °C |
| <a id="reg-396"></a>396 | 0x18C | 40397 | Maximum input voltage | 2 | – | Default | Minimum input voltage~360 | 0.1V | If set to 80 the maximum working voltage limit is 8.0V; the setting resolution is 0.1V |
| <a id="reg-397"></a>397 | 0x18D | 40398 | Minimum input voltage | 2 | – | Default | 0~Maximum input voltage | 0.1V | If set to 40 the minimum working voltage limit is 4.0V; the setting resolution is 0.1V |
| <a id="reg-398"></a>398 | 0x18E | 40399 | Overload current | 2 | – | Default | 0~511 | 6.5mA | Overload protection current of the servo |
| <a id="reg-399"></a>399 | 0x18F | 40400 | Overcurrent protection time | 2 | – | Default | 0~5000 | 1ms | Longest working time with the current above the overload current |
| <a id="reg-400"></a>400 | 0x190 | 40401 | Protection torque | 2 | – | Default | 0~1000 | 0.1% | Output torque after entering overload protection; e.g. 200 means 20% of the maximum torque |
| <a id="reg-401"></a>401 | 0x191 | 40402 | Overload torque | 2 | – | Default | 0~1000 | 0.1% | Maximum torque threshold for triggering overload protection; e.g. 800 means 80% of the maximum torque |
| <a id="reg-402"></a>402 | 0x192 | 40403 | Overload protection time | 2 | – | Default | 0~5000 | 1ms | Longest working time with the torque above the overload torque |
| <a id="reg-403"></a>403 | 0x193 | 40404 | Angle resolution | 2 | 1 | Default | 1~128 | None | Magnification factor of the sensor's minimum resolution angle; changing it extends the control range |
| <a id="reg-404"></a>404 | 0x194 | 40405 | Torque limit default value | 2 | 1000 | Default | 0~1000 | 0.1% | Power-on default for the torque limit |
| <a id="reg-405"></a>405 | 0x195 | 40406 | Acceleration default value | 2 | – | Default | 0~65535 | 8.79°/s² | Power-on default for acceleration |
| <a id="reg-406"></a>406 | 0x196 | 40407 | Speed default value | 2 | – | Default | 0~32767 | 0.732RPM | Power-on default for speed |

## 3 Special Byte Explanation

### 3.1 Servo Phase

**Bit (weight)**: Description

- BIT0 (1): Drive direction phase; (0) forward, (1) reverse
- BIT1 (2): Driver bridge mode; (0) brushless, (1) brushed, takes effect after reboot
- BIT2 (4): Torque auto switch; (0) auto-on, (1) command-on, firmware >= 20.9
- BIT3 (8): Automatic status reset; (0) auto reset, (1) command reset, firmware >= 20.9
- BIT4 (16): Angle feedback mode; (0) single-turn angle feedback, (1) full-angle feedback
- BIT5 (32): ----
- BIT6 (64): PWM frequency, (0) 24kHz, (1) 16kHz
- BIT7 (128): Position feedback direction phase, (0) forward, (1) reverse

!!! tip "Note"
    If multiple bits are set at the same time, the phase value is the sum of the bit values. Example: with an original phase value of 0, if the servo runs in reverse, the phase value is 128+1=129;

### 3.2 Servo Status

Servo status: 0 means normal, 1 means abnormal

**Bit (weight)**: Description

- BIT0 (1): Voltage status
- BIT1 (2): Magnetic encoder status
- BIT2 (4): Temperature status
- BIT3 (8): Current status
- BIT4 (16): Torque status: 0 means torque off, 1 means torque on
- BIT5 (32): Load status

!!! tip "Note"
    If multiple statuses occur at the same time, the status value is the sum of the bit values. Example: over-voltage/under-voltage together with servo overheating gives a status value of 4+1=5;

### 3.3 Protection Switch

Unload condition: 0 means off, 1 means on

**Bit (weight)**: Description

- BIT0 (1): Voltage protection
- BIT1 (2): Magnetic encoder protection
- BIT2 (4): Overheat protection
- BIT3 (8): Overcurrent protection
- BIT4 (16): ----
- BIT5 (32): Load overload

!!! tip "Note"
    If multiple bits are set at the same time, the unload condition value is the sum of the bit values. Example: with voltage protection and overheat protection enabled together, the unload condition value is 4+1=5;

### 3.4 LED Alarm Condition

LED alarm condition: 0 means off, 1 means on

**Bit (weight)**: Description

- BIT0 (1): Voltage alarm
- BIT1 (2): Magnetic encoder alarm
- BIT2 (4): Overheat alarm
- BIT3 (8): Overcurrent alarm
- BIT4 (16): ----
- BIT5 (32): Load overload alarm

!!! tip "Note"
    If multiple bits are set at the same time, the LED alarm condition value is the sum of the bit values. Example: with the voltage alarm and the overheat alarm enabled together, the alarm condition value is 4+1=5;

### 3.5 Fault Reset

Fault reset: 0 means invalid, 1 means reset

**Bit (weight)**: Description

- BIT0 (1): Reset overload fault; with auto-reset enabled, reversing the goal and closing the torque switch can reset the fault
- BIT1 (2): Reset overcurrent fault; with auto-reset enabled, reversing the goal and closing the torque switch can reset the fault
- BIT2 (4): Centre setting, the current position is set to the 2048 centre
- BIT3 (8): ----
- BIT4 (16): ----
- BIT5 (32): Reset over-voltage/under-voltage; once the voltage returns to normal, write 32 to reset the over-voltage/under-voltage status; with auto-reset enabled, the fault resets automatically once the voltage returns to normal
- BIT6 (64): Reset overheat status; once the temperature returns to normal, write 64 to reset the overheat status; with auto-reset enabled, the fault resets automatically once the temperature returns to normal
- BIT7 (128): Reset magnetic encoder status; once the magnetic encoder is connected normally, write 128 to reset the magnetic encoder status; with auto-reset enabled, the fault resets automatically once the magnetic encoder is connected normally

!!! tip "Note"
    If multiple bits are set at the same time, the values of reset-overload-fault and reset-overcurrent-fault are summed. Example: resetting the overload fault together with the overcurrent fault gives a reset value of 1+2=3;

!!! warning "Do not reuse addresses across families"
    Other series may use the same address with a different meaning: address 16 is **maximum torque** in HLS but **operating mode** in this series; address 20 is **LED alarm condition** in HLS but **velocity loop P coefficient** in this series. Return to [Bus Protocol](../protocol/index.md) and select the matching memory table.

## 4 Common Workflows

- Scope: once the connection is up, day-to-day work on the servo comes down to reading and writing a handful of registers, and this section collects the common ones by task; **how to build the instruction frames is out of scope here** — see [MODBUS-RTU Protocol](../protocol/modbus.md).
- Numbering and function codes: all numbers below refer to the "Address (DEC)" column of this table, while PLC programming software uses the "Address (PLC)" column; read with function code **03** and write a single register with **06**; two-byte fields are **high byte first**, and the CRC16 is **low byte first**.
- Online check: this protocol has no PING instruction, so check whether a slave is online with "**read register 0 (firmware version) and expect an answer**".

### 4.0 Before You Start

- EEPROM area (2.2, 10~21): write [133 Lock flag](#reg-133) = 0 before changing anything, and write 1 back afterwards, otherwise the value is not saved. Measured: **with the lock flag at 1 a write is still accepted and takes effect immediately, but it does not survive power-off**; enabling ([129 Torque switch](#reg-129)) does not affect saving.
- SRAM area (2.3, 128~134): write directly, effective immediately, lost at power-off — good for trial writes; [133 Lock flag](#reg-133) itself lives here, so writing it needs no unlock.
- 0~3 in 2.1 and 256~263 in 2.4 are read-only; reading them does not change the servo state.
- The 2.5 factory-parameter area (384~406) has "Default" access: **measured — it can be changed** by first writing **128** to [133 Lock flag](#reg-133) to release the factory-parameter write lock, then writing 1 back when done; **the value persists across power-off**, see 4.6 for the steps.
- Position registers in this series count in "minimum resolution angle": by default ([403 Angle resolution](#reg-403) = 1) a full turn is 4096 counts and each count is 0.0879° (360° ÷ 4096) — that is the "count" used below; with 403 set to K one count becomes K × 0.0879°. Positions are **signed**: write a negative goal in two's complement and the sign decides the direction — this table has no direction bit.

### 4.1 Getting the Servo Moving

**Goal:** turn the output shaft through a small angle for the first time.

<div class="ft-t4" markdown>

| Step | Action | Register | Value / example |
|---|---|---|---|
| 1 | Read the present position, call it P | [257 Present position](#reg-257) | read-only, e.g. 2048 |
| 2 | Drop the torque limit to 30% | [132 Torque limit](#reg-132) | 300 (0.1%; the power-on default comes from [404](#reg-404) = 1000) |
| 3 | Set the running speed | [131 Running speed](#reg-131) | 100 (100 × 0.732 RPM ≈ 73 RPM) |
| 4 | Turn the torque output on | [129 Torque switch](#reg-129) | 1 |
| 5 | Write the goal position | [128 Goal position](#reg-128) | P + 200 (about 17.6°) |

</div>

**Turning by angle**

[128 Goal position](#reg-128) takes an absolute position, so "turn 90°" first needs a reference point. One count is 0.0879°, and 90° is exactly 1024 counts.

<div class="ft-t3a" markdown>

| Desired result | How to work it out | Worked example |
|---|---|---|
| Turn another 90° from the present position (recommended) | read [257 Present position](#reg-257) as P, goal = P ± (90° ÷ 0.0879°) | P ± 1024 |
| Turn 90° from the start of the travel | goal = 90° ÷ 0.0879° | 1024 (when 13 = 0) |

</div>

- Try P + 1024 first; if it turns the wrong way, use P − 1024. Which side adds depends on how the horn is mounted.
- If the result is negative, just write the negative number (e.g. −1024): this table has no direction bit and the sign of the goal sets the direction.
- The goal must stay within [13 Minimum angle limit](#reg-13) / [14 Maximum angle limit](#reg-14) (see 4.3).

**Notes:**

- [132 Torque limit](#reg-132) is in SRAM: effective immediately, lost at power-off, and re-loaded from [404 Torque limit default value](#reg-404) at power-on, so 132 is the easy one to change for a trial; to make it stick, change 404 instead (2.5 factory parameter, so write **128** to [133 Lock flag](#reg-133) first to unlock).
- [131 Running speed](#reg-131) and [130 Acceleration](#reg-130) are also in SRAM and are loaded at power-on from [406 Speed default value](#reg-406) / [405 Acceleration default value](#reg-405); writing 0 to 130 means the servo accelerates at its maximum acceleration.
- Changing the [132](#reg-132) torque limit also affects the rotation speed: the lower the limit, the lower the maximum no-load speed, proportionally.

**Check:** while moving, [262 Moving flag](#reg-262) is 1 and returns to 0 on arrival; [257 Present position](#reg-257) should then equal the goal (the boundary value if clamped by the travel range).

### 4.2 Midpoint Calibration

**Goal:** make goal position 2048 correspond to the pose in which the horn is mounted square. The magnetic encoder zero is fixed to the factory shaft angle, and mounting a horn usually introduces an offset — this step puts the zero back where it belongs.

**Register:** [134 Fault reset](#reg-134) (write 4, i.e. BIT2 centre setting).

**Steps:**

- First turn the output shaft by hand to the pose in which the horn should sit square (you can take the horn off, calibrate, then refit it).
- Write [134 Fault reset](#reg-134) = 4: the servo then treats **the present position** as 2048 (half a turn) and the computed offset is stored automatically in [15 Position calibration](#reg-15) (EEPROM, so it persists; **measured: no unlock of 133 is needed**) — no manual edit required.

**Notes:**

- The shaft should be unloaded and still during calibration; every execution turns "wherever it is now" into 2048, so repeating it accumulates offset.
- After calibration the whole 0~4095 zero point shifts: position readings taken before are invalid. If the travel limits are still the factory 0 / 4095 (full turn), they still cover a full turn after the shift and need no change; if you set a custom range, the values in [13 Minimum angle limit](#reg-13) / [14 Maximum angle limit](#reg-14) now refer to the shifted physical angle and must be set again against the new zero (see 4.3).
- After a power cycle, read [257 Present position](#reg-257) again to confirm the calibration held.

**Check:** after writing, [257 Present position](#reg-257) should read 2048; then write [128 Goal position](#reg-128) = 2048 and the shaft should not move at all.

### 4.3 Setting the Travel Range

**Goal:** limit how far the output shaft may turn.

**Registers:** [13 Minimum angle limit](#reg-13) and [14 Maximum angle limit](#reg-14), in minimum resolution angle (0.0879°); both are in the EEPROM area (2.2), so unlock [133 Lock flag](#reg-133) before writing.

**Steps:**

- Convert the boundaries you want into counts (angle ÷ 0.0879°, see "Turning by angle" in 4.1).
- Write [13](#reg-13) and [14](#reg-14); 13 must be smaller than 14; write [133 Lock flag](#reg-133) = 0 first and set it back to 1 afterwards.

**Notes:**

- Factory defaults are 13 = 0 and 14 = 4095, i.e. a full turn.
- Setting both 13 and 14 to 0 enters multi-turn absolute position control (both rows note "0 in multi-turn absolute position control"), which is no longer bound to a single turn, and the ±32767 of [128 Goal position](#reg-128) covers about ±8 turns; treat this mechanism as measured-only. To return to normal mode, write both limits again (unlock [133 Lock flag](#reg-133) first). The number of turns also depends on [403 Angle resolution](#reg-403) in 2.5 (see its row).
- The limits only constrain goal position commands; an external force can still push the shaft past them.

**Check:** first set [14 Maximum angle limit](#reg-14) to 2048 (EEPROM, so unlock first), then write [128 Goal position](#reg-128) = 3000; the shaft should stop at 2048 counts and go no further.

### 4.4 Changing the ID

**Goal:** change the slave address of the servo; do this before building a multi-servo bus.

**Registers:** [10 ID](#reg-10), [133 Lock flag](#reg-133).

**Pitfalls:**

- Only write it when this is the only servo on the bus; with several servos, power them one at a time.
- Writing through the broadcast address (0) changes every slave on the bus at once, and slaves **do not answer** a broadcast frame — do not wait for a reply.
- ID range 1~247; never duplicate an ID on the same bus.
- After a successful write the servo answers on the new ID at once and no longer answers on the old one; the re-lock and any status read afterwards must use the new ID in the slave-address byte — sending with the old ID only times out.

**Steps:** confirm this is the only servo on the bus → write [133](#reg-133) = 0 → write [10](#reg-10) = new ID → **using the new ID** write [133](#reg-133) = 1.

**Check:** reading [10 ID](#reg-10) (or register 0, the firmware version) with the new ID should answer, and the old ID should not.

### 4.5 Changing the Baud Rate

**Goal:** change the communication baud rate to match the host. Factory default is 115200 (gear 2).

**Registers:** [11 Baud rate](#reg-11), [133 Lock flag](#reg-133); for several servos you can set [12 Return delay](#reg-12) as well.

**Pitfalls:**

- What you write is the **gear number 0~9, not the baud rate itself** (2=115200, 1=128000, 0=256000 … full mapping in row 11 of the 2.2 table).
- **The current connection drops the moment the write succeeds**: the servo switches to the new gear at once and stops answering on the old rate, so reconnect at the new rate (change the rate and reopen the port in your serial tool, or reinitialise the UART on the host) before sending anything else — the re-lock included; with a wrong gear you can only retry gear by gear.
- The host and every slave on the bus must use the same gear; a mixed bus does not communicate.
- [12 Return delay](#reg-12) (0~500 μs, factory 500) is not a second ID: with several servos on one bus it staggers their reply slots per slave; it is in the EEPROM as well, so the unlock procedure is the same.

**Steps:** unlock as described in [4.0 Before You Start](#40-before-you-start) → write [11](#reg-11) = new gear (**the connection drops here**) → reconnect at the new rate → write [133](#reg-133) = 1.

**Check:** reconnect at the new rate and read register 0 (firmware version); an answer is all you need. For lost connections see [Troubleshooting](../../troubleshooting.md).

### 4.6 Configuring Protection

**Goal:** set temperature, voltage, current and overload protection so a stall does not damage the servo.

**Registers:**

<div class="ft-t3b" markdown>

| Role | Register | Notes |
|---|---|---|
| Temperature threshold | [395 Maximum temperature limit](#reg-395) | °C; crossing it sets BIT2 of [256](#reg-256) |
| Voltage threshold | [396 Maximum input voltage](#reg-396) / [397 Minimum input voltage](#reg-397) | 0.1 V; 397 set to 40 means 4.0 V (set it for your supply voltage) |
| Current threshold | [398 Overload current](#reg-398) / [399 Overcurrent protection time](#reg-399) | 398 is 6.5 mA per count (0~511), 399 is 1 ms per count (0~5000) |
| Whether to unload the output | [393 Protection switch](#reg-393) | bit-wise enable of voltage, magnetic encoder, overheat, overcurrent and load, with bit definitions in [3.3 Protection Switch](#33-protection-switch) |
| Whether to flash the LED | [394 LED alarm condition](#reg-394) | a separate channel; it flashes only on models with an LED, bit definitions in [3.4 LED Alarm Condition](#34-led-alarm-condition) |
| Overload torque drop | [401 Overload torque](#reg-401) / [402 Overload protection time](#reg-402) / [400 Protection torque](#reg-400) | once the load exceeds 401 (800 = 80%) for the time in 402, the output torque drops to the protection torque in 400 (e.g. 200 = 20%) |

</div>

All of the above are in the 2.5 factory-parameter area with "Default" access: **measured** — to write them, first write **128** to [133 Lock flag](#reg-133) to release the factory-parameter write lock, then write 1 back when done; the value persists across power-off.

**Key points:**

- Temperature, voltage and current protection need both conditions to fire: the matching bit of [393 Protection switch](#reg-393) set to 1 (that item enabled) **plus** the measured value crossing the threshold in [395](#reg-395)~[397](#reg-397) or [398](#reg-398) → that protection acts (unloads the output); with the bit at 0 it never acts.
- Overload is a separate chain: once the load exceeds [401 Overload torque](#reg-401) for [402 Overload protection time](#reg-402), the output torque drops to [400 Protection torque](#reg-400); whether the output is also unloaded is decided by BIT5 (load overload) of [393](#reg-393).
- [256 Servo status](#reg-256) reflects the detection layer: the bit is set as soon as the threshold is crossed, whether or not [393](#reg-393) is enabled; [394 LED alarm condition](#reg-394) is another independent channel — an alarm and an unload never substitute for each other.
- BIT1 (magnetic encoder protection) of [393](#reg-393) has no threshold register: it fires when the sensor itself reports an error and does not depend on the values in 395~398.
- [395](#reg-395)~[398](#reg-398) are **thresholds, not switches**: writing 0 to one of them does not disable that protection.

**Check:** confirm the matching bit of [393](#reg-393) is set to 1, then cross a threshold on purpose (or stall the servo) and read [256](#reg-256): the matching bit turns 1 and the output follows the protection; both return to 0 once the condition clears.

### 4.7 Reading Status to Troubleshoot

**Goal:** locate a problem with read-only registers when the servo misbehaves.

**Registers:** [256 Servo status](#reg-256), [257 Present position](#reg-257), [258 Present speed](#reg-258), [259 Output PWM](#reg-259), [260 Present voltage](#reg-260), [261 Present temperature](#reg-261), [262 Moving flag](#reg-262), [263 Present current](#reg-263); all read-only, reading them at will does not affect the servo.

**Order to check:**

- Read [256 Servo status](#reg-256): if it is not 0, decode it bit by bit with [3.2 Servo Status](#32-servo-status) (1 = voltage, 2 = magnetic encoder, 4 = temperature, 8 = current, 16 = torque status, 32 = load); note that BIT4 (16) set to 1 means **the torque is on as normal**, not an error.
- Read [260 Present voltage](#reg-260) / [261 Present temperature](#reg-261): compare them with the thresholds set in [396](#reg-396) / [397](#reg-397) / [395](#reg-395).
- Read [263 Present current](#reg-263): multiply by 6.5 mA and see how close it is to the threshold in [398 Overload current](#reg-398).
- Read [257](#reg-257) / [258](#reg-258) / [262](#reg-262): compare the present position with the goal position and check the moving flag to see whether the command was executed.
- Once you have located the fault, reset it with [134 Fault reset](#reg-134), but its **bit numbers differ from those of [256](#reg-256)** (BIT0 overload, BIT1 overcurrent, BIT2 centre, BIT5 over/under-voltage, BIT6 overheat, BIT7 magnetic encoder), see [3.5 Fault Reset](#35-fault-reset).

## Source Definition

- This series uses standard MODBUS-RTU and has no dedicated SDK class; any Modbus master or debugging tool can read the table on this page
- The official Arduino library (`FTServo_Arduino`) does not cover this series; register meanings follow the table on this page
