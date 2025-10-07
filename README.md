# Bike Sharing Rebalancing — MILP & Branch-and-Cut

This repository reproduces and compares three TSP formulations for the Bike Sharing Rebalancing Problem (BRP) on complete, weighted graphs. The goal is to compute a minimum-cost tour that satisfies station deficits/surpluses while respecting a vehicle capacity constraint.

We implement:
- **F1 (MTZ + load variables):** classic MTZ ordering with explicit load propagation via big-M.
- **MTZ (compact):** a lighter MTZ baseline with order variables only.
- **F3 (GSEC + path-cuts):** a branch-and-cut scheme that iteratively adds subset (GSEC) and prefix capacity cuts.

A lightweight **runner** executes all models across all JSON instances and stores results to Excel for side-by-side comparison (objective, runtimes, and number of cuts). On our test set, F3 consistently delivered the best cost and scalability, MTZ was very fast on small instances, and F1 was informative but less scalable.

For learning purposes, we used a ipynb notebook to provide a full description of the project.

---

## Requirements
- Python 3.9.23  
- Install all dependencies from `requirements.txt` in a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate   # On Mac
pip install -r requirements.txt
