# Single Run

Here's the performance of four HyperLogLogs of different sizes, on a single run:

![HyperLogLog Cardinality Estimation](https://imgur.com/Sfc1mYF.png)

Here's the same data, but plotting the absolute value of the relative error:

![HyperLogLog Cardinality Estimation, Absolute Value](https://imgur.com/EtfUTPL.png)

# Aggregating over Multiple Runs

Here we run each size for 100 trials, and take the median absolute error:

![HyperLogLog Median Absolute Error](https://imgur.com/N0FV19N.png)

Here we run each size for 100 trials, and plug the median estimate into the error function:

![HyperLogLog Median Estimate](https://imgur.com/BuV2LMo.png)