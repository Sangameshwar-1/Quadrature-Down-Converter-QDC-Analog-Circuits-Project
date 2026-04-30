
# 📡 Quadrature Down Converter (QDC) – Analog Circuits Project

## 📌 Overview

This project focuses on the **design, simulation, and hardware implementation of a Quadrature Down Converter (QDC)**, a key building block in modern wireless receivers such as Bluetooth, Wi-Fi, and WLAN systems. 

The system converts a high-frequency RF input signal into a **low-frequency Intermediate Frequency (IF)** signal using **quadrature mixing (I/Q processing)**.

---

## 🎯 Objectives

* Design a **quadrature oscillator** producing 90° phase-shifted signals
* Implement a **MOSFET-based mixer (switch)**
* Design a **low-pass filter (LPF)**
* Integrate all blocks into a **complete QDC system**
* Validate performance through:

  * LTSpice simulations
  * Hardware implementation (lab measurements)

---

## 🧠 Working Principle

A QDC works by mixing an input signal with two orthogonal (90° phase-shifted) oscillator signals:

* **Input:**
  ( v_{in} = A_1 \cos(\omega_{in} t) )

* **Oscillator Signals:**

  * In-phase: ( v_{OSC,I} = A_2 \cos(\omega_{osc} t) )
  * Quadrature: ( v_{OSC,Q} = A_2 \sin(\omega_{osc} t) )

* **Mixing Output:**
  Produces sum and difference frequencies:

  * ( \omega_{IF} = |\omega_{in} - \omega_{osc}| )

After passing through a **low-pass filter**, only the **IF component** remains. 

---

## 🏗️ System Architecture

The complete QDC consists of:

### 1. Quadrature Oscillator

* Generates two sinusoidal signals:

  * Same frequency (100 kHz)
  * 90° phase difference
* Implemented using **op-amps (UA741)**

---

### 2. Mixer (Switch)

* Implemented using **NMOS transistor**
* Performs signal multiplication (mixing)
* Inputs:

  * RF signal (source)
  * Oscillator signal (gate)

---

### 3. Low-Pass Filter (LPF)

* RC filter with:

  * Cutoff frequency: **2 kHz**
* Removes high-frequency components
* Extracts IF signal

---

### 4. Complete QDC System

* Combines:

  * Oscillator → Mixer → LPF
* Produces:

  * **I (In-phase) output**
  * **Q (Quadrature-phase) output**

---

## ⚙️ Tools & Components

| Category           | Tools / Components                       |
| ------------------ | ---------------------------------------- |
| Simulation         | LTSpice                                  |
| Op-Amp             | UA741                                    |
| Transistor         | NMOS (180nm model / discrete lab device) |
| Passive Components | Resistors, Capacitors                    |
| Hardware           | Function Generator, Oscilloscope         |

---

## 🔧 Design Specifications

| Parameter            | Value   |
| -------------------- | ------- |
| Oscillator Frequency | 100 kHz |
| Oscillator Amplitude | 1 Vp-p  |
| LPF Cutoff Frequency | 2 kHz   |
| Load Resistance      | 1 kΩ    |
| Input Amplitude      | 100 mV  |

---

## 🧪 Simulation & Testing

### 🔹 Oscillator

* Verified:

  * Frequency accuracy
  * 90° phase difference
* Outputs analyzed using:

  * Transient plots
  * FFT

---

### 🔹 Mixer

* Tested for multiple input frequencies:

  * 95 kHz, 98 kHz, 99 kHz
  * 101 kHz, 102 kHz, 105 kHz
* Observed:

  * Frequency translation
  * IF generation

---

### 🔹 Low-Pass Filter

* AC Analysis:

  * Frequency response
* Transient Analysis:

  * 1 kHz (passband)
  * 10 kHz (attenuated)

---

### 🔹 Complete System

* Verified:

  * I/Q outputs
  * Phase difference (~90°)
  * IF extraction

---

## 📊 Results

### ✅ Key Observations

* Successful generation of **quadrature signals**
* Mixer produces expected **sum and difference frequencies**
* LPF correctly extracts **low-frequency IF**
* Final outputs maintain **90° phase difference**

---

### 📈 Measurements & Comparison

* Simulation vs Hardware:

  * Frequency
  * Amplitude
  * Phase difference
  * Bias conditions

---

## 📂 Project Structure

```bash
├── oscillator/
├── mixer/
├── low_pass_filter/
├── complete_qdc/
├── ltspice_files/
├── hardware_results/
├── plots/
├── report/
└── README.md
```

---

## ⚖️ Design Trade-offs

### ✅ Advantages

* Efficient frequency downconversion
* Robust I/Q signal generation
* Essential for modern communication systems

### ❌ Limitations

* Sensitive to component mismatches
* Phase error affects signal quality
* Hardware deviations from simulation

---

## 📚 References

* Sedra & Smith – Microelectronic Circuits
* Behzad Razavi – RF Microelectronics
* Texas Instruments – Op-Amp Oscillator Design
* Course Lecture Notes (IIIT Hyderabad)

---

## 👨‍💻 Author

**Sangameshwar Sale**
B.Tech ECE, IIIT Hyderabad

---

## 📌 Conclusion

This project demonstrates the complete design of a **Quadrature Down Converter**, validating both **theoretical concepts and practical implementation**. The system successfully performs **frequency translation and I/Q signal generation**, forming the backbone of modern RF receivers.

---

