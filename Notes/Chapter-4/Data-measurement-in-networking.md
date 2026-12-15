# Data Measurement in Networking

#### Data Rate:

**Data Rate**: Amount of data transmitted during a period of time over a network. It measures the speed of transmitting data.

**Formula**:

$$
\text{Data Rate} = \frac{\text{Amount of Data}}{\text{Time}}
$$

**Example**:

Suppose we transmit 100 Mb of data in 10 seconds:

$$
\text{Data Rate} = \frac{\text{100 Mb}}{\text{10 s}} = {\text{10 Mbps}}
$$

#### A Worldwide confusion

Have you ever checked your storage capacity? You might be confused about why your 1TB storage is shown with a smaller number.

So let's understand why.

There are multiple types of standard number systems. Two of them are the Decimal system and the Binary system.

**Decimal System (SI)**: The decimal number system is a positional numeral system with base 10. It uses digits from 0 to 9 to represent quantities.

For example, (123)<sub><span>10</span></sub> in powers of 10 is expressed as 1 × 10<sup><span>2</span></sup> + 2 × 10<sup><span>1</span></sup> + 3 × 10<sup><span>0</span></sup>. 1 is in the hundreds place, 2 is in the tens place, and 3 is in the units place (123).

**Binary System (IEC)**: The binary number system is a positional numeral system with base 2. And it's always written using 0s and 1s.

For example, a decimal number 26 is expressed as (11010)<sub><span>2</span></sub> in a binary system. A binary number (1011)<sub><span>2</span></sub> is expressed in powers of 2 as (1 × 2<sup><span>3</span></sup>) + (0 × 2<sup><span>2</span></sup>) + (1 × 2<sup><span>1</span></sup>) + (1 × 2<sup><span>0</span></sup>).

![Decimal and Binary System Comparison Table](https://media.geeksforgeeks.org/wp-content/uploads/20240424161036/difference-between-decimal-and-binary-number-system.png)

**SI, IEC, and ISO/IEC 80000**: The SI (International System of Units) uses decimal prefixes based on powers of 10, while the IEC (International Electrotechnical Commission) introduced binary prefixes based on powers of 2 to distinguish binary measurements from decimal ones. These conventions are covered by the international ISO/IEC 80000 standard, which defines quantities, units, and their symbols, including those used in information technology.

| Prefix      | SI (Decimal)                  | IEC (Binary)                 |
| ----------- | ----------------------------- | ---------------------------- |
| Kilo / Kibi | (10^3) = 1,000                | (2^{10}) = 1,024             |
| Mega / Mebi | (10^6) = 1,000,000            | (2^{20}) = 1,048,576         |
| Giga / Gibi | (10^9) = 1,000,000,000        | (2^{30}) = 1,073,741,824     |
| Tera / Tebi | (10^{12}) = 1,000,000,000,000 | (2^{40}) = 1,099,511,627,776 |

If you wanna learn more about decimal and binary numbers, check the link at the bottom of the post.

So back to our first question. Why is 1TB not always shown as 1TB?!

The answer is the difference between binary and decimal numbers.

Storage manufacturers generally use the SI (decimal) system, while computers often use binary calculations but may display decimal-style unit labels.

For example, a 10 MB storage device contains 10,000,000 bytes. However, a computer may display it as approximately 9.54 MB because it uses binary calculations (1 MiB = 1,048,576 bytes). This value is actually about 9.54 MiB, even if the computer labels it as MB.

Back to our network stuff. I mentioned this to tell you ***Networks use SI (decimal) system***. (I could simply tell this at first but I decided to bring you to the computers world! aha aha so cringe). For Example **1 Gbps = (10^9) bits/s.**

#### Bandwidth

**Bandwidth**: The maximum amount of data an internet connection can carry per unit of time, measured in Mbps or Gbps. It describes the connection's capacity, not how fast data travels or how much data is actually transferred. It means a 10 Mbps connection won't always give us a speed of 10 Mbps.

**Example**: Imagine a road with 3 lanes. This road can carry lots of cars, and it can also carry 3 cars side by side at a given moment. Imagine a gate in a part of the road which calculates how many cars passed at once. The output will be 3 because the road has 3 lanes.

![Example Image of road](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTkulQL6iU1k18Hd9lmOuxh1nXtD8WrIVbxd9c7H5S8dA&s=10)

##### Types of Bandwidth:

**Download bandwidth**: The amount of data a device can receive from the internet per unit of time.

**Upload bandwidth**: The amount of data a device can send to the internet per unit of time.

**Note**: Bandwidth is represented using units such as Kbps, Mbps, Gbps, etc. Network data rates generally use the decimal system.

#### Throughput

Assume you bought an internet subscription with a 10 Mbps data rate from your ISP (Internet Service Provider), but in a test, you only got 8 Mbps. Why?

This is where the difference between Theoretical and Practical speed reveals itself.

**Throughput**: The amount of data successfully transmitted over a network within a period of time.

In our assumption, the Data rate is 10 Mbps, but the Throughput is 8 Mbps.

**Note #1**: Throughput is often lower than the maximum available data rate and connection capacity due to network conditions and overhead.

**Note #2**: Throughput is measured using the same units as bandwidth and data rate, such as Kbps, Mbps, etc.

##### Why Throughput is lower? (What affects throughput):

- **Network congestion:** Too many devices are using the network.

- **Packet loss:** Some packets never reach their destination and may need retransmission.

- **Protocol overhead:** Headers and control information consume some of the available capacity.

- **Interference:** Wireless signals can be affected by other signals and obstacles (like walls).

#### Latency

**Latency**: The time data takes to travel from source to destination.

Imagine you send a packet to a server and it takes 4 seconds to arrive at the destination. That duration (4 seconds) is the Latency of your connection to the server.

**Note**: Latency is usually measured in milliseconds (ms).

##### Measuring Latency:

**Round trip time (RTT) or Round trip delay (RTD)**: Duration of sending a request and getting a response from the server.

**How it Works?**

Imagine you want to measure latency between your PC in Berlin and a server in Paris. You send a packet and it will pass through many routers to reach the server in Paris. The server will respond to your request and send it back to your PC. The total time is the RTT.

**How to measure it?**

The sending device tracks two values.

- T1: Sending request timestamp

- T2: Receiving response timestamp

The RTT will be calculated using the `RTT = T2 - T1` formula.

**One-Way Delay (OWD)**: Duration of sending a packet from source to destination in one direction.

What's the difference? In RTT, to measure latency, we send a request and get a response, and that time is the RTT. But in OWD, we measure only the time it takes for the packet to travel from the source to the destination.

**How to measure it?**

It seems easy, right? No! Let me explain it.

In RTT, both timestamps are recorded by the client, so measuring the delay isn't a problem. The client uses its own clock to calculate the elapsed time.

But in OWD, T1 (sending timestamp) and T2 (receiving timestamp) are recorded by two different devices. Their clocks might not show exactly the same time.

So how do we fix it? We need to synchronize the clocks of both the client and the server.

This is where **NTP (Network Time Protocol)** comes in. NTP helps synchronize their clocks with a common time reference: **UTC (Coordinated Universal Time)**.

Once their clocks are synchronized, we can calculate the One-Way Delay:

**OWD = T2 − T1**

**Example:**

- T1 (Client sends): `10:00:00.000`

- T2 (Server receives): `10:00:00.020`

**OWD = 10:00:00.020 − 10:00:00.000 = 20 ms**

**Note:** Clock synchronization is not perfect. Small differences between clocks can still introduce measurement errors.

**Ping**: A network utility that tests connectivity and measures RTT using ICMP Echo Requests and Replies. It calculates the time between sending a request and receiving its response.

> TEST IT YOURSELF! If you are on Windows, open CMD (On macOS and Linux: Terminal) and type `ping google.com`. It will test connectivity between your device and Google's server.

#### Jitter

**Jitter**: The variation in packet latency over time. It measures how much the delay between packets changes.

**Example:** If consecutive packets arrive with delays of 20 ms, 25 ms, 50 ms, and 22 ms, the changing delays indicate jitter.

**Note**: Jitter is also measured in milliseconds (ms).

#### Packet Loss

**Packet Loss**: Occurs when packets fail to reach their destination during transmission.

**Example:** If 100 packets are sent but only 95 arrive, the packet loss is 5%.

#### Quiz

Question: A user successfully downloads a 12 GB file in 2 minutes. What is the average throughput of the connection in Mbps?

Answer: The average throughput is 800 Mbps. We cannot determine the connection's bandwidth or instantaneous data rate from the given information.

</details>

## References

[Wikipedia: Data-rate units](https://en.wikipedia.org/wiki/Data-rate_units)

[GeeksforGeeks: Difference between Bandwidth and data rate](https://www.geeksforgeeks.org/computer-networks/difference-between-bandwidth-and-data-rate/)

[TP-Link: Network bandwidth explained](https://www.tp-link.com/ph/blog/1985/network-bandwidth-explained-what-it-is-how-it-works-and-how-much-you-need-in-the-philippines/)

[GeeksforGeeks: Difference between Decimal and Binary number system](https://www.geeksforgeeks.org/maths/decimal-vs-binary/)

[Wikipedia: Binary prefix](https://en.wikipedia.org/wiki/Binary_prefix)

[GeeksforGeeks: Difference between bandwidth and throughput](https://www.geeksforgeeks.org/computer-networks/difference-between-bandwidth-and-throughput/)

[GeeksforGeeks: What is latency](https://www.geeksforgeeks.org/computer-networks/what-is-latency/)

[GeeksforGeeks: What is RTT](https://www.geeksforgeeks.org/computer-networks/what-is-rttround-trip-time/)
