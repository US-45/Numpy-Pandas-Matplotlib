# NumPy & Pandas Learning Project

> **Note**: This guide is compiled from various internet resources and online learning materials including official documentation, tutorials, and educational platforms.

A comprehensive learning resource for NumPy and Pandas data manipulation libraries in Python.

## Table of Contents
- [Project Overview](#project-overview)
- [Setup Instructions](#setup-instructions)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)
- [Folder Documentation](#folder-documentation)

## Project Overview

This project contains interactive Jupyter notebooks and datasets for learning and mastering NumPy and Pandas. It covers fundamental concepts, data manipulation techniques, and real-world data processing scenarios.

### What You'll Learn
- **NumPy**: Array operations, mathematical functions, and numerical computing
- **Pandas**: DataFrames, Series, data cleaning, filtering, and aggregation

## Setup Instructions

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)
- Jupyter Notebook or JupyterLab

### Installation Steps

1. **Clone or Download the Repository**
   ```bash
   cd numpy_pandas
   ```

2. **Create a Virtual Environment**
   ```bash
   # On Windows
   python -m venv .venv
   .venv\Scripts\activate

   # On macOS/Linux
   python -m venv .venv
   source .venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Start Learning**
   - Navigate to the Numpy/ or Pandas/ folder
   - Open any `.ipynb` file to begin learning

### Deactivating Virtual Environment
```bash
# On Windows
.venv\Scripts\deactivate

# On macOS/Linux
source deactivate
```

## Project Structure

```
numpy_pandas/
├── .gitignore              # Git ignore file
├── README.md               # This file - Setup & Overview
├── requirements.txt        # Python dependencies
├── Numpy/                  # NumPy learning modules
│   ├── README.md          # NumPy documentation
│   ├── 01_phase.ipynb     # Phase 1: Basic concepts
│   ├── 02_phase.ipynb     # Phase 2: Array operations
│   ├── 03_phase.ipynb     # Phase 3: Mathematical functions
│   ├── 04_phase.ipynb     # Phase 4: Advanced operations
│   ├── array1.npy         # Sample NumPy array file
│   ├── array2.npy         # Sample NumPy array file
│   ├── array3.npy         # Sample NumPy array file
│   └── numpy-logo.npy     # NumPy logo as array
└── Pandas/                 # Pandas learning modules
    ├── README.md          # Pandas documentation
    ├── 01_Series.ipynb    # Series: 1D labeled data
    ├── 02_DataFrame.ipynb # DataFrame: 2D labeled data
    ├── 03_Importing.ipynb # Importing data from files
    ├── 04_Filtering.ipynb # Filtering and selecting data
    ├── 05_Aggregation.ipynb # Aggregation and grouping
    ├── 06_Data_Cleaning.ipynb # Data cleaning techniques
    ├── data.csv           # Sample CSV data
    └── data.json          # Sample JSON data
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| numpy | Latest | Numerical computing library |
| pandas | Latest | Data manipulation library |
| jupyter | Latest | Interactive notebook environment |
| matplotlib | Latest | Data visualization |
| scipy | Latest | Scientific computing |

See `requirements.txt` for exact versions.

## Getting Started

### For NumPy Beginners
1. Start with `Numpy/01_phase.ipynb`
2. Follow the phases sequentially (01 → 02 → 03 → 04)
3. Experiment with array operations
4. Refer to the [NumPy Documentation](Numpy/README.md) for detailed topics

### For Pandas Beginners
1. Start with `Pandas/01_Series.ipynb`
2. Progress through each notebook in order
3. Practice with the provided data files (data.csv, data.json)
4. Refer to the [Pandas Documentation](Pandas/README.md) for detailed topics

### Recommended Learning Path
```
1. NumPy Basics (01_phase)
   ↓
2. NumPy Arrays (02_phase)
   ↓
3. Pandas Series (01_Series)
   ↓
4. Pandas DataFrame (02_DataFrame)
   ↓
5. Data Import Techniques (03_Importing)
   ↓
6. Data Filtering (04_Filtering)
   ↓
7. Data Aggregation (05_Aggregation)
   ↓
8. Data Cleaning (06_Data_Cleaning)
```

## Folder Documentation

- **[NumPy Documentation](Numpy/README.md)** - Detailed guide for NumPy modules and concepts
- **[Pandas Documentation](Pandas/README.md)** - Detailed guide for Pandas modules and concepts

## Troubleshooting

### Import Errors
- Ensure virtual environment is activated
- Re-run `pip install -r requirements.txt`

### Kernel Issues in Jupyter
- Restart the kernel: Kernel → Restart
- Check that all dependencies are installed

### File Not Found Errors
- Ensure you're running notebooks from the correct directory
- Check file paths in the notebook

## Tips for Learning

1. **Take Notes**: Write down key concepts as you learn
2. **Experiment**: Modify code examples to understand behavior
3. **Practice**: Create your own datasets and practice operations
4. **Review**: Revisit previous notebooks to reinforce learning
5. **Document**: Add comments to your code for future reference

## Resources

- [NumPy Official Documentation](https://numpy.org/doc/)
- [Pandas Official Documentation](https://pandas.pydata.org/docs/)
- [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/)

## Contributing

Feel free to add improvements, new notebooks, or additional resources.

---
