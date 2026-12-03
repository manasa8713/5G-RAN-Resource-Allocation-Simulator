5G RAN Resource Allocation Simulator

Project Overview

This project implements a simplified 5G-style Radio Access Network (RAN) resource allocation simulator using Python. It compares two scheduling algorithms: Round Robin (RR) and Proportional Fair (PF).

The simulation considers multiple users, time-varying wireless channel conditions and available Resource Blocks (RBs). The objective is to evaluate how different scheduling strategies affect aggregate throughput and user fairness.

Objectives

Model time-varying wireless channel conditions.

Implement Round Robin resource allocation.

Implement Proportional Fair scheduling.

Compare resource block allocation among multiple users.

Evaluate aggregate throughput and fairness using Jain's Fairness Index.

Technologies Used

Python

NumPy

Pandas

Matplotlib

Google Colab

Simulation Parameters

Parameter

Value

Number of users

10

Number of resource blocks

50

Number of time slots

1000

Channel model

Exponential fading

Scheduling algorithms

RR and PF

Methodology

1. Channel Modelling

Time-varying channel conditions are generated using an exponential fading model. The signal-to-noise ratio is used to calculate an abstract spectral-efficiency value using:

Rate = log2(1 + SNR)

2. Round Robin Scheduling

Round Robin allocates resource blocks to users in a cyclic order, providing equal resource block allocation.

3. Proportional Fair Scheduling

Proportional Fair scheduling considers instantaneous achievable rate relative to the user's average past throughput. This balances system throughput and user fairness.

Performance Evaluation

The algorithms are compared using:

Resource Block Allocation

Aggregate Throughput

Jain's Fairness Index

Jain's Fairness Index is calculated as:

J = (sum(x)^2) / (N * sum(x^2))

where x represents the achieved throughput of each user and N is the number of users.

Simulation Results

Both scheduling algorithms were evaluated across five different random channel realizations using seeds 1–5.

Average Performance

Metric

Round Robin

Proportional Fair

Mean cumulative rate score

48,458.15

104,552.91

Standard deviation

173.13

128.18

Mean Jain's Fairness Index

0.9346

0.9476

Fairness standard deviation

0.0012

0.0006

Proportional Fair achieved an average cumulative rate score improvement of approximately 115.76% over Round Robin across the five experiments. It also achieved a higher average Jain's Fairness Index.

Validation Graphs

Average Throughput Across Five Seeds



Average Fairness Across Five Seeds



Validation Data

results/validation_results.csv – Individual results for all five random seeds.

results/validation_summary.csv – Mean and standard deviation of the performance metrics.

Note: These are results from a simplified educational 5G-style scheduling model. The cumulative rate score is a simulated metric, not measured throughput in Mbps.

Conclusion

The simulation demonstrates the impact of scheduling algorithms on resource allocation, aggregate throughput and user fairness in a multi-user wireless communication environment.

The results highlight the benefits of channel-aware Proportional Fair scheduling compared with conventional Round Robin allocation.

Scope and Limitations

This is an educational, simplified 5G-style scheduling model. It does not implement the complete 3GPP 5G NR physical layer, MAC scheduler or standard-compliant radio procedures. The reported throughput values are simulated aggregate spectral-efficiency values, not measured Mbps.

Future Enhancements

Evaluate different user densities and resource block configurations.

Study the impact of different channel conditions.

Compare additional scheduling algorithms.

Investigate machine learning-based radio resource allocation.
