# ML-based Multiclass Anomaly Detection System for Charge Profile Manipulation Attacks (CPMA)

This repository accompanies the research paper:

> **ML-based Multiclass Anomaly Detection System for Charge Profile Manipulation Attacks in EV Charging Ecosystem**  
> Pradeep Kumar Mallaiah, Nazmus Saqib, Shaurya Purohit, Manimaran Govindarasu  
> Iowa State University  
> IEEE SmartGridComm 2025

The work proposes a **machine learning–based multiclass anomaly detection system (ML-MADS)** to identify and classify **stealthy, protocol-compliant Charge Profile Manipulation Attacks (CPMAs)** targeting **OCPP 2.0.1–based smart EV charging infrastructure**.

---

## 📌 Motivation

Smart EV charging systems rely heavily on **Open Charge Point Protocol (OCPP)** for coordinating charging schedules between EV charging stations (EVCS) and central systems (CS).  
Although OCPP 2.0.1 introduces security mechanisms such as **TxDefaultProfile** and **SmartChargingCtrl**, these defenses are **static, session-centric, and non-behavioral**, making them ineffective against **stealthy CPMAs** that:

- Remain within protocol limits
- Introduce long-term temporal and demand shifts
- Coordinate subtle manipulations across sessions and stations

This repository addresses this gap by providing an **ML-driven behavioral detection framework**.

---

## 🎯 Key Contributions

- **Multiclass CPMA Detection**  
  Moves beyond binary detection to classify **six distinct CPMA variants**.

- **Statistically Derived Temporal–Behavioral Features**
  - Charging Rate Fluctuation (**CRF**)
  - Shift Time Ratio (**STR**)
  - Demand–Time Ratio (**DTR**)

- **Protocol-Compliant Design**  
  Fully compatible with **OCPP 2.0.1**, requiring **no protocol modification**.

- **Real-World Validation**  
  Evaluated using **ACN-Caltech** and **ElaadNL** EV charging datasets.

- **High Accuracy with Low False Positives**  
  Achieves up to **96.4% accuracy** using supervised ML classifiers.

---

## 🧠 Attack Model: CPMA Variants

The repository considers six CPMA types based on manipulated charging parameters:

| CPMA Type | Manipulated Parameters | Impact |
|----------|------------------------|--------|
| Type-1 | Requested Energy Demand | Increased grid load |
| Type-2 | Charging End Time | Early peak shift |
| Type-3 | Charging Start Time | Delayed peak shift |
| Type-4 | Demand + End Time | Complex load distortion |
| Type-5 | Demand + Start Time | Unpredictable peaks |
| Type-6 | Start + End Time | Maximum stealth |

All attacks are **protocol-compliant** and remain below OCPP operational thresholds.

---

## 🏗️ System Architecture (ML-MADS)

The proposed ML-MADS consists of four major stages:

1. **Data Collection**
   - 24-hour charging sessions
   - 5-minute sampling resolution
   - 5,000 attack-free + 5,000 attacked profiles

2. **Data Processing**
   - Session segmentation
   - Z-score normalization
   - Noise and low-variation filtering
   - Class balancing using **SMOTE**

3. **Feature Engineering**
   - Time-based features
   - Demand-based features
   - Derived statistical features: CRF, STR, DTR
   - Higher-order statistics (MAD, skewness, kurtosis)

4. **Model Development**
   - **Random Forest (RF)**
   - **Multilayer Perceptron (MLP)**
   - 70/30 train–test split
   - 5-fold cross-validation

---

## 📊 Performance Evaluation

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Mean Absolute Percentage Error (**MAPE**)
- Root Mean Squared Error (**RMSE**)

### Results Summary

| Model | Accuracy | Precision | Recall | F1-Score | Classification |
|------|----------|-----------|--------|----------|---------------|
| RF | 95.06% | 0.94 | 0.95 | 0.945 | Multiclass |
| MLP | **96.4%** | **0.96** | **0.95** | **0.955** | Multiclass |

MLP demonstrates superior separation for **hybrid and stealthy CPMA types (Types 4–6)**.
