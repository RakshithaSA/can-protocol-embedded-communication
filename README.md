# 🚗 CAN Protocol Implementation

## Overview
Implementation of CAN (Controller Area Network)
protocol for reliable inter-device communication
in automotive embedded systems.

---

## 🔧 Tools & Hardware
- Microcontroller (STM32 / compatible)
- CAN transceiver module (MCP2551)
- Keil uVision IDE
- Logic Analyzer for debugging

## 💻 Skills Demonstrated
- CAN frame structure (Standard & Extended)
- Message filtering and masking
- Error handling and fault confinement
- Real-time data transmission

---

## ⚙️ Key Concepts Implemented
- ✅ CAN initialization and baud rate config
- ✅ Transmit and receive message handling  
- ✅ Interrupt-based CAN communication
- ✅ Error frame detection and recovery
- ✅ Multi-node CAN bus simulation

---

## 📊 CAN Frame Structure Used
| Field | Size | Purpose |
|-------|------|---------|
| SOF | 1 bit | Start of frame |
| Identifier | 11 bits | Message priority |
| DLC | 4 bits | Data length |
| Data | 0-8 bytes | Payload |
| CRC | 15 bits | Error detection |

---

## 💡 Real-World Application
This implementation mirrors automotive ECU 
communication used in real vehicle systems — 
engine control, ABS, airbag modules.

---

## 👩‍💻 Author
Rakshitha S A | BillionE Mobility
Embedded Systems Engineer
