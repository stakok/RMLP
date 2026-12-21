# Interpretable Predictive Models for Healthcare via Rational Multi-Layer Perceptrons

**ACM Transactions on Management Information Systems (TMIS)**  
Volume 15, Issue 3, Article 12 · September 2024

**Authors:** [Thiti Suttaket](https://github.com/tsuttaket) and
[Stanley Kok](https://github.com/stakok)

Department of Information Systems and Analytics, National University of Singapore

[Paper (PDF)](https://dl.acm.org/doi/pdf/10.1145/3671150) |
[ACM Digital Library](https://doi.org/10.1145/3671150) |
[MIMIC-III benchmarks](https://github.com/YerevaNN/mimic3-benchmarks)

## Overview

Two patients can have the same average heart rate over three hours even
when one patient’s readings rise and the other’s fall. The order of the
measurements carries information that the average loses.

**Rational Multi-Layer Perceptrons (RMLP)** learn patterns in sequences
of clinical observations. Each pattern receives a score indicating how
closely it matches a patient’s record. A multilayer perceptron combines
these scores to make a prediction.

## Key Contributions

- **Learning from sequences.** We use weighted finite-state automata to
  extend multilayer perceptrons from fixed sets of features to time series.
- **Interpretable patterns.** Each automaton links observations across
  time, making it possible to inspect which measurements matched a learned
  pattern and in what order.
- **Clinical evaluation.** We evaluated RMLP on six clinical prediction
  tasks. This repository includes two experiments on MIMIC-III.
  - [In-hospital mortality](https://github.com/stakok/RMLP/blob/main/main_ihm.py)
    uses the first 48 hours of intensive care data to predict whether a
    patient will die during the hospital stay.
  - [Decompensation](https://github.com/stakok/RMLP/blob/main/main_decomp.py)
    estimates the risk of death within the next 24 hours as new
    observations arrive.


## Usage

### Data Preparation

1. Download the MIMIC-III dataset by following the instructions provided at [MIMIC-III Getting Started](https://mimic.mit.edu/docs/gettingstarted/).
2. Create two tasks which are the in-hospital mortality and decompensation prediction tasks by following the instructions from the [MIMIC-III Benchmark](https://github.com/YerevaNN/mimic3-benchmarks).


### Training the Model

To train the RMLP model for the in hospital mortality task, run the following command:

    ```sh
    python -u main_ihm.py --log_likelihood_fn=loglikelihood_filename --deep_supervision=1 --pattern_specs="3-7_6-4_9-7_12-7_15-2_18-7" --batch_size=128 --data=data_folder --dropout=0.0 --clip=0 --mlp_hidden_dim=0 --num_mlp_layers=1 --mlp_pattern_NN="30" --target_repl_coef=0.5 --epochs=200 --file_name=output_filename
    ```

To train the RMLP model for the decompensation task, run the following command:

    ```sh
    python -u main_decomp.py --log_likelihood_fn=loglikelihood_filename --pattern_specs='3-10_4-10_5-10' --mlp_hidden_dim=0 --num_mlp_layers=1 --dropout=0 --batch_size=25 --file_name=output_filename --epochs=0 --mlp_pattern_NN="30-10" 
    ```
