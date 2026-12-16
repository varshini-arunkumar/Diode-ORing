# Diode-ORing
Schottky diode ORing circuit with automatic 12V-to-9V power failover, brownout protection, and PNP-based outage indication simulated in LTspice.
# Schottky Diode ORing Power-Path with Brownout Protection & Power-Outage Indicator

A discrete analog power-path switchover circuit that automatically switches a load from a **12V primary supply** to a **9V backup battery** during a power outage. The design improves conventional diode ORing by incorporating **Schottky diodes**, **brownout protection**, and a **PNP transistor-based outage indicator**.

Developed and exhibited during the **Engineers' Day 2026 Project Exhibition** at **VIT Chennai**.

---

## Project Overview

The circuit ensures uninterrupted power delivery by automatically selecting the available supply with the higher voltage.

Unlike a conventional silicon diode ORing circuit, this implementation offers:

- Lower forward voltage drop using Schottky diodes
- Improved power efficiency
- Brownout protection using a storage capacitor
- Automatic power-outage indication using a PNP transistor and LED
- No microcontroller or software required

---

## Features

- Automatic 12V → 9V switchover
- Schottky diode ORing
- Lower conduction losses
- Brownout protection
- Power outage LED indication
- Fully analog implementation
- LTspice simulated

---

## Circuit

![Circuit](Images/Upgraded_ORing_Circuit.png)

---

## Working Principle

### Normal Operation (0–50 ms)

- 12V supply powers the load.
- Primary Schottky diode conducts.
- Backup battery remains isolated.
- PNP transistor remains OFF.
- LED stays OFF.

Output voltage:

≈11.8V

---

### Power Failure (50–100 ms)

When the primary supply fails:

- Backup battery automatically powers the load.
- 100µF capacitor discharges gradually, preventing an abrupt voltage drop.
- PNP transistor turns ON.
- LED lights to indicate power failure.

Output voltage smoothly transitions to approximately 8.8V.

---

### Power Restoration (100 ms onwards)

When the primary supply returns:

- Main supply again powers the load.
- Backup battery disconnects automatically.
- Capacitor recharges.
- LED turns OFF.

---

## Baseline vs Upgraded Design

| Feature | Conventional ORing | Proposed Design |
|----------|-------------------|-----------------|
| Diodes | Silicon | Schottky |
| Voltage Drop | ~0.7V | ~0.2V |
| Output Voltage | Lower | Higher |
| Brownout Protection | No | Yes |
| Outage Indicator | No | Yes |
| Efficiency | Moderate | Improved |

---

## Simulation Results

### Baseline Circuit

![Baseline](Images/Baseline_ORing_Simulation.png)

---

### Improved Circuit

![Improved](Images/Upgraded_ORing_Simulation.png)

The transient simulation demonstrates:

- Automatic source switchover
- Smooth capacitor-assisted voltage transition
- Backup battery takeover
- LED activation during power failure

---

## Bill of Materials

| Component | Quantity |
|-----------|----------|
| Schottky Diodes | 2 |
| PNP Transistor | 1 |
| 100µF Capacitor | 1 |
| 1kΩ Resistor | 2 |
| 10kΩ Resistor | 1 |
| LED | 1 |
| 12V Source | 1 |
| 9V Battery | 1 |

---

## Software Used

- LTspice XVII

---

## Project Demonstration

This project was successfully exhibited at the **Engineers' Day 2026 Project Exhibition** organized by **VIT Chennai**.

Certificate:

![Certificate](Images/Engineers_Day_2026_Certificate.png)

---

## Authors

**Varshini Arunkumar**

B.Tech Electronics and Communication Engineering

VIT Chennai

---
