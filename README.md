# Uniswap Slippage Simulation

This folder isolates the Uniswap slippage work from the broader simulation code.

Included:
- `analyze_slippage.py`: empirical slippage analysis from real Uniswap V3 swap data
- `plot_slippage.py`: chart generation for slippage analysis
- `uniswap_slippage.py`: exact Uniswap V3 swap math and slippage calculator
- `figures/`: generated output charts

Not included:
- raw swap datasets
- non-Uniswap simulation code
- Hyperliquid/Aave funding-rate simulation files

Notes:
- `analyze_slippage.py` expects raw Uniswap swap data directories to exist under a local `data/` folder if you want to rerun the empirical analysis.
- The copied `figures/` directory contains the current generated slippage results.
