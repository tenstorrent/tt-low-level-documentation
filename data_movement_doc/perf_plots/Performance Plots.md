# Data Movement Performance Plots

This file contains visual representations of performance results from our various data movement primitive tests. A separate set of results is present for both architectures (i.e. Wormhole_B0 and Blackhole).

In all plots, "Sender" or "Writer" refers to outgoing data movement primitives where the master core(s) issue(s) a write transaction to subordinate cores or to DRAM. RISCV 0/NOC 0 is typically used for these transactions. On the other hand, "Receiver" or "Reader" refers to incoming data movement primitives where the master core(s) issue(s) a read transaction. RISCV 1/NOC 1 is typically used for these transactions.

For each test case, two plots are given to provide meaning from both the Hardware and the Software perspectives. The "Transaction Size vs Duration" plot depicts how long data movement takes to complete for a specific combination of test parameters (i.e. number of transactions and transaction sizes). This may be useful for kernel developers to gauge the latency of their OPs. The "Transaction Size vs Bandwidth" plot depicts how much the NOC capacity is saturated by data movement kernels using different combination of test parameters. This may be useful to gauge the effective performance of different data movement scenarios.

For steps to reproduce these plots, refer to our general [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/README.md).

For more information on each test, refer to the README under each test primitive directory, e.g. [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/dram_unary/README.md) for DRAM tests

## Wormhole_B0

### DRAM Interleaved Packet Sizes

![DRAM Interleaved Packet Sizes](./wormhole_b0/images/DRAM%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/DRAM%20Interleaved%20Packet%20Sizes.csv).

Dram read bandwidth saturates at about 37 B/cycle, according to HW experiments. DRAM write bandwidth should saturate at 64 B/cycle, instead of 35 B/c. There may be some configuration problem with the dram controller/phy or this may be the physical limit of the dram.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/dram_unary/README.md).

### One to One Packet Sizes

![One to One Packet Sizes](./wormhole_b0/images/One%20to%20One%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20One%20Packet%20Sizes.csv).

Bandwidth in steady state, with > 2KB packet sizes, is close to theoretical max. Under 2KB, the bandwidth is limitted by either the RISC latency or by the NOC sending from L1 latency.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_one/README.md).

### Loopback Packet Sizes

![Loopback Packet Sizes](./wormhole_b0/images/Loopback%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/Loopback%20Packet%20Sizes.csv).

Loopback will have similar characteristics to the one to one test, however it uses two ports to send and receive data, as such it is more likely to cause contention.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/loopback/README.md).

### One from One Packet Sizes

![One from One Packet Sizes](./wormhole_b0/images/One%20from%20One%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20from%20One%20Packet%20Sizes.csv).

Bandwidth in steady state, with > 2KB packet sizes, is close to theoretical max. Under 2KB, the bandwidth is limitted by the RISC latency.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_from_one/README.md).

### One to All Packet Sizes
#### Unicast
##### 2x2
##### With Loopback

![One to All Unicast 2x2 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 2x2 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid. The bandwidth characteristics are similar to the one to one test. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 4x4
##### With Loopback

![One to All Unicast 4x4 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 4x4 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid. The bandwidth characteristics are similar to the one to one test. As the grid size increases, the number of transactions needed to saturate NOC decreases because the NOC needs to send num cores more packets. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 10x10
##### With Loopback

![One to All Unicast 10x10 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 10x10 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid. The bandwidth characteristics are similar to the one to one test. As the grid size increases, the number of transactions needed to saturate NOC decreases because the NOC needs to send num cores more packets. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Unlinked
##### 2x2
##### With Loopback

![One to All Multicast Unlinked 2x2 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 2x2 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Unlinked 5x5 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 5x5 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction. As the grid size increases, the number of write acks increases which degrades bandwidth.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Unlinked 11x10 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 11x10 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction. As the grid size increases, the number of write acks increases which degrades bandwidth.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Linked
##### 2x2
##### With Loopback

![One to All Multicast Linked 2x2 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 2x2 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Linked 5x5 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 5x5 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical. As the grid size increases, the number of write acks increases which degrades bandwidth. Posted multicasts do not have this issue, however it is not safe to use posted multicast due to a hardware bug.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Linked 11x10 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 11x10 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical. As the grid size increases, the number of write acks increases which degrades bandwidth. Posted multicasts do not have this issue, however it is not safe to use posted multicast due to a hardware bug.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Linked Semaphore
##### 2x2
##### With Loopback

![One to All Multicast Linked Semaphore 2x2 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 2x2 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Linked Semaphore 5x5 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 5x5 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Linked Semaphore 11x10 Packet Sizes with Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 11x10 Packet Sizes without Loopback](./wormhole_b0/images/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

### One from All Packet Sizes

![One from All Packet Sizes](./wormhole_b0/images/One%20from%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/One%20from%20All%20Packet%20Sizes.csv).

At small packet sizes, the bandwidth is limited by the RISC latency. As the packet size increases, the bandwidth approaches 64 B/cycle. Similar to the one from one test.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_from_all/README.md).

### All to All Packet Sizes

![All to All Packet Sizes](./wormhole_b0/images/All%20to%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/All%20to%20All%20Packet%20Sizes.csv).

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/all_to_all/README.md).

### All from All Packet Sizes

![All from All Packet Sizes](./wormhole_b0/images/All%20from%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./wormhole_b0/csv/All%20from%20All%20Packet%20Sizes.csv).

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/all_from_all/README.md).

## Blackhole

### DRAM Interleaved Packet Sizes

![DRAM Interleaved Packet Sizes](./blackhole/images/DRAM%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/DRAM%20Interleaved%20Packet%20Sizes.csv).

Dram read bandwidth saturates at about 37 B/cycle, according to HW experiments. DRAM write bandwidth should saturate at 64 B/cycle, instead of 35 B/c. There may be some configuration problem with the dram controller/phy or this may be the physical limit of the dram.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/dram_unary/README.md).

### One to One Packet Sizes

![One to One Packet Sizes](./blackhole/images/One%20to%20One%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20One%20Packet%20Sizes.csv).

Bandwidth in steady state, with > 2KB packet sizes, is close to theoretical max. Under 2KB, the bandwidth is limitted by either the RISC latency or by the NOC sending from L1 latency.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_one/README.md).

### Loopback Packet Sizes

![Loopback Packet Sizes](./blackhole/images/Loopback%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/Loopback%20Packet%20Sizes.csv).

Loopback will have similar characteristics to the one to one test, however it uses two ports to send and receive data, as such it is more likely to cause contention.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/loopback/README.md).

### One from One Packet Sizes

![One from One Packet Sizes](./blackhole/images/One%20from%20One%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20from%20One%20Packet%20Sizes.csv).

Bandwidth in steady state, with > 2KB packet sizes, is close to theoretical max. Under 2KB, the bandwidth is limitted by the RISC latency.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_from_one/README.md).

### One to All Packet Sizes
#### Unicast
##### 2x2
##### With Loopback

![One to All Unicast 2x2 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 2x2 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid. The bandwidth characteristics are similar to the one to one test. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 4x4
##### With Loopback

![One to All Unicast 4x4 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 4x4 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%204x4%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid. The bandwidth characteristics are similar to the one to one test. As the grid size increases, the number of transactions needed to saturate NOC decreases because the NOC needs to send num cores more packets. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 10x10
##### With Loopback

![One to All Unicast 10x10 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Unicast 10x10 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Unicast%2010x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid. The bandwidth characteristics are similar to the one to one test. As the grid size increases, the number of transactions needed to saturate NOC decreases because the NOC needs to send num cores more packets. Note that it may appear that multicast has lower bandwidth, however multicast sends less data and has much lower latency, so it is prefered to use multicast.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Unlinked
##### 2x2
##### With Loopback

![One to All Multicast Unlinked 2x2 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 2x2 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Unlinked 5x5 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 5x5 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction. As the grid size increases, the number of write acks increases which degrades bandwidth.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Unlinked 11x10 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Unlinked 11x10 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%2011x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using unlinked multicast. Bandwidth degrades due to path reserve being done after every transaction. As the grid size increases, the number of write acks increases which degrades bandwidth.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Linked
##### 2x2
##### With Loopback

![One to All Multicast Linked 2x2 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 2x2 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Linked 5x5 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 5x5 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical. As the grid size increases, the number of write acks increases which degrades bandwidth. Posted multicasts do not have this issue, however it is not safe to use posted multicast due to a hardware bug.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Linked 11x10 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked 11x10 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%2011x10%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using linked multicast. Linked causes path reserve to be done only once for all transactions, as such performance approaches theoretical. As the grid size increases, the number of write acks increases which degrades bandwidth. Posted multicasts do not have this issue, however it is not safe to use posted multicast due to a hardware bug.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

#### Multicast Linked Semaphore
##### 2x2
##### With Loopback

![One to All Multicast Linked Semaphore 2x2 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 2x2 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%202x2%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a small grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 5x5
##### With Loopback

![One to All Multicast Linked Semaphore 5x5 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 5x5 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%205x5%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a medium grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

##### 11x10
##### With Loopback

![One to All Multicast Linked Semaphore 11x10 Packet Sizes with Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20with%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20with%20Loopback.csv).

##### Without Loopback

![One to All Multicast Linked Semaphore 11x10 Packet Sizes without Loopback](./blackhole/images/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20without%20Loopback.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20to%20All%20Multicast%20Linked%20Semaphore%20Packet%20Sizes%20without%20Loopback.csv).

This test sends to a large grid using linked multicast with semaphore synchronization.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_to_all/README.md).

### One from All Packet Sizes

![One from All Packet Sizes](./blackhole/images/One%20from%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/One%20from%20All%20Packet%20Sizes.csv).

At small packet sizes, the bandwidth is limited by the RISC latency. As the packet size increases, the bandwidth approaches 64 B/cycle. Similar to the one from one test.

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/one_from_all/README.md).

### All to All Packet Sizes

![All to All Packet Sizes](./blackhole/images/All%20to%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/All%20to%20All%20Packet%20Sizes.csv).

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/all_to_all/README.md).

### All from All Packet Sizes

![All from All Packet Sizes](./blackhole/images/All%20from%20All%20Packet%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./blackhole/csv/All%20from%20All%20Packet%20Sizes.csv).

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/all_from_all/README.md).

## Quasar

> Results collected on the `emu-quasar-1x3` emulator (test id 912, single DM core).
> Each timed region repeats the write(+flush) **100 times** inside one profiler zone and
> the reported value is the zone duration divided by the iteration count, so fixed
> per-run overhead is amortized and the numbers reflect steady-state per-write cost.
> Because the 1x3 emulator has no fast-dispatch cores, runs execute in slow-dispatch
> mode, under which the profiler does not increment `run_host_id`; the plotted per-run
> values are reconstructed from the profiler CSV in execution order.

### Quasar Cache Write Sizes

Compares single-DM-core write performance to Tensix L1, swept over total data size
(8B–2KB, multiples of 8), across four write modes:

- **Uncached (1B stores)** — uncached port (`base + MEM_L1_UNCACHED_BASE`, +4MB alias), one byte at a time.
- **Uncached (8B stores)** — same uncached port, 64-bit stores (the natural DM-core store width).
- **Cached + flush (fence per line)** — 64-bit cacheable stores, then the library `flush_l2_cache_range`, which fences twice per 64B line.
- **Cached + flush (single fence)** — identical cacheable stores, then bare flush-register writes over the touched lines with a single completion fence after all iterations.

Key takeaways (amortized cycles per write):

- **Store width dominates the uncached port.** 8-byte stores cost ~13–14 cyc/store (64B ≈ 141, 2KB ≈ 3.4k); byte-at-a-time is ~8x worse (2KB ≈ 24.3k) since each byte pays full TL1 latency.
- **How you flush matters a lot.** The single-fence flush is much cheaper than the library per-line-fenced `flush_l2_cache_range` — e.g. 2KB: ~3.9k vs ~4.4k cycles, and at small sizes ~95 vs ~165. Prefer the single-fence pattern for multi-line flushes.
- **Cache+flush still does not beat uncached-8B here.** Even with the efficient flush, uncached-8B is fastest at every size (2KB: ~3.4k vs ~3.9k). Cache+flush would only pay off with subsequent reads or scattered sub-64B updates that coalesce before one flush — cases this write-only, no-reuse test does not exercise.
- Top row is duration (amortized cycles/write); bottom row is bandwidth (bytes/cycle); the right column zooms into the ≤64B region.

**When to use which (write-only to L1):**

- **Any size, fire-and-forget writes → uncached port with 8-byte stores** (fastest at every size in this sweep).
- **If you must flush, use the single-fence pattern, not `flush_l2_cache_range`** — the library's per-line fencing is the dominant cost for multi-line ranges.
- **Cache + flush → only with reuse** (data read back, or repeated sub-line updates that coalesce before one flush).

> Note: earlier iterations of this test were misleading due to measurement bugs (byte-at-a-time writes, a single un-amortized timed pass, and a missing completion fence on the uncached path). With 8-byte stores, per-iteration completion fences, and 100-iteration amortization, the uncached numbers align with prior standalone measurements (~15 cyc per 8-byte store).

![Quasar Cache Write Sizes](./quasar/images/Quasar%20Cache%20Write%20Sizes.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20Cache%20Write%20Sizes.csv).

For more information on this primitive, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/quasar_cache_perf/README.md).

### Quasar IDMA Performance

> Results collected on the `emu-quasar-1x3` emulator (aether `release_Quasar_A0_1.0.0_v2026.W39.0`),
> test ids 913-917 and 919-922, one Tensix, slow dispatch. Every point copies tiles L1 -> L1 from
> the DM cores of one kernel, through either the IDMA engine or the NOC (a non-posted write
> loopback to the core's own L1). The copy is timed with `rdcycle` on the DM core, not the
> profiler, so **cycles are DM (overlay) clock cycles**: nominally 2 GHz, against 1.35 GHz for
> the NOC. Every point verifies `dst == src`. The emulator runs the reset-default L1 hash, not the
> performant hash silicon uses. IDMA results were within a few percent with the performant hash
> in an earlier run, but NOC bulk bandwidth was much higher (serialized 64 KB: 162 vs
> 56 B/cycle), so treat the NOC lines as a lower bound.

How the copies are issued: both the IDMA and the NOC use the same path, so they pay the same RISC-V
cost. The hardware address generator produces src and dst, and each tile is one address-generator
push plus one command-buffer issue. The issue loop is the same five instructions in both modes.
IDMA: one IDMA transaction per tile. The request VC auto-increments over the 8 IDMA VCs, so consecutive transactions
land on different IDMA engines (8 engines x 16 B/cycle = 128 B/cycle per Tensix). Optionally,
`MAX_BYTES_IN_PACKET` splits each tile into packets, and the VC then advances per packet. Up to
6 DM cores (DM2..DM7) issue concurrently; DM0/DM1 run the runtime. NOC: one non-posted write per
tile on the NOC write VC, waited for on the command buffer's write-ack counter, with
`MAX_BYTES_IN_PACKET` at the 8 KB that `noc_async_write` uses. Issuing this way costs about 9 DM
cycles per write, against about 22 for `noc_async_write`.

#### Quasar IDMA vs NOC Bandwidth

Pipelined copy: every tile is issued, then one wait for completion.

- **The IDMA reaches 109-118 B/cycle** (85-92 % of the 128 B/cycle 8-engine limit) for 2-16 KB tiles from one core, and 99 B/cycle at 1 KB.
- **Small tiles are issue-bound**: one core issues an IDMA transaction every 7.5 DM cycles and a NOC write every 9 cycles (16 B tiles: 2.1 vs 1.7 B/cycle). Six cores issue about 3x faster for IDMA (16 B: 6.3, 128 B: 53 B/cycle) and 1.7x for NOC.
- **NOC loopback writes plateau at 56-60 B/cycle** from 2 KB tiles up, with 1 or 6 cores. With one core the IDMA moves 1.2x more up to 256 B, about 2x more for 1-32 KB, and 1.5x more for unsplit 64 KB tiles; with six cores, 1.5-2.2x at every size.
- **Unsplit large tiles fall off** (1 core 64 KB: 92 B/cycle; 6 cores from 16 KB). One transaction occupies one engine, and with only a few large tiles in flight some engines sit idle. See the packet-size plots below for the fix.

![Quasar IDMA vs NOC Bandwidth](./quasar/images/Quasar%20IDMA%20vs%20NOC%20Bandwidth.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20IDMA%20vs%20NOC%20Bandwidth.csv).

#### Quasar IDMA Packet Size Sweep

Pipelined IDMA copy with `MAX_BYTES_IN_PACKET` swept from 16 B (1 KB for tiles >= 8 KB) up to the
tile size, request VC advancing per packet. Each cell is the bandwidth for one (tile size, packet
size) pair. The diagonal is "no split"; the outlined cell is the best packet size for the row.

- **Never split tiles of 4 KB or less.** The packetizer costs about 5 DM cycles per packet per issuing core, so a packet of P bytes caps one core at about P/5 B/cycle (16 B packets: 3 B/cycle). The best split gains at most 5 % over no split.
- **Split large tiles into 1-8 KB packets.** With 1 core, 2 KB packets hold 117 B/cycle for every tile from 8 to 64 KB.

![Quasar IDMA Packet Size Sweep](./quasar/images/Quasar%20IDMA%20Packet%20Size%20Sweep.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20IDMA%20Packet%20Size%20Sweep.csv).

#### Quasar IDMA Optimal Packet Size

Best packet size per tile size (from the sweep above) against not splitting. Gains: 1 core +11 %
at 16 KB, +29 % at 32 KB and +69 % at 64 KB; 6 cores +8 % to +28 % for 8-64 KB.

> The large-tile points use 3-18 tiles, so ramp-up and drain are a visible part of the time.
> The 1-core 64 KB unsplit copy measures 92 B/cycle with 18 tiles (plot above) and 69 B/cycle
> with the 9 tiles used here.

![Quasar IDMA Optimal Packet Size](./quasar/images/Quasar%20IDMA%20Optimal%20Packet%20Size.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20IDMA%20Optimal%20Packet%20Size.csv).

#### Quasar IDMA vs NOC Serialized

One DM core, one transaction in flight: issue, wait for completion (IDMA ack, or NOC write
ack), issue the next. Left: latency of one transaction. Right: the resulting bandwidth.

- **Fixed latency: IDMA about 54 DM cycles, NOC 83-88** (tiles <= 64 B). Unsplit IDMA is faster up to 512 B.
- **An unsplit IDMA transaction is capped at one engine (16 B/cycle)**, so from 1 KB the NOC wins (64 KB: NOC 56 vs IDMA 15.7 B/cycle).
- **Splitting the transaction fixes that.** With 256 B-1 KB packets (8 KB at 64 KB) and the VC advancing per packet, one transaction is spread over the engines. The IDMA then beats the NOC at every size: 4 KB = 35 vs 26, 64 KB = 102 vs 56 B/cycle. Splitting NOC writes changes nothing, so the two NOC lines coincide.

![Quasar IDMA vs NOC Serialized](./quasar/images/Quasar%20IDMA%20vs%20NOC%20Serialized.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20IDMA%20vs%20NOC%20Serialized.csv).

#### Quasar IDMA vs NOC 2KB Packets

One packet size for every tile size instead of the best one per tile: `MAX_BYTES_IN_PACKET` =
2 KB for both the IDMA (request VC advancing per packet) and the NOC, pipelined, 1 and 6 DM cores.
Dashed: the default packet size (the IDMA and NOC lines of the first plot).

- **IDMA holds 109-120 B/cycle from 2 KB to 64 KB tiles with one core, and 112-114 with six** (64 KB: 120 vs 92 unsplit, 113 vs 89). Tiles of 2 KB or less are not split, so they match the default within 6 %.
- **The NOC does not change** (within 4 % of the default at every size): the packet size does not move its 56-60 B/cycle cap.

![Quasar IDMA vs NOC 2KB Packets](./quasar/images/Quasar%20IDMA%20vs%20NOC%202KB%20Packets.png)
To view these results in a table, refer to the relevant [csv](./quasar/csv/Quasar%20IDMA%20vs%20NOC%202KB%20Packets.csv).

**When to use which (L1 -> L1 on one Tensix):**

- **Bulk copies → IDMA**, with the request VC rotating over the 8 IDMA VCs: about 2x the NOC loopback bandwidth, at the same RISC-V issue cost.
- **Tiles above 8 KB → set `MAX_BYTES_IN_PACKET` to 1-8 KB** with the VC advancing per packet. **2 KB is a safe single setting for every tile size**: it never splits tiles of 2 KB or less, and holds 109-120 B/cycle above that.
- **Latency-bound single transfers → IDMA**: lower fixed latency. Above about 1 KB, split the transfer into 256 B-1 KB packets.

For more information on these tests, refer to [README](https://github.com/tenstorrent/tt-metal/tree/main/tests/tt_metal/tt_metal/data_movement/quasar_idma_perf/README.md).
