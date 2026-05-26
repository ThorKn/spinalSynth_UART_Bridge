# spinalSynth - UART Bridge - Project Specification

## 1. Project Overview

This project is a new SpinalHDL-based FPGA design built around an existing oscillator project:

[Simple_Oscillator_SpinalHDL Repository](https://github.com/ThorKn/Simple_Oscillator_SpinalHDL?utm_source=chatgpt.com)

The new project acts as a wrapper and abstraction layer around the existing oscillator core.

The wrapper:

* receives UART commands,
* stores oscillator parameters in registers,
* forwards register values into the oscillator core,
* and exposes the oscillator-generated I2S signals to the outside.

The project intentionally keeps the architecture simple for the first implementation version.

## 1.1 Usage in the Oscillator project

* Copy all the sources into the repository of the Simple Oscillator project.
* Modify the Toplevel module with the main.
* Care for the clock handling and the distribution to the sub modules.

---

# 2. High-Level Architecture

```text id="cqq6xh"
UART RX
   │
UART Protocol Decoder
   │
Register Bank
   │
Control Wrapper
   │
Existing Oscillator Core
   │
I2S Signal Bundle
   │
Top-Level Outputs
```

The existing oscillator core remains responsible for:

* waveform generation,
* audio generation,
* and I2S signal generation.

The new wrapper project is responsible for:

* UART communication,
* register management,
* and parameter forwarding.

---

# 3. Clocking Architecture

## 3.1 System Clock

| Parameter            | Value  |
| -------------------- | ------ |
| Main Clock Frequency | 24 MHz |

The entire design operates in a single clock domain.

The following modules use the same 24 MHz clock:

* UART receiver,
* UART protocol decoder,
* register bank,
* control wrapper,
* oscillator core.

No PLLs or derived clocks are used in the wrapper architecture.

---

# 4. UART Interface Specification

## 4.1 UART Physical Layer

| Parameter    | Value  |
| ------------ | ------ |
| Baud Rate    | 115200 |
| Data Bits    | 8      |
| Parity       | None   |
| Stop Bits    | 1      |
| Flow Control | None   |

The UART interface is receive-only.

No UART transmitter exists in the design.

---

# 5. UART Protocol Specification

## 5.1 Protocol Overview

The UART protocol is:

* fixed length,
* write-only,
* and unidirectional.

Each command packet consists of exactly 3 bytes.

## 5.2 Packet Structure

```text id="a9x2nn"
[COMMAND][ADDRESS][DATA]
```

---

## 5.3 Supported Commands

### Write Register

| Value |
| ----- |
| 0x01  |

Example:

```text id="hjlwm0"
[0x01][0x04][0x7F]
```

Meaning:

```text id="ry9u2w"
Volume = 127
```

---

# 6. Register Architecture

## 6.1 Register Philosophy

The design uses:

* fixed register addresses,
* immediate register updates,
* 8-bit UART transport,
* and internally assembled larger registers.

The register bank is write-only.

No register readback functionality exists.

---

# 7. Register Map

| Address | Register       | Width |
| ------- | -------------- | ----- |
| 0x00    | Frequency Low  | 8     |
| 0x01    | Frequency Mid  | 8     |
| 0x02    | Frequency High | 8     |
| 0x03    | Waveform       | 8     |
| 0x04    | Pulse Width    | 8     |
| 0x05    | Volume         | 8     |

---

# 8. Register Synchronization Behavior

## 8.1 UART to Register Bank

Register updates occur immediately after a complete UART packet has been decoded.

Conceptually:

```text id="jlwmu5"
UART packet complete
    ↓
register written same clock edge
```

---

## 8.2 Register Bank to Oscillator Core

The oscillator core sees updated register values one clock cycle later.

Conceptually:

```text id="5slq4k"
register write
    ↓
registered outputs update
    ↓
oscillator sees new values next cycle
```

This creates a deterministic one-clock-cycle synchronization stage between:

* UART/register logic,
* and oscillator control logic.

---

# 9. Frequency Register

## 9.1 Width

The oscillator frequency control uses a 24-bit value.

## 9.2 Address Mapping

| Address | Meaning             |
| ------- | ------------------- |
| 0x00    | Frequency Low Byte  |
| 0x01    | Frequency Mid Byte  |
| 0x02    | Frequency High Byte |

---

# 10. Waveform Register

## 10.1 Width

| Width |
| ----- |
| 8 bit |

---

## 10.2 Waveform Encoding

| Value     | Waveform |
| --------- | -------- |
| 0x00      | Saw      |
| 0x01      | Square   |
| 0x02      | PWM      |
| 0x03      | Triangle |
| 0x04      | Noise    |
| 0x05–0xFF | Silence  |

The waveform selection is:

* mutually exclusive,
* enumeration-based,
* and not bitmask-based.

Any unsupported value results in silence.

---

# 11. Pulse Width Register

## 11.1 Width

| Width |
| ----- |
| 8 bit |

The pulse width register controls PWM duty cycle behavior.

---

# 12. Volume Register

## 12.1 Width

| Width |
| ----- |
| 8 bit |

The volume register controls oscillator output amplitude.

---

# 13. UART Error Handling

## 13.1 Invalid Commands

Unsupported UART commands are ignored silently.

---

## 13.2 Invalid Register Addresses

Unsupported register addresses are ignored silently.

---

# 14. Top-Level Interface Concept

## 14.1 Inputs

```text id="lyrcgh"
clk24MHz
reset
uartRx
```

---

## 14.2 Outputs

```text id="c5k6ng"
i2sBclk
i2sLrclk
i2sData
```

Optional:

```text id="uj0dlx"
i2sMclk
```

if provided by the oscillator core.

---

# 15. Internal Module Structure

The design is expected to contain the following major modules.

## 15.1 UART Receiver

Responsibilities:

* UART serial decoding,
* baud timing,
* byte recovery,
* byte-valid signaling.

---

## 15.2 UART Protocol Decoder

Responsibilities:

* collecting 3-byte packets,
* decoding commands,
* generating register write strobes.

---

## 15.3 Register Bank

Responsibilities:

* storing all control registers,
* assembling multi-byte registers,
* providing synchronized outputs to the oscillator wrapper.

---

## 15.4 Oscillator Wrapper

Responsibilities:

* instantiating the existing oscillator core,
* mapping registers to oscillator inputs,
* exposing I2S outputs.

---

# 16. Design Philosophy

The first implementation version prioritizes:

* simplicity,
* deterministic behavior,
* easy debugging,
* low FPGA resource usage,
* and straightforward simulation.

Advanced features such as:

* register readback,
* acknowledgements,
* checksums,
* framing bytes,
* packet validation,
* multiple voices,
* and software tooling

are intentionally outside the scope of the initial implementation.
