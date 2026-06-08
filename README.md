# ML Exercise Repository

A collection of hands-on exercises for learning AI and Machine Learning fundamentals. This repository contains practical exercises covering data loading, exploration, and model training using Python and popular ML libraries.

## Prerequisites

-   Python 3.7 or higher
-   pip (Python package manager)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ml-exercise
```

### 2. Create a Virtual Environment

It's recommended to use a virtual environment to manage dependencies:

```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Linux/macOS:
source venv/bin/activate

# On Windows:
# venv\Scripts\activate
```

### 3. Install Dependencies

Once your virtual environment is activated, install the required packages:

```bash
pip install -r requirements.txt
```

This will install:

-   **NumPy** - Numerical computing
-   **Pandas** - Data manipulation and analysis
-   **Scikit-learn** - Machine learning algorithms
-   **Matplotlib** - Data visualization
-   **Seaborn** - Statistical data visualization

### 4. Start Jupyter Notebook

To work with the exercises, start Jupyter Notebook:

```bash
jupyter notebook
```

This will open Jupyter in your default web browser. Navigate to the exercise folders to open the `.ipynb` files.

## Repository Structure

```
ml-exercise/
├── requirements.txt          # Project dependencies
├── exercise_1/
│   ├── data_loader.py       # Data loading utilities
│   ├── exercise_1.ipynb     # First exercise notebook
│   └── titanic.csv          # Dataset for Exercise 1
├── exercise_2/
│   └── exercise_2.ipynb     # Second exercise notebook
└── exercise_3/
    └── exercise_3.ipynb     # Third exercise notebook
```

## Getting Started

1. Open Jupyter Notebook and navigate to `exercise_1/` to begin with Exercise 1
2. Follow the instructions in each notebook to complete the exercises
3. Use the provided utilities and datasets to practice ML concepts

## Troubleshooting

### Virtual Environment Not Activating

Make sure you're in the project root directory and try:

```bash
python -m venv venv
```

### Missing Jupyter

If you get a "jupyter: command not found" error, install it:

```bash
pip install jupyter
```

### Import Errors

Ensure your virtual environment is activated before running notebooks or Python scripts.

## Learning Path

-   **Exercise 1**: Data loading and exploration with the Titanic dataset
-   **Exercise 2**: Continue building on fundamental concepts
-   **Exercise 3**: Advanced ML exercises
