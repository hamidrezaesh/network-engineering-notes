# Understanding Network Data Units

Before understanding how data travels through a network, we need to understand a few basic concepts.

## Packet

**Packet:** A packet is a unit of data sent across a network. It contains an IP header and a payload, which carries data from another protocol, usually TCP or UDP.

### Packet Header

**Packet Header:** Contains metadata (information about the packet) that helps network devices deliver and handle it correctly.

Some important fields include:

- **Source IP:** The IP address of the sender.

- **Destination IP:** The IP address of the receiver.

- **Protocol:** Indicates which protocol is carried inside the packet (e.g., TCP or UDP).

- **TTL (Time To Live):** An IPv4 header field that limits how many router hops a packet can travel before being discarded. Its IPv6 equivalent is called **Hop Limit**.

  > We will talk about IPv4 and IPv6 in future chapters.

**Example:** A packet starts with TTL = 5. After passing through 2 routers, its TTL becomes 3. If it reaches 0, it is discarded.

## Segment

**Segment:** A segment is a unit of data created by TCP. It contains a TCP header and application data, and is used to transfer data between applications.

The TCP header includes information such as:

- **Source Port:** Identifies the sending application or service.

- **Destination Port:** Identifies the destination application or service.

- **Sequence Number:** Helps the receiver put received data back in the correct order.

- **Acknowledgment Number:** Indicates which data the receiver has successfully received and what it expects next.

- **etc.**

**Note:** TCP uses segments, while UDP uses datagrams.

## Packet Switching

**Packet Switching:** A method of transmitting data by dividing it into smaller units called packets.

Each packet is forwarded through network devices using the destination IP address. Packets can travel through different paths to reach their destination.

Network devices use a technique called **Store-and-Forward**: they receive a packet, process it, and then forward it to the next device.

Unlike circuit switching, packet switching doesn't require a dedicated communication path or reserved resources between the sender and receiver.

At the destination, the received data can be put back into the correct order using transport protocols such as TCP.

### **Types of Packet Switching**

**1. Connectionless Packet Switching (Datagram):**  
Packets are sent independently without establishing a connection first. Each packet can take a different route to reach its destination.

Example: IP (Internet Protocol).

![](https://media.geeksforgeeks.org/wp-content/uploads/20250528153925716757/datagram_packet_switching.webp)

**2. Connection-Oriented Packet Switching (Virtual Circuit):**  
A logical path is established before data transmission. Packets generally follow the same predetermined path.

Example: Virtual circuit networks.

![](https://media.geeksforgeeks.org/wp-content/uploads/20250528151713986113/data_transfer_phase.webp)

**Main difference:** Connectionless doesn't establish a path beforehand, while connection-oriented does.

## **Main Types of Network Delays**

- **Transmission Delay:** Time needed to put all packet bits onto the link.

- **Propagation Delay:** Time needed for the signal to travel across the link.

- **Queueing Delay:** Time a packet waits in a network device's queue.

- **Processing Delay:** Time a network device takes to examine and process a packet.

- **End-to-End Delay:** Total time a packet takes to travel from source to destination.

## Frame:

**Frame**: A frame is a unit of data used to transfer information across a local network link. It carries a packet as its payload and contains a header and usually a trailer.

![](https://media.geeksforgeeks.org/wp-content/uploads/20250918110802855624/1.webp)

### Frame Header

The frame header contains information needed to deliver the frame across the current network link.

- **Destination MAC Address:** Identifies the next device receiving the frame.

- **Source MAC Address:** Identifies the device sending the frame.

- **Type/Length:** Identifies the payload protocol or specifies its length, depending on the Ethernet format.

### Types of Framing:

**Fixed-Size**: Every frame has a predefined length. And the receiver knows when one frame ends and start a new frame.

**Variable-Size**: Each frame can have a different length. The receiver needs a way to determine when frames end. The methods are:

- **Length Field**: In each frame header the size of the frame is specified. And the receiver uses that value to determine where each frame ends.

  > Whats the difference between Fixed-size and Length-Field? In Fixed-Size all frames use same length. Its global in that local network. But in Length-Field each packet has a different length. it means maybe one frame in a LAN have a different length as other frame.

- **End Delimiter**: A Special pattern or character determines the end of each frame.

- - **Character/Byte Stuffing**: Use a special character as the end of frame. Example: $

  - **Bit Stuffing**: Use a spcial pattern. Example: five 1s and two 0s.



#### Trailer and Footer in Frames.

**Trailer:** The final part of a frame, often containing error-detection information.

**Footer:** A general term for information placed at the end of data. It's not the standard term used for Ethernet frames.



Feel you dont understand these topics? read below example to understand it entirely.

### Example:

Imagine we have 3 LANs. Our PC (Computer A) is LAN 1, we call it computer A-1. we want to send a 10gb file to computer C-1 (Computer 1 in LAN 3). This is how it goes:

1. Spliting it up into segments: we cant send 10gb data instantly. so we split it into 10 parts of 1gb file. each one will wrap into a cover with header of its order. For example the first part will tag as #1, the second one #2 and so on. The whole box is called *Segment*, the numbers are *TCP Headers* and the actual data is *Payload*.

2. Wrapping each segment into a packet: We know the order, but we dont know to send where. This is where we wrap each segment into cover with information about source and destination and data.The whole box is called *Packet* and the Information is called *IP Header* and the actual data is called *Payload.*

3. Wrap each packet into a frame and send it to the router-1 (router of LAN 1): The packets will cover into a box with information such as source MAC address (computer A-1) and destination device (router-1) and actual data. The whole box is called *Frame*, the information is *Frame Header* and the data is called *Payload*

   > Note: Payloads are different. For example payload of segment is the data. but payload of a packet is a segment and payload of a frame is a packet.

4. Unwrapping, checking and rewarp it with new info: When frame from computer A-1 arrived, the frame will unwarpped and checked by router (It will check IP header and more), then it will rewarp again with new information (like destination: router-2) and send it to the router-2

5. This process will repeat until it reaches router-3

6. router-3 will unwarp the frame, read the IP header, send it to computer C-1, The Computer will unwarp it to segments and reassemble it by the order.

## Refrences

[Cloudflare: what is a packet](https://www.cloudflare.com/en-gb/learning/network-layer/what-is-a-packet/)

[MDN: Packet](https://developer.mozilla.org/en-US/docs/Glossary/Packet)

[Geeksforgeeks: packet switching and delays in computer networking](https://www.geeksforgeeks.org/computer-networks/packet-switching-and-delays-in-computer-network/)

[Geeksforgeeks: framing in data link layer](https://www.geeksforgeeks.org/computer-networks/framing-in-data-link-layer/)


