# Function Generator Using TL072 Op-Amp

<p align="center">
  <b>An Analog Function Generator Designed Around the TL072 Dual Op-Amp</b>
</p>

<p align="center">
  <img src="Docs/00%20-%20Block%20Diagram.png" alt="Function Generator Block Diagram" width="750">
</p>

## Overview

This project is a **discrete analog function generator built using TL072 operational amplifiers**.

The circuit generates multiple periodic waveforms through a combination of op-amp based waveform-generation and signal-conditioning stages. The project was developed from individual circuit stages, simulated in LTSpice, prototyped on a breadboard, and finally designed as a PCB using KiCad.

The project includes the complete design workflow:

**Circuit Design → Simulation → Breadboard Prototype → KiCad Schematic → PCB Layout → 3D PCB**

---

## Features

* Analog function generator based on **TL072 dual op-amp**
* Square-wave generation
* Triangle-wave generation
* Sine-wave generation
* Adjustable signal gain/output stage
* LTSpice simulation
* Breadboard prototype implementations
* Complete KiCad schematic
* PCB layout
* 3D PCB visualization
* Frequency response/trend analysis
* Design documentation and circuit diagrams

---

## Waveforms

The generator is designed around a waveform-generation chain in which the different stages produce and process the required signals.

### Square Wave

The square-wave stage forms the primary waveform-generation section.

<p align="center">
  <img src="Docs/01%20-%20Square%20Wave%20Circuit.png" alt="Square Wave Circuit" width="750">
</p>

### Triangle Wave

The triangle-wave stage converts the generated waveform into a triangular waveform.

<p align="center">
  <img src="Docs/02%20Triangle%20Wave%20Circuit.png" alt="Triangle Wave Circuit" width="750">
</p>

### Sine Wave

The sine-wave stage processes the generated waveform to obtain a sinusoidal output.

<p align="center">
  <img src="Docs/03%20-%20Sine%20Wave%20Circuit.png" alt="Sine Wave Circuit" width="750">
</p>

---

## Functional Block Diagram

The overall design can be understood as a sequence of functional blocks:

```text
                 ┌─────────────────────┐
                 │   Wave Generation   │
                 │      Stage          │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │  Waveform Shaping   │
                 │   / Conversion      │
                 └──────────┬──────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
           Square        Triangle        Sine
              │             │             │
              └─────────────┼─────────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │   Gain / Output     │
                 │       Stage         │
                 └──────────┬──────────┘
                            │
                            ▼
                         OUTPUT
```

---

## Gain & Output Stage

A dedicated gain/output circuit is included to condition the generated waveform before it is presented at the output.

<p align="center">
  <img src="Docs/04%20-%20Gain%20Circuit.png" alt="Gain and Output Circuit" width="750">
</p>

---

# Simulation

The circuit was simulated using **LTSpice** before hardware implementation.

### LTSpice Schematic

<p align="center">
  <img src="Docs/05%20-%20LTSpice%20Schematic.png" alt="LTSpice Schematic" width="850">
</p>

### Simulation Results

<p align="center">
  <img src="Docs/06%20-%20LTSpice%20%20Simulation%20Graph.png" alt="LTSpice Simulation Results" width="850">
</p>

Simulation was used to verify the circuit behavior and waveform generation before moving to physical implementation.

---

# Hardware Prototype

After simulation, the individual stages were implemented and tested on a breadboard.

### Square Wave Prototype

<p align="center">
  <img src="Docs/10%20-%20Breadboard%20Implementation%20Square.jpeg" alt="Square Wave Breadboard Implementation" width="750">
</p>

### Triangle Wave Prototype

<p align="center">
  <img src="Docs/11%20-%20Breadboard%20Implementation%20Triangle.jpeg" alt="Triangle Wave Breadboard Implementation" width="750">
</p>

### Sine Wave Prototype

<p align="center">
  <img src="Docs/12%20-%20Breadboard%20Implementation%20Sine.jpeg" alt="Sine Wave Breadboard Implementation" width="750">
</p>

The breadboard implementations were used to validate the practical behavior of the analog circuits before committing to the PCB design.

---

# KiCad Design

The final hardware design was developed using **KiCad**.

## Source Schematic

<p align="center">
  <img src="Docs/20%20-%20KiCad%20Schematic%20-%20Source.png" alt="KiCad Source Schematic" width="850">
</p>

## Core Circuit

<p align="center">
  <img src="Docs/21%20-%20KiCad%20Schematic%20-%20Core%20Circuit.png" alt="KiCad Core Circuit" width="850">
</p>

## Gain & Output

<p align="center">
  <img src="Docs/22%20-%20KiCad%20Schematic%20-%20Gain%20%26%20Output.png" alt="KiCad Gain and Output" width="850">
</p>

---

# PCB Design

The complete PCB layout was created from the KiCad schematic.

<p align="center">
  <img src="Docs/23%20-%20KiCad%20PCB%20Layout.png" alt="KiCad PCB Layout" width="850">
</p>

## 3D PCB View

<p align="center">
  <img src="Docs/24%20-%20KiCad%203D%20View%201.png" alt="PCB 3D View" width="750">
</p>

<p align="center">
  <img src="Docs/25%20-%20KiCad%203D%20View%202.png" alt="PCB 3D View 2" width="750">
</p>

---

# Prototype PCB Implementation

A zero-PCB implementation was also documented as part of the hardware development process.

<p align="center">
  <img src="Docs/30%20-%20Zero%20PCB%20Implementation.jpeg" alt="Zero PCB Implementation" width="800">
</p>

---

# Frequency Analysis

The project also includes analysis of how the oscillator frequency changes with component values.

### Frequency vs Resistance

<p align="center">
  <img src="Docs/40%20-%20Frequency%20vs%20Res%20Trend.png" alt="Frequency vs Resistance" width="800">
</p>

### Frequency vs Capacitance

<p align="center">
  <img src="Docs/41%20-%20Freq%20vs%20Cap%20Trend.png" alt="Frequency vs Capacitance" width="800">
</p>

These plots provide a practical reference for understanding the relationship between the timing components and generated frequency.

---

# Repository Structure

```text
Function-Generator-using-TL072-OPAmp/
│
├── 3D Models/
│
├── Docs/
│   ├── 00 - Block Diagram.png
│   ├── 01 - Square Wave Circuit.png
│   ├── 02 Triangle Wave Circuit.png
│   ├── 03 - Sine Wave Circuit.png
│   ├── 04 - Gain Circuit.png
│   ├── 05 - LTSpice Schematic.png
│   ├── 06 - LTSpice Simulation Graph.png
│   │
│   ├── 10 - Breadboard Implementation Square.jpeg
│   ├── 11 - Breadboard Implementation Triangle.jpeg
│   ├── 12 - Breadboard Implementation Sine.jpeg
│   │
│   ├── 20 - KiCad Schematic - Source.png
│   ├── 21 - KiCad Schematic - Core Circuit.png
│   ├── 22 - KiCad Schematic - Gain & Output.png
│   ├── 23 - KiCad PCB Layout.png
│   ├── 24 - KiCad 3D View 1.png
│   ├── 25 - KiCad 3D View 2.png
│   │
│   ├── 30 - Zero PCB Implementation.jpeg
│   ├── 40 - Frequency vs Res Trend.png
│   └── 41 - Freq vs Cap Trend.png
│
├── Footprint.pretty/
│
├── FunctionGeneratorPCB.kicad_pcb
├── FunctionGeneratorPCB.kicad_pro
├── FunctionGeneratorPCB.kicad_sch
└── README.md
```

---

# Design Workflow

The project followed a complete electronics development workflow:

### 1. Circuit Design

Individual analog stages were designed for waveform generation and signal conditioning.

### 2. Simulation

The circuits were tested in LTSpice to verify their expected behavior.

### 3. Breadboard Prototype

The circuits were physically implemented on a breadboard and tested.

### 4. Schematic Capture

The validated design was recreated in KiCad.

### 5. PCB Layout

The complete circuit was converted into a PCB layout.

### 6. 3D Verification

The PCB was inspected using KiCad's 3D viewer to verify component placement and overall board design.

---

# Design Files

The repository contains the main KiCad project files:

| File                             | Description                                   |
| -------------------------------- | --------------------------------------------- |
| `FunctionGeneratorPCB.kicad_pro` | KiCad project file                            |
| `FunctionGeneratorPCB.kicad_sch` | Complete circuit schematic                    |
| `FunctionGeneratorPCB.kicad_pcb` | PCB layout                                    |
| `Footprint.pretty/`              | Custom footprint library                      |
| `3D Models/`                     | 3D component models                           |
| `Docs/`                          | Design, simulation and hardware documentation |

---

# Tools Used

* **KiCad** — Schematic capture, PCB design and 3D visualization
* **LTSpice** — Circuit simulation
* **TL072 Op-Amp** — Core analog building block
* **Breadboard** — Hardware prototyping and validation

---

# Learning Objectives

This project demonstrates several practical analog electronics concepts:

* Operational amplifier circuits
* Analog waveform generation
* Waveform conversion and shaping
* Signal amplification
* Frequency control
* Component-value analysis
* LTSpice simulation
* Breadboard prototyping
* Schematic capture
* PCB layout
* Hardware design verification

---

# Project Documentation

All supporting diagrams, simulation results, prototype photographs, PCB designs and frequency-analysis plots are available in the [`Docs`](Docs/) directory.

---

# Status

**Completed — Design, Simulation, Prototyping and PCB Development**

The repository contains the design artifacts required to understand and reproduce the project, including the circuit schematics, PCB files, supporting documentation and prototype images.

---

## Author

**Rup Roshan Jha**

Electronics / Hardware Design Project

---

## License

See the repository for licensing information.
