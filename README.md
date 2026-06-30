# ECLAT Market Basket Analysis

A Python implementation of the **ECLAT (Equivalence Class Clustering and bottom-up Lattice Traversal)** algorithm to uncover hidden relationships between items in transaction datasets.

## 🚀 Overview
This project processes transaction data to identify "frequent itemsets." By analyzing which products are purchased together, businesses can optimize product placement, inventory management, and marketing strategies.

## ✨ Key Features
- **Data Preprocessing**: Handles large transaction datasets with sparse data structures.
- **Efficient Mining**: Uses the ECLAT algorithm (a depth-first search approach) to find frequent itemsets significantly faster than Apriori in many scenarios.
- **Customizable Parameters**: Configure `min_support` and `max_combination` lengths to refine your analysis.

## 🛠️ Tech Stack
- **Algorithm**: `pyECLAT`
- **Data Handling**: `pandas`, `numpy`
- **Visualization/Analysis**: `matplotlib`

## 📋 Getting Started

### Prerequisites
- Python 3.x
- `pandas`, `numpy`, and `pyECLAT` libraries

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/eclat-market-basket-analysis.git](https://github.com/yourusername/eclat-market-basket-analysis.git)
   cd eclat-market-basket-analysis
Install dependencies:

Bash
pip install pandas numpy pyECLAT
📊 How it Works
Load Data: The system reads transaction records (e.g., Market_Basket_Optimisation.csv).

Fit Model: The ECLAT instance is initialized, mapping transactions to itemsets.

Extract Patterns: The algorithm identifies combinations (1, 2, or 3-item sets) that meet the defined min_support threshold.

⚖️ License
This project is open-source and available under the MIT License.
