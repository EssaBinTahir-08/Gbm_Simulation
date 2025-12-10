# 📈 Geometric Brownian Motion (GBM) Simulator

This project simulates **Geometric Brownian Motion (GBM)** and evaluates the accuracy of the simulation by comparing results to the theoretical expected GBM outcome.

GBM is widely used in:
- Quantitative finance  
- Stock price modeling  
- Monte Carlo simulations  
- Option pricing models (Black–Scholes)

---

## 🚀 Features

- Simulates **single GBM price paths**
- Runs **thousands of Monte Carlo paths**
- Computes:
  - Theoretical expected price
  - Simulated mean price
  - **Accuracy percentage**
- Saves a sample GBM path to CSV
- Generates a price path plot
- Fully reproducible simulation

---

## 📘 GBM Formula

The Geometric Brownian Motion model follows:

\[
dS = \mu S\, dt + \sigma S\, dW
\]

Where:
- \( S \) = asset price  
- \( \mu \) = drift (expected return)  
- \( \sigma \) = volatility  
- \( dW \) = Wiener process increment  

The theoretical expected price after time \( T \):

\[
E[S_T] = S_0 e^{\mu T}
\]

---

## 🧪 Accuracy Calculation

The simulator compares:

- **Simulated Mean Final Price**  
- **Theoretical GBM Expected Price**

Accuracy is computed as:

\[
\text{Accuracy} = 100 \times \left(1 - \frac{| \text{simulated} - \text{theoretical} |}{\text{theoretical}}\right)
\]

This tells you how close the Monte Carlo simulation is to a perfect GBM model.

---

## 🛠 Installation

Install required packages:

```bash
pip install numpy pandas matplotlib notebook
