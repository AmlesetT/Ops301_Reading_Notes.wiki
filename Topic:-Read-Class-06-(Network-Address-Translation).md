Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 06 (Network Address Translation)

This topic is useful to understand because it highlights some of the potential advantages and/or disadvantages to using a NAT on a network and how this can affect access, or the ability to request/send information or data on a network.

Network Address Translation (NAT):

(1) What is the main purpose for implementing NAT on a network?
> The main purpose for implementing NAT on a network is to utilize many private IPv4 addresses for local hosts on a network under the umbrella of a single public IPv4 address to establish internet connection/use. Additionally, by using a NAT on a network, it adds a layer of privacy by masking port numbers. 

(2) At what layer of the OSI model does NAT happen?
> NAT occurs at layer 3 of the OSI model.

(3) What happens to packets when NAT runs out of addresses in the pool of available IPs?
> When NAT runs out of addresses in the pool of available IPs, 'then the packets are dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent.'

(4) What disadvantage does using NAT pose for routers?
> The disadvantage posed for routers using NAT is that tampering with port numbers can cause problems for the router. Changing the packet headers/IPs creates more issues for the router to configure.


Source Title: Network Address Translation (NAT)
Source Link: https://www.geeksforgeeks.org/network-address-translation-nat/ 

## Things I want to know more about
How often is the NAT enabled on public networks?
How often do hackers exploit this potential vulnerability on a network?