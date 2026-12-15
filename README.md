# 🏦 Bank Office Discrete-Event Simulation

### Built with AnyLogic 8.9.8 | Process Modeling Library

A discrete-event simulation (DES) of a bank office environment that models customer flow through two service channels: a **bank teller counter** and an **ATM**. The model can be used to study queue dynamics, waiting times, and resource utilization.

## 📌 Project Overview

The model represents a bank branch where customers arrive, choose between teller service and ATM self-service, receive service, and leave.

**Model time unit:** Minutes  
**Environment space:** Continuous 2D (500 × 500 units)  
**AnyLogic project version:** 8.9.8  
**Engine version:** 6

## 🧩 Simulation Components

### Process Flow

| Block | Type | Description |
|-------|------|-------------|
| `source` | Source | Generates arriving customers |
| `queue` | Queue | Holds customers waiting for teller service |
| `service` | Service | Teller service using the `tellers` resource pool |
| `ATM` | Delay | Models ATM self-service |
| `sink` | Sink | Customers leave after service |

### Service-Time Parameters

| Channel | Service-time distribution |
|---------|----------------------------|
| ATM | `triangular(0.8, 1.5, 3.5)` minutes |
| Teller | `triangular(2.5, 6, 11)` minutes |

### Resource Pool

- **`tellers`**: A resource pool for bank teller agents.

## 🎨 3D Assets

The simulation includes COLLADA XML assets used for 3D visualization:

| File | Object |
|------|--------|
| `person.xml` | Customer figure |
| `officeworker.xml` | Teller / office worker |
| `atm.xml` | ATM model |
| `table.xml` | Office furniture / counter |

Keep these assets in the same directory as the main project file so AnyLogic can resolve them.

## 🗂️ Repository Structure

```text
Bank-Office-Discrete-Event-Simulation/
├── bank office.xml       # Main AnyLogic project file
├── atm.xml               # ATM 3D asset
├── officeworker.xml      # Teller 3D asset
├── person.xml            # Customer 3D asset
├── table.xml             # Furniture 3D asset
└── README.md
```

## 🚀 How to Open

1. Install AnyLogic 8.9.8 or a compatible version.
2. Clone or download this repository.
3. Keep all XML files together in the same folder.
4. Open **`bank office.xml`** in AnyLogic.
5. Run the model from the AnyLogic interface.

> **Important:** The main project file is named `bank office.xml` (with a space). Do not rename it unless you also update any references that depend on its name.

## 📊 Possible Analysis

- Average and maximum teller queue length
- Customer waiting-time distribution
- ATM and teller utilization
- Effect of teller count on throughput
- Potential service bottlenecks

## 🛠️ Built With

- **AnyLogic 8.9.8**
- **AnyLogic Process Modeling Library**
- **COLLADA XML** 3D assets

## 👤 Author

**Nour Elsayed**  
Software Engineering Student | SAMS  
[LinkedIn](https://linkedin.com/in/nourelsali) · [GitHub](https://github.com/nour1114)
