# Cybersecurity Metrics — Stochastic Model (SMC)

> Academic implementation | ESI Algiers — FAS Module (File d'Attente & Simulation) | 2CS SIQ1 | 2025–2026

---

## Overview

Python implementation of the **SMC (Stochastic Model for Cybersecurity)** proposed by Ben Aissa, Abdalla, Hussein & Elhadad (IJSTR, 2020).

The model quantifies system security by combining **Markov Chains** and **Attack Graphs**:

```
Threat Vector (PT)          Impact Matrix (IM)
[probability each threat] × [probability component fails given threat]
                    ↓
        MFS = IM × PT
        [Mean Failure Security — failure probability per component per hour]
```

Applied to a **Cloud Computing** architecture with 9 components and 14 threat categories.

---

## Reference Paper

> _A Novel Stochastic Model For Cybersecurity Metric Inspired By Markov Chain Model And Attack Graphs_  
> Anis Ben Aissa, Islam Abdalla, Loay F. Hussein, Ahmed Elhadad  
> International Journal of Scientific & Technology Research, Vol. 9, Issue 03, March 2020

---

## System Architecture

**9 Cloud Components analyzed:**

| Component          | Role                  |
| ------------------ | --------------------- |
| Browser            | Client entry point    |
| Proxy Server       | Traffic mediation     |
| Router/Firewall    | Network perimeter     |
| Load Balancer      | Traffic distribution  |
| Web Server         | HTTP request handling |
| Application Server | Business logic        |
| Database Server    | Data persistence      |
| Backup Server      | Data redundancy       |
| Storage Server     | File storage          |

**14 Threat categories:** VM monitoring, VM communications, DoS, Flooding attacks, Data leakage, Malicious insiders, Account hijacking, Insecure APIs, and more.

---

## Notebook Structure

The notebook is organized into **8 progressive parts:**

### Part 1 — Cloud Computing Case Study Setup

- Threat vector PT (probability per hour for each of 14 threats)
- Impact matrix IM (9×14 — probability component fails given threat)
- Exact values from the reference paper for reproducibility

### Part 2 — Core Computation: MFS = IM × PT

- Central matrix multiplication of the SMC model
- Result: failure probability per component per hour
- Numerical validation against paper's expected values

### Part 3 — Risk Visualization

- Component risk ranking (bar chart)
- Threat contribution breakdown per component
- Identification of critical infrastructure elements

### Part 4 — Monte Carlo Simulation (1 Year)

- Simulates system behavior over **8,760 hours** (1 full year)
- Models failure/repair cycles with MTTR = 4 hours
- Generates failure counts, total downtime, and availability per component
- State heatmap visualization across all components over time

### Part 5 — Attack Graph

- NetworkX directed graph of the cloud architecture
- Threat propagation paths from attacker to target components
- Visual identification of attack surface and lateral movement paths

### Part 6 — Multi-Step Markov Prediction

- Per-component 2-state transition matrices (safe ↔ failed)
- Probability distribution evolution over time for each component
- Stationary distribution computation (long-term availability)

### Part 7 — Countermeasure Scenarios

Compares 4 security strategies and their impact on failure probabilities:

| Scenario                   | Description                              |
| -------------------------- | ---------------------------------------- |
| Baseline                   | No protection                            |
| VM Threat Reduction (−50%) | Mitigation of VM-specific attacks        |
| Anti-DoS/Flood (−80%)      | Strong DDoS protection                   |
| Full Protection (−50%)     | Uniform 50% reduction across all threats |

### Part 8 — Real-World Validation

- Compares SMC predictions against real incident frequencies from:
  - IBM X-Force Cloud Threat Landscape Report 2022
  - CSA / Cybersecurity Insiders Cloud Security Report 2022
  - Verizon DBIR 2022
- Evaluates model accuracy: what % of highest-risk components predicted by SMC match real-world attack targets?
- Result :
  - Le modèle prédit correctement 100% des 3 composants les plus à risque et 80% des 5 composants les plus à risque

---

## Key Results

| Component          | Failure Prob./Hour | Risk Level   |
| ------------------ | ------------------ | ------------ |
| Storage Server     | 1.2213 × 10⁻³      | Critical     |
| Router/Firewall    | 1.0356 × 10⁻³      | Critical     |
| Application Server | 7.6403 × 10⁻⁴      | High         |
| Database Server    | 6.1587 × 10⁻⁴      | High         |
| Proxy Server       | 6.4021 × 10⁻⁴      | High         |
| No failure         | 9.7105 × 10⁻¹      | 97.1% uptime |

**Finding:** The system maintains ~97% availability per hour. Storage and network perimeter components are the most critical attack targets — consistent with real-world incident data.

---

_École Nationale Supérieure d'Informatique (ESI), Algiers — 2025/2026_  
_2CS SIQ1 — FAS Module (File d'Attente & Simulation)_
