# 5G RAN Resource Allocation Simulator

## Project Overview

This project implements a simplified 5G Radio Access Network (RAN) resource allocation simulator using Python. It compares two scheduling algorithms — **Round Robin (RR)** and **Proportional Fair (PF)** — in terms of cumulative rate performance and user fairness.

The simulation models multiple users sharing available Resource Blocks (RBs) over several time slots under randomly varying channel conditions.

The main objective is to understand how different scheduling strategies allocate radio resources and balance system performance with fairness among users.

## Objectives

- Simulate a simplified multi-user wireless communication environment.
- Generate random channel variations using an exponential fading model.
- Implement Round Robin and Proportional Fair scheduling algorithms.
- Compare cumulative rate performance and Jain's Fairness Index.
- Evaluate performance across multiple random channel realisations.
- Visualise and analyse the simulation results.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab
- GitHub

## Simulation Parameters

| Parameter | Value |
|---|---:|
| Number of users | 10 |
| Number of Resource Blocks | 50 |
| Number of time slots | 1000 |
| Channel quality range | 0.5–2.0 |
| Channel fading model | Exponential distribution |
| Validation experiments | 30 random seeds |

## Methodology

### 1. Channel Modelling

An exponential fading model is used to represent variations in wireless channel conditions.

The channel quality of each user is multiplied by a randomly generated fading value to calculate the Signal-to-Noise Ratio (SNR).

The achievable rate is represented using the Shannon capacity expression:

\[
R = \log_2(1+SNR)
\]

This provides an abstract spectral-efficiency value in bits/s/Hz for each user, time slot and Resource Block.

### 2. Round Robin Scheduling

Round Robin is a simple scheduling algorithm that allocates Resource Blocks to users in a cyclic order.

Each user receives a fair share of resources when the allocation is evenly divisible, without considering variations in channel quality.

### 3. Proportional Fair Scheduling

Proportional Fair scheduling considers both the instantaneous achievable rate and the user's average throughput.

The scheduling metric is:

\[
PF_k = \frac{R_k}{T_k}
\]

where:

- \(R_k\) is the instantaneous achievable rate of user \(k\).
- \(T_k\) is the user's average throughput.

The user with the highest PF metric is selected for each Resource Block.

This implementation uses a simplified PF-style scheduling approach with average throughput updated at the end of each time slot.

### 4. Performance Evaluation

The two scheduling algorithms are compared using:

**Cumulative Rate Score**

The sum of the achievable rate values accumulated across users, time slots and allocated Resource Blocks. This is an abstract simulation score, not actual measured throughput in Mbps.

**Jain's Fairness Index**

Jain's Fairness Index measures how evenly the resources or performance are distributed among users.

\[
J(x)=\frac{(\sum_{i=1}^{n}x_i)^2}{n\sum_{i=1}^{n}x_i^2}
\]

The index ranges from 0 to 1. A value closer to 1 indicates more equal distribution.

## Simulation Results

### Initial Simulation

The initial simulation showed that Proportional Fair scheduling achieved a higher cumulative rate score and a slightly higher fairness index than Round Robin scheduling.

### 30-Seed Validation

To evaluate consistency, the simulation was repeated using **30 different random seeds**, generating 30 independent random channel realisations under the same simulation settings.

The mean and standard deviation of the results were calculated.

| Performance Metric | Round Robin | Proportional Fair |
|---|---:|---:|
| Mean cumulative rate score | 48,455.75 | 104,501.07 |
| Standard deviation | 152.62 | 96.14 |
| Mean Jain's Fairness Index | 0.9340 | 0.9472 |
| Fairness standard deviation | 0.0011 | 0.0005 |

### Key Observations

- Proportional Fair achieved an average cumulative rate score approximately **115.66% higher** than Round Robin in these experiments.
- Proportional Fair achieved a higher cumulative rate score in all 30 experiments.
- Proportional Fair also achieved a higher Jain's Fairness Index in all 30 experiments.
- The mean fairness index increased from 0.9340 to 0.9472.
- The results showed relatively low variation across the 30 random channel realisations.

These observations apply to the channel model and simulation parameters used in this project; they should not be interpreted as a guarantee of performance in every real-world wireless network.

## Visual Results

The following graphs are available in the `results/` directory:

### Initial Simulation
- `resource_allocation.png`
- `throughput_comparison.png`
- `fairness_comparison.png`

### 30-Seed Validation
- `extended_validation_results.csv`
- `extended_validation_summary.csv`
- `extended_validation_throughput.png`
- `extended_validation_fairness.png`

The CSV files contain the individual experiment results and summary statistics. The graphs provide visual comparisons of the scheduling algorithms.

## Project Structure

```text
5G-RAN-Resource-Allocation-Simulator/
│
├── 5G_RAN_Resource_Allocation_Simulator.ipynb
├── README.md
├── requirements.txt
│
├── resource_allocation.png
├── throughput_comparison.png
├── fairness_comparison.png
│
├── validation_results.csv
├── validation_summary.csv
├── validation_throughput.png
├── validation_fairness.png
│
├── extended_validation_results.csv
├── extended_validation_summary.csv
├── extended_validation_throughput.png
└── extended_validation_fairness.png
```

## Limitations

- This is an educational simulation and not a complete 5G or 3GPP-compliant RAN implementation.
- The channel model uses simplified exponential fading.
- The PF scheduler is a simplified implementation.
- The cumulative rate score is not actual network throughput in Mbps.
- The validation evaluates random channel realisations under fixed simulation settings; it does not cover every possible network condition.

## Future Enhancements

- Evaluate scheduler performance with different numbers of users.
- Investigate different channel conditions and fading models.
- Study the impact of varying the number of Resource Blocks.
- Explore QoS-aware and latency-aware resource allocation.
- Investigate machine learning-based resource allocation techniques.

## Conclusion

This project provided a practical understanding of radio resource allocation in a simplified multi-user wireless communication environment.

By implementing and comparing Round Robin and Proportional Fair scheduling, the simulation demonstrated the importance of considering both achievable rate and user fairness when allocating radio resources.

The 30-seed validation provided additional evidence that the observed results were consistent across multiple random channel realisations under the selected simulation settings.

The project also provides a foundation for exploring more advanced resource allocation strategies relevant to 5G and emerging 6G wireless communication systems.

