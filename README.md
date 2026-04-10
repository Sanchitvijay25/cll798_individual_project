# 🔥 Forest Fire Model – Complexity Science Project

## 📌 Overview

This project explores **self-organized criticality (SOC)** using a forest fire model implemented through a cellular automaton.

The system demonstrates how **simple local interactions** can lead to **complex global behavior**, including avalanche-like cascades.

---

## 🧠 Key Concepts

* **Noise**
  Random tree growth and spontaneous ignition introduce stochasticity into the system.

* **Connectivity**
  Fire spreads through neighboring cells, enabling local interactions.

* **Avalanche**
  A cascade of burning trees triggered by a small ignition event.

---

## ⚙️ Methodology

* A 2D grid represents the forest
* Each cell can be:

  * Empty
  * Tree
  * Burning
* The system evolves based on probabilistic rules:

  * Tree growth probability (p)
  * Lightning probability (f)
  * Neighbor-based fire spread

Avalanche sizes are recorded and analyzed using **log-log plots** to study scaling behavior.

---

## 📊 Results

* The avalanche size distribution shows **heavy-tailed behavior**
* Indicates **approximate power-law scaling**
* Suggests the presence of **self-organized criticality**

---

## 📁 Repository Structure

* `forest_fire.ipynb` → Simulation and analysis (main file)
* `report.tex` → LaTeX source of report
* `report.pdf` → Final compiled report
* `avalanche_plot.png` → Output graph

---

## ▶️ How to Run

1. Open the notebook in:

   * Google Colab OR
   * Jupyter Notebook

2. Run all cells sequentially

---

## 🤖 Prompts Used

* Generate a forest fire simulation using cellular automata
* Explain avalanche dynamics and power-law behavior
* Assist in plotting log-log distributions
* Help structure a LaTeX research-style report

---

## 👨‍💻 Author

Sanchit Vijay
