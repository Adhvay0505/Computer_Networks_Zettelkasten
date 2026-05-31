---
tags: [unit-4, application-layer, bluetooth, wireless]
created: 2025-05-21
---

# Bluetooth

> A **short-range wireless** technology for connecting devices (phones, headphones, keyboards, IoT). Operates in the **2.4 GHz ISM band**. IEEE 802.15.1.

## Bluetooth Key Features

| Feature | Value |
|---------|-------|
| **Frequency** | 2.4 GHz (ISM band) |
| **Range** | ~10m (Class 2), ~100m (Class 1) |
| **Data rate** | 1–3 Mbps (BR/EDR), up to 2 Mbps (LE) |
| **Topology** | **Piconet** (master-slave) |
| **Power** | Low (especially BLE) |

## Piconet

> A **Piconet** is a Bluetooth network consisting of **1 master** and up to **7 active slaves**.

```
                    ┌───┐
                    │ S │
                    └─┬─┘
                      │
        ┌───┐    ┌────┴────┐    ┌───┐
        │ S │────│  Master │────│ S │
        └───┘    └─────────┘    └───┘
                      │
                      │
                    ┌─┴─┐
                    │ S │
                    └───┘
```

**Master:** Controls the clock and frequency hopping sequence  
**Slave:** Communicates only with master, not directly with other slaves

## Scatternet

> Multiple **piconets** interconnected. A device can be a slave in one piconet and master in another.

```
Piconet 1:             Piconet 2:
┌────────┐            ┌────────┐
│  M1 ───┼── S1 ──────┼── M2   │
└───┬────┘            └───┬────┘
    │                      │
    S2                    S3
```

**Bridge node:** A device that belongs to multiple piconets (shares time between them)

## Bluetooth Protocol Stack

```
┌─────────────────────────────────────┐
│        Application Layer            │
├─────────────────────────────────────┤
│         SDP (Service Discovery)     │
├─────────────────────────────────────┤
│         RFCOMM (Serial Emulation)   │
├─────────────────────────────────────┤
│         L2CAP (Logical Link Control) │
├─────────────────────────────────────┤
│   Link Manager / Link Controller    │
├─────────────────────────────────────┤
│         Baseband (PHY)              │
└─────────────────────────────────────┘
```

**Key protocols:**
- **L2CAP:** Multiplexing, segmentation, QoS
- **RFCOMM:** Emulates serial port (RS-232)
- **SDP:** Discovers available services on other devices
- **HCI:** Host-Controller Interface

## Bluetooth Classic vs BLE

| Feature | Bluetooth Classic (BR/EDR) | BLE (Bluetooth Low Energy) |
|---------|--------------------------|---------------------------|
| **Data rate** | 1–3 Mbps | 125 Kbps – 2 Mbps |
| **Range** | ~10m | ~100m |
| **Power** | ~1W (higher) | **~0.01W** (very low) |
| **Latency** | ~100ms | **~3ms** |
| **Use case** | Audio, file transfer | **IoT, wearables, beacons** |
| **Topology** | Piconet (1 master, 7 slaves) | **Broadcast + Mesh** |
| **Version** | Classic (1.0–3.0) | BLE (4.0+) |

## Bluetooth Versions

| Version | Key Features |
|---------|-------------|
| **1.x–2.x** | Basic Rate (BR) + Enhanced Data Rate (EDR) |
| **3.0** | HS (High Speed — uses WiFi for data) |
| **4.0** | **BLE introduced** (Low Energy) |
| **4.2** | LE Secure Connections, IP support (IPv6) |
| **5.0** | 2× speed, 4× range, 8× broadcast capacity |
| **5.1** | Direction finding (AoA/AoD) |
| **5.2** | LE Audio (LC3 codec) |

---

## Related Notes
- [[CSMA CA]]
- [[Physical Media]]
- [[Access Networks]]
