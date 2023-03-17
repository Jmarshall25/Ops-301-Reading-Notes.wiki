# Network Address Translation


1. What is the main purpose for implementing NAT on a network?

To allow multiple devices to access the Internet through a single public address

2. At what layer of the OSI model does NAT happen?

Layer 3 

3. What happens to packets when NAT runs out of addresses in the pool of available IPs?

The packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

4. What disadvantage does using NAT pose for routers?

The router has to tamper with port numbers
