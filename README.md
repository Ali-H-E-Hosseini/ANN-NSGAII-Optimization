# ANN-Assisted Multi-Objective Optimization Using NSGA-II


## Overview

This repository provides a configurable framework for ANN-assisted multi-objective optimization using the Non-dominated Sorting Genetic Algorithm II (NSGA-II).

Artificial Neural Networks (ANNs) are used as surrogate models to approximate the relationship between design variables and system responses, reducing the computational cost of repeatedly evaluating system performance using numerical or experimental methods during optimization.

The workflow is designed to be adaptable to different engineering optimization problems through user-defined datasets, design variables, objective functions, constraints, and optimization settings.

A battery thermal management system is used as the demonstration application.

## Workflow

The framework consists of two main notebooks:

**1. ANN Hyperparameter Tuning (`01_ANN_Hyperparameter_Tuning.ipynb`)**

- Load and preprocess datasets.
- Configure input and output variables.
- Identify suitable ANN architectures and training hyperparameters based on the imported dataset using KerasTuner.

**2. ANN-Assisted NSGA-II Optimization (`02_ANN_Assisted_NSGAII.ipynb`)**

- Configure design variables, bounds, integer variables, objectives, and constraints.
- Train and evaluate the ANN surrogate model.
- Couple the trained ANN with NSGA-II using pymoo.
- Generate Pareto-optimal solutions.
- Identify compromise solutions based on normalized Euclidean distance to the ideal point.
- Export the top-ranked solutions.


## Requirements and Installation

Python and the libraries listed in `requirements.txt` are required.

## Configuration and Usage

The framework is designed to work with user-provided datasets in CSV format.

To apply the workflow to a new engineering problem:

1. Prepare a dataset containing design variables and corresponding system responses.
2. Specify the dataset path and relevant column names in the configuration cells.
3. Define the ANN hyperparameter search space and run the first notebook.
4. Use the selected ANN hyperparameters in the second notebook.
5. Define variable bounds, integer variables, optimization objectives, and engineering constraints.
6. Run the optimization and examine the Pareto-optimal solutions.

Users should ensure that dataset column names, variable ordering, and variable bounds are consistent with their configuration.

## Dataset Preparation

The framework requires a CSV dataset containing the design variables and their corresponding system responses. Each row represents one simulation or experimental run, while each column represents a design variable or an output quantity.

### BTMS Demonstration Dataset

For the battery thermal management system (BTMS) application, the dataset was generated through numerical simulations.

A parametric study was conducted by varying seven design parameters:

| Design Variable | Description |
|---|---|
| `N_p` | Number of channel passes |
| `V_inlet` | Coolant inlet velocity |
| `H_c` | Channel height |
| `W_c` | Channel width |
| `I_tec` | Thermoelectric module current |
| `N_tec` | Number of thermoelectric modules |
| `t_wall` | Cold-plate wall thickness |

Four system responses were extracted from each simulation:

| Output Variable | Description |
|---|---|
| `T_max` | Maximum battery temperature |
| `dT` | Temperature difference within the battery pack |
| `P_tot` | Total cooling system power consumption |
| `M_tot` | Total cooling system mass |


The resulting dataset was used to train the ANN surrogate model.

### Preparing Your Own Dataset

To use the framework for another engineering problem:

- Save your dataset in CSV format.
- Include all required design variables and ANN output variables as separate columns.
- Ensure that column names exactly match those specified in the configuration cells.

**Dataset Location:** The CSV file can be placed in the same directory as the notebooks, or its location can be specified in the dataset_file configuration parameter. Relative paths are interpreted with respect to the notebook's current working directory.

### Example CSV Structure

For the BTMS demonstration, the CSV file should contain the following columns:

```csv
N_p,V_inlet,H_c,W_c,I_tec,N_tec,t_wall,T_max,dT,P_tot,M_tot
3,0.25,1.5,2.0,1.0,2,3.0,305.42,2.15,45.8,2.35
4,0.50,1.8,3.0,1.5,3,3.5,303.87,1.92,62.4,2.61
5,0.75,1.3,2.5,2.0,2,2.5,301.95,1.75,78.2,2.28
```

The first seven columns represent the design variables, while the remaining four columns represent the corresponding system responses.

For other engineering applications, users can replace these column names with their own variable and response names.

## Configuration Guide

Both notebooks contain configuration cells that allow users to adapt the workflow to their own engineering problems without modifying the underlying optimization implementation.

### Notebook 1: ANN Hyperparameter Tuning

The main configuration parameters include:

- `design_variables`: Names of the input/design variable columns.
- `objective_functions`: Names of the ANN output columns.
- `dataset_file`: Path to the input CSV dataset.

Users can also modify the hyperparameter search space, including the number of hidden layers, number of neurons, activation functions, optimizers, and learning rates.

### Notebook 2: ANN-Assisted NSGA-II Optimization

The second notebook contains additional configuration parameters:

**Design Variables and Bounds**

- `design_variables`: Names of the optimization variables, in the same order as their dataset columns.
- `xl`: Lower bounds of the design variables.
- `xu`: Upper bounds of the design variables.
- `integer_variables`: Names of variables that must take integer values.

The order of the lower and upper bounds must correspond exactly to the order of `design_variables`.

**Objective Functions and Constraints**

- `objective_functions`: ANN outputs to be minimized by NSGA-II.
- `ieq_constraints`: Engineering constraints defined using a variable name, an inequality operator (`<=` or `>=`), and a limit.

**ANN Configuration**

The selected ANN architecture and training hyperparameters obtained from Notebook 1 are transferred to the configuration cell in Notebook 2.

These include the number of neurons in each hidden layer, activation function, optimizer, learning rate, number of epochs, and batch size.

**NSGA-II Configuration**

Users can adjust:

- `pop_size`: Population size.
- `n_gen`: Number of generations.


**Important:** In the current implementation, all objective functions are minimized.


## Demonstration Application: Battery Thermal Management System

The framework was developed and tested using a hybrid battery thermal management system.

The demonstration illustrates how the framework can be applied to computationally expensive engineering design problems.

**Note:** The demonstration dataset is not included in this repository. Users must provide their own datasets to execute the notebooks.

## Methodology

The framework integrates the following methods and tools:

- Artificial Neural Networks for surrogate modeling.
- KerasTuner for hyperparameter optimization.
- StandardScaler for data normalization.
- NSGA-II for multi-objective optimization.
- pymoo for evolutionary optimization.

## Scientific Reference

This project is inspired by the methodology developed and applied in the following research, which investigated ANN-assisted multi-objective optimization of a hybrid battery thermal management system. The original research implementation was developed in MATLAB, while this repository provides a configurable Python implementation of the underlying methodology.

• Haj Ebrahim Hosseini, A.; Houshfar, E. “Surrogate-assisted multi-objective optimization of hybrid thermoelectric–liquid battery thermal management systems.” Energy Conversion and Management, 371 (2027). DOI: 10.1016/j.enconman.2026.122238

