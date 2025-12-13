# Charge-Profile-Analysis

📌 **Overview**

This repository accompanies the research paper:

> **ML-based Multiclass Anomaly Detection System for Charge Profile Manipulation Attacks in EV Charging Ecosystem**  
> Pradeep Kumar Mallaiah, Nazmus Saqib, Shaurya Purohit, Manimaran Govindarasu  
> *IEEE SmartGridComm 2025*  
> https://ieeexplore.ieee.org/document/11204647

This repository implements an **ML-based Multiclass Anomaly Detection System (ML-MADS)** designed to **detect and classify stealthy, protocol-compliant Charge Profile Manipulation Attacks (CPMAs)** in **OCPP-based smart EV charging ecosystems**.

Unlike prior work that primarily focuses on **binary anomaly detection**, this work explicitly models and classifies **six distinct CPMA variants**, capturing **realistic adversarial behaviors** that remain **within OCPP 2.0.1 operational bounds**.

---

## 🎯 Research Motivation

Smart EV charging systems rely heavily on **OCPP 2.0.1** for interoperability and grid-aware charging control.  
However, existing protection mechanisms such as **TxDefaultProfile** and **SmartChargingCtrl** are:

1. **Static and threshold-based**
2. **Session-isolated** (no cross-session correlation)
3. **Incapable of behavioral or contextual analysis**

As a result, **CPMAs remain stealthy**, gradually manipulating:

- Charging rate  
- Session start/end times  
- Requested energy demand  

This repository addresses this gap by introducing **statistically derived temporal–behavioral features** combined with **multiclass supervised learning**.

---

## 🚨 CPMA Threat Model

The repository models **six CPMA variants**, consistent with the paper:

| CPMA Type | Manipulated Parameters        | Impact               |
|---------:|-------------------------------|----------------------|
| Type-1   | Requested energy demand       | Load inflation       |
| Type-2   | Charging end time             | Early peak shift     |
| Type-3   | Charging start time           | Delayed peak shift   |
| Type-4   | Type-1 + Type-2               | High stealth         |
| Type-5   | Type-1 + Type-3               | Complex demand shift |
| Type-6   | Type-2 + Type-3               | Maximum stealth      |

All attack scenarios are **protocol-compliant** and designed to evade **rule-based OCPP security mechanisms**.

---

## 🧠 Key Contributions Implemented in This Repository

✔ Multiclass CPMA modeling (**Types 1–6**)  
✔ Statistically derived temporal features:
- **CRF** – Charging Rate Fluctuation  
- **STR** – Shift Time Ratio  
- **DTR** – Demand–Time Ratio  

✔ Behavioral and contextual anomaly detection  
✔ Evaluation using **Random Forest (RF)** and **Multilayer Perceptron (MLP)**  
✔ Validation on **real-world EV charging datasets**

---

## 📂 Dataset Description

This work uses **real-world, open-source EV charging datasets**:

1. **ACN-Caltech Dataset**  
2. **ElaadNL Dataset**

### Dataset Characteristics

- 24-hour charging profiles  
- 5-minute granularity (**288 time steps per session**)  
- 5,000 attack-free + 5,000 CPMA-injected sessions  
- 290 features per instance  

Synthetic CPMA traces are injected following the methodology described in the paper, while **preserving OCPP compliance**.

---

## 🧮 Feature Engineering

The core novelty of this work lies in **statistically derived temporal features**:

### 1. CRF – Charging Rate Fluctuation
Captures subtle rate perturbations that mimic normal charging behavior.

### 2. STR – Shift Time Ratio
Models proportional shifts in charging session start and end times.

### 3. DTR – Demand–Time Ratio
Encodes efficiency anomalies between requested energy demand and charging duration.

### Additional Statistical Indicators
- Mean Absolute Deviation (MAD)  
- Skewness  
- Kurtosis  

These features enable detection of **long-term, low-amplitude manipulations** that are **undetectable by static threshold-based rules**.

---

## 🏗️ ML-MADS Architecture

The implemented pipeline follows **four stages**:

### 1️⃣ Data Collection
- OCPP-compliant charging session traces  
- Message types: `MeterValues`, `StatusNotification`

### 2️⃣ Data Processing
- Session segmentation  
- Noise filtering  
- Z-score normalization  
- SMOTE for class balancing  

### 3️⃣ Feature Engineering
- Time-based features  
- Demand-based features  
- Derived statistical features (**CRF, STR, DTR**)

### 4️⃣ Model Development
- **Random Forest (RF)**  
- **Multilayer Perceptron (MLP)**  
- 70/30 train–test split  
- 5-fold cross-validation  

---

## 🔐 Compliance & Practical Relevance

- Fully **OCPP 2.0.1 compliant**  
- No protocol or hardware modification required  
- Deployable at the **CSMS (Central System) level**  
- Suitable for **real-time extension**

---

## 📊 Key Observations

1. Strong diagonal dominance in confusion matrices  
2. **MLP outperforms RF** for hybrid CPMA types (**Types 4–6**)  
3. Significant improvement over **binary-only detection baselines**

---

## 🤝 Acknowledgment

This work was conducted at **Iowa State University**, with valuable insights from collaborators in **cyber-physical systems security** and **smart grid research**.

---

## 📌 Citation

If you use this work, please cite:

```bibtex
@inproceedings{Mallaiah2025MLMADS,
  title={ML-based Multiclass Anomaly Detection System for Charge Profile Manipulation Attacks in EV Charging Ecosystem},
  author={Mallaiah, Pradeep Kumar and Saqib, Nazmus and Purohit, Shaurya and Govindarasu, Manimaran},
  booktitle={IEEE International Conference on Communications, Control, and Computing Technologies for Smart Grids (SmartGridComm)},
  year={2025}
}
