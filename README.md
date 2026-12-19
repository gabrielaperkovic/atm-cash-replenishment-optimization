# ATM Cash Replenishment Optimization

An Operations Research project using **Mixed-Integer Linear Programming (MILP)** to optimize cash replenishment schedules for a network of ATMs.

Developed as part of the Operations Research course at **Universidad Pontificia Comillas, Madrid (2026)**.

## Project Overview

The goal is to determine **when each ATM should be replenished and how much cash should be delivered**, while minimizing total replenishment and cash holding costs.

The model considers **20 ATMs over a 14-day planning horizon**, subject to cash capacity, safety stock, minimum delivery quantities, and daily operational limits.

## Technologies

- **Python** – implementation and analysis
- **Pyomo** – mathematical optimization modeling
- **HiGHS** – MILP optimization solver
- **NumPy & Pandas** – synthetic data generation and processing
- **Matplotlib** – data visualization

## Methodology

1. Generate synthetic historical withdrawal data for 20 ATMs.
2. Forecast daily demand using historical weekday averages.
3. Formulate and solve a MILP model to obtain the replenishment schedule.
4. Evaluate the fixed schedule using separately simulated withdrawals.
5. Perform sensitivity analysis by increasing safety stock by 25%.
6. Conduct a stress test with withdrawal demand 10% above forecast.

## Key Results

| Metric | Baseline | Safety Stock +25% |
|---|---:|---:|
| Planned cost | €7,082.51 | €7,262.73 |
| Replenishment visits | 20 | 20 |
| Unmet demand (initial simulation) | €0.00 | €0.00 |
| Unmet demand (stress test) | €65,379.32 | €40,004.33 |

Increasing safety stock by 25% increased planned costs by **€180.22**, but reduced unmet demand by **38.8%** under the stress scenario.

All data and results are synthetic and do not represent a specific bank.

## How to Run

1. Clone the repository.
2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `ATM_Cash_Replenishment_20_ATMs.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells in order to reproduce the results.

## Authors

- **Gabriela Perković**
- **Duje Budiselić**

**Universidad Pontificia Comillas | Operations Research | 2026**
