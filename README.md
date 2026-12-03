<div align="center">

<img src="docs/assets/banner.svg" alt="PATVAZ VFD Cellular IoT Gateway" width="100%">

<br>

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Modem](https://img.shields.io/badge/Modem-Quectel%20M66-0A66C2?style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-3.1.1-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Modbus](https://img.shields.io/badge/Modbus-RTU%20%2F%20RS485-2E7D32?style=for-the-badge)
![Language](https://img.shields.io/badge/C-bare--metal-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![Source](https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github)

**Firmware that connects an industrial variable-frequency drive to the cloud over a 2G cellular link, on a low-cost microcontroller with 20 KB of RAM.**

[Overview](#-overview) •
[Board](#%EF%B8%8F-the-board) •
[Highlights](#-engineering-highlights) •
[Architecture](#%EF%B8%8F-architecture) •
[Reliability](#%EF%B8%8F-reliability) •
[Numbers](#-by-the-numbers) •
[Status](#-status)

</div>

---

## 🧭 Overview

<table>
<tr>
<td width="58%" valign="top">

A small gateway board sits in the drive cabinet. It reads the **PATVAZ VFD** over **Modbus RTU (RS485)** and streams live telemetry to an **MQTT** broker through a **Quectel M66** cellular modem. It also accepts start/stop, setpoint and parameter commands back from the cloud.

Everything runs on an **STM32F103C8T6** with no RTOS: one cooperative super-loop, with each long-running job written as a non-blocking state machine.

- 📊 **Live telemetry** at up to 4 Hz, published only when something changes
- 🎛️ **Remote control** of run/stop, frequency and any drive parameter
- 🗂️ **Full parameter backup**: 24 groups, 780 registers, on demand
- 🧯 **Fault awareness** with a trip snapshot attached while the drive is faulted
- 🛟 **Recovers by itself** from dropped links without rebooting

</td>
<td width="42%" valign="top">

| | |
|---|---|
| 🧠 **MCU** | STM32F103C8T6 · Cortex-M3 · 72 MHz |
| 💾 **Budget** | 64 KB flash · 20 KB RAM |
| 📶 **Uplink** | Quectel M66 (GSM/GPRS) |
| ☁️ **Cloud** | MQTT 3.1.1 + HTTPS broker discovery |
| 🔌 **Fieldbus** | Modbus RTU master, 115200 8N1 |
| 🧵 **Concurrency** | Bare-metal super-loop, non-blocking bus and network |
| ⏱️ **Field run** | 40 h+ continuous, unattended |

</td>
</tr>
</table>

---

## 🖼️ The board

The firmware runs on **PATVAZ YTP-100** (rev 1.0), a custom PCB that puts the MCU, the cellular module, the SIM socket, power conversion and field I/O on one board.

<table>
<tr>
<td align="center" width="56%"><img src="docs/board/ytp-100-3d.png" alt="YTP-100 board, 3D render" width="100%"><br><sub><b>3D render</b></sub></td>
<td align="center" width="44%"><img src="docs/board/ytp-100-layout.png" alt="YTP-100 PCB layout, top copper" width="100%"><br><sub><b>PCB layout</b> (top copper)</sub></td>
</tr>
</table>

| Ref | Part | Role |
|-----|------|------|
| **U5** | STM32F103C8T6 (LQFP48) | Runs this firmware |
| **X1** | Crystal | HSE clock source (PLL → 72 MHz) |
| **U4** | Quectel M66 | 2G cellular module, MQTT and HTTPS over AT commands |
| **card1** | SIM card holder | SIM for the M66 |
| **L1 · U2** | Switching regulator stage | Power conversion from the input supply |
| **P1** | 2-way terminal (`+` / `−`) | Power input |
| **CN3** | 3-pin connector (`GND RX TX`) | Debug console (USART3) |
| **LD1 · LD2** | LEDs | Status indicators |
| **S1** | Push button | |

---

## 🏆 Engineering highlights

<table>
<tr>
<td width="50%" valign="top">

### 🔌 An RS485 stack that cannot stall

On the STM32F1, a UART overrun sets `ORE` together with `RXNE`. The vendor HAL's IRQ handler then takes its error path and **returns before servicing TX**, which can freeze a Modbus request in the middle of a frame.

I replaced the HAL receive path with a small ISR hook that runs **before** the HAL handler. It reads `SR`, then `DR`, so every error flag is cleared and the byte is never lost. The transport above it is fully asynchronous, has a deadline, and can abort a stuck TX.

</td>
<td width="50%" valign="top">

### 🧱 Layered, single-flight Modbus master

Three small modules replaced an earlier fire-and-forget design:

- **`rs485`**: async TX/RX, deadlines, abort
- **`modbus_rtu`**: frame building, CRC-16 check on every reply, exception frames handled in 5 bytes instead of waiting for a timeout, FC03 up to 32 registers
- **`vfd_modbus`**: write arbitration. Control word and frequency each get a *latest-wins* slot, and other writes go into a FIFO. Writes always go before the next poll

</td>
</tr>
<tr>
<td valign="top">

### ⏱️ Tiered telemetry on a shared bus

One bus and one frame in flight still give a responsive dashboard:

| Tier | Data | Period |
|---|---|---:|
| ⚡ Fast | output frequency (follows the ramp) | 250 ms |
| 📊 Normal | 8 batched status blocks, round-robin | 1 s |
| 🧯 Trip | 10-register fault snapshot | 4 s → **1 s when faulted** |

Status goes out **only if the JSON differs** from the last publish. Whenever the drive is idle, this keeps traffic on the metered cellular link low.

</td>
<td valign="top">

### 🧮 Fitting it in 20 KB of RAM

A full parameter backup is 780 registers, which is more than the stack and buffers can hold at once. The dump streams **one group at a time** through a single 80-register buffer: read it in 16-register chunks with retries, publish it, clear it, move to the next.

The incoming command buffer was cut from 4 KB to 1 KB, and the status payload is compared in place. The final image uses **91 % of flash** and **63 % of RAM**.

</td>
</tr>
</table>

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph CLOUD["☁️ Cloud"]
        direction LR
        API["🌐 Broker-address API<br/><i>HTTPS · boot only</i>"]
        BRK[("📨 MQTT broker")]
        WEB["🖥️ Dashboard / apps"]
        WEB <--> BRK
    end

    M66["📶 Quectel M66<br/><i>2G modem</i>"]

    subgraph BOARD["🟧 STM32F103C8T6 gateway"]
        direction LR
        AT["📡 AT / MQTT layer<br/>publish FSM · reconnect FSM"]
        LOOP["🔁 Super-loop<br/>cooperative schedulers"]
        MB["🔌 Modbus stack<br/>rs485 → modbus_rtu → vfd_modbus"]
        AT <--> LOOP <--> MB
    end

    VFD[("⚙️ PATVAZ VFD")]
    DBG["🪵 Debug console"]

    API -. "boot" .-> M66
    BRK <-->|"GPRS · TCP"| M66
    M66 <-->|"USART1 · AT"| AT
    MB <-->|"USART2 · RS485"| VFD
    LOOP -.->|"USART3"| DBG

    classDef accent fill:#F48120,stroke:#C25E0A,color:#fff;
    class VFD,BRK accent;
```

### Telemetry and command path

```mermaid
sequenceDiagram
    autonumber
    participant B as 📨 Broker
    participant M as 📶 M66
    participant F as 🟧 Firmware
    participant V as ⚙️ VFD

    Note over F,V: Telemetry (continuous)
    loop 250 ms / 1 s / 4 s tiers
        F->>V: FC03 read block
        V-->>F: registers (CRC checked)
    end
    F->>F: build JSON · skip if unchanged
    F->>M: AT+QMTPUB …/status
    M-->>F: >
    F->>M: payload + Ctrl-Z
    M->>B: PUBLISH

    Note over B,V: Command (on demand)
    B->>M: …/param/set
    M-->>F: +QMTRECV
    F->>F: parse → prioritised write queue
    F->>V: FC06 write
    V-->>F: echo (validated)
```

### Super-loop

```mermaid
flowchart LR
    A["📨 Modem RX<br/>URC lines"] --> B["🔌 Modbus<br/>finish · timeout · writes"]
    B --> C["🗂️ Dump jobs<br/>params · trips"]
    C --> D["⏱️ Tiered poller"]
    D --> E["📤 Publish FSM"]
    E --> F["💓 Heartbeat"]
    F --> G["🛟 Reconnect FSM<br/>+ health probe"]
    G --> H["📊 Status scheduler"]
    H --> A
```

Two resources are shared, **the RS485 bus** and **the modem**, and each allows one transaction at a time. Each job checks that its resource is free and returns right away if it is not. No job waits on the bus or the network; the only waits after boot are the 10 ms loop tick and a 1 s modem probe every 2 minutes.

---

## 📡 Cloud interface

All topics live under a per-device prefix, `<prefix>/vfd/{device-id}/`:

| Topic | Dir | Payload | When |
|-------|:---:|---------|------|
| `status` | ⬆️ | `{"0x6006":4980,"0x6008":123,…,"0x8000":"0000000000000001"}` | ≤ 1 Hz, on change |
| `param/{group}/get` | ⬆️ | full register dump of one group | boot and on request |
| `trip` | ⬆️ | 10-register trip snapshot | after boot |
| `heartbeat` | ⬆️ | `{"csq":23}` | every 30 s |
| `param/set` | ⬇️ | `ON` · `OFF` · `{"0x8001":2500,"0x8000":1}` | any time |
| `param/sync` | ⬇️ | `1` → re-read and republish every parameter group | on demand |

Payloads are flat JSON keyed by Modbus address, so the dashboard keeps the mapping from register to meaning and the firmware stays small.

---

## 🛡️ Reliability

Cellular links drop. The firmware assumes they will and recovers **without blocking the bus or rebooting**.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CHECK_CONN: 8 failed publishes · publish stuck 15 s · modem silent 3×
    CHECK_CONN --> RESUBSCRIBE: still connected
    CHECK_CONN --> OPEN: no session
    OPEN --> LOGIN: TCP up
    LOGIN --> RESUBSCRIBE: CONNACK
    RESUBSCRIBE --> IDLE: 3 topics ✅
    OPEN --> COOLDOWN: deadline
    LOGIN --> COOLDOWN: deadline
    RESUBSCRIBE --> COOLDOWN: deadline
    COOLDOWN --> CHECK_CONN: 30 s · 60 s after 3 tries
```

| Layer | Guard |
|-------|-------|
| 🔌 Bus | 200 ms response deadline · CRC and exception checks · overrun-safe ISR · stuck-TX abort |
| 🗂️ Dumps | 16-register chunks · 4 retries per chunk, then skip and carry on |
| 📤 Publish | 2.5 s prompt and ack timeouts · stuck-state watchdog (15 s) |
| 📶 Modem | `AT` health probe every 120 s |
| 🛟 Session | Staged reconnect with cooldown and back-off. Telemetry keeps flowing on the bus meanwhile |
| 🌐 Boot | Broker address fetched over HTTPS, with a compiled-in fallback |

---

## 📏 By the numbers

<table>
<tr>
<td align="center" width="16%"><h3>91 %</h3><sub>of 64 KB flash</sub></td>
<td align="center" width="16%"><h3>63 %</h3><sub>of 20 KB RAM</sub></td>
<td align="center" width="17%"><h3>250 ms</h3><sub>fastest poll tier</sub></td>
<td align="center" width="17%"><h3>780</h3><sub>registers per full backup</sub></td>
<td align="center" width="17%"><h3>5.7k</h3><sub>lines of C, no RTOS</sub></td>
<td align="center" width="17%"><h3>40 h+</h3><sub>continuous field run</sub></td>
</tr>
</table>

---

## 🧰 Tech stack

| | |
|---|---|
| **Language** | C (C11), bare metal, no RTOS |
| **Platform** | STM32CubeIDE · STM32 HAL (F1) · GCC for Arm |
| **Protocols** | Modbus RTU (FC03 / FC06) · MQTT 3.1.1 · HTTPS (modem SSL) · Hayes / Quectel AT |
| **Hardware** | PATVAZ YTP-100 rev 1.0 custom PCB · STM32F103C8T6 · Quectel M66 · auto-direction RS485 transceiver |
| **Tooling** | ST-LINK / SWD · Python bench poller for Ethernet Modbus gateways · Obsidian design notes |

---

## ✅ Status

- [x] Cellular bring-up and HTTPS broker discovery
- [x] Asynchronous, CRC-checked Modbus RTU master with exception handling
- [x] Tiered telemetry with publish-on-change
- [x] Remote start/stop, setpoint and parameter writes with prioritised queueing
- [x] On-demand full parameter backup (24 groups)
- [x] Self-healing MQTT session: 40 h+ continuous run
- [ ] Hardware watchdog tied to loop health
- [ ] SMS fault alerts (implemented, not yet enabled)
- [ ] Over-the-air updates

---

## 🔗 Related

- 🖥️ **[patvaz-vfd-hmi](https://github.com/MehrdadFeyzMahdavi/patvaz-vfd-hmi)**: the companion operator panel (STM32F429 + LVGL 8), which drives the same PATVAZ VFDs over the same Modbus transport design

---

<div align="center">
<sub>🔒 This repository is a public showcase. The firmware source is private.</sub><br>
<sub>Built with 🧡 for <b>PATVAZ</b> drives</sub>
</div>
