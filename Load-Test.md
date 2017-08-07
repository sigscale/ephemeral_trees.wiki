Use the `make check` target to run common_test. The load suite will produce a graph which looks something like this:

![load test graph](https://raw.githubusercontent.com/vances/ephemeral_trees/master/test/ephemeral_trees_load_SUITE_data/example-graph.png)

The test case performs a random size (5-11K) batch of inserts every second and runs an expire of entries older than a minute every 10K inserts. Here we see that expiry is taking an average of 60-80ms.
