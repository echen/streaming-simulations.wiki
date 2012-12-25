# Single Run

Here is the performance of four HyperLogLogs of different sizes, on a single run:

[![HyperLogLog Cardinality Estimation](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog-cardinality-estimation.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog-cardinality-estimation.png)

Here is the same data, but plotting the absolute value of the relative error:

[![HyperLogLog Cardinality Estimation, Absolute Value](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog-cardinality-estimation-absolute.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog-cardinality-estimation-absolute.png)

# Aggregating over Multiple Runs

Here we run each size for 100 trials, and take the median absolute error:

[![HyperLogLog Median Absolute Error](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog_median_abs_error.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog_median_abs_error.png)

Here we run each size for 100 trials, and plug the median estimate into the error function:

[![HyperLogLog Median Estimate](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog_median_estimate.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/hyperloglog_median_estimate.png)