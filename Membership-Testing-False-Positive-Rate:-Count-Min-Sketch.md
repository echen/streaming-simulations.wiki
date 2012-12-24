Each Count-Min sketch is of size 4096 bits. We vary the depth and width of each sketch, while maintaining its size at 4096 bits, to see how the false positive rate changes. (Assuming we store each count in the count table as an integer, the size of a Count-Min sketch with depth `d` and width `w` is `32 * dw` bits.)

[![Simulated FP Rate](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_simulated_fp_rate.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_simulated_fp_rate.png)

Let's also plot the expected false positive rate as a black line on top of the simulated one.

[![Expected and Simulated FP Rate](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_simulated_and_expected_fp_rate.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_simulated_and_expected_fp_rate.png)

And here's a zoomed in version:

[![Zoomed](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_fp_rate_zoomed.png)](https://dl.dropbox.com/u/10506/blog/streaming-simulations/cms_fp_rate_zoomed.png)