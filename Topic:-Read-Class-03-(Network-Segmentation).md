Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 03 (Network Segmentation)

This topic matters because it highlights the importance of having data segmented out into different areas of a system so it is not easily attainable by hacking or viruses. 

CIDR Block Notation Explained in 2 Minutes:

(1) What is CIDR notation? a CIDR block?
> CIDR notation is a format used to represent CIDR blocks. A CIDR block is a range of IP addresses. 

(2) How many octets are found in an IPv4 address?
> An IPv4 address contains 4 sets or octets of 8-bit decimal numbers.

(3) Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
> Setting binary aside and using the decimal system, the range of numbers found in an octet are 0-255.

(4) What does the final digit after the “/” represent in an IPv4 address?
> The final digit after the "/" symbol represents the number of bits that create the subnet mask. 

(5) How many IP addresses are in the CIDR block 10.0.0.0/24?
> In the CIDR block 10.0.0.0/24, there are 256 - 2 = 254 total valid host IP addresses.


What Is Network Segmentation and Why It Matters?:

(1) In your own words, describe network segmentation.
> Network segmentation is creating different segments along a network to help delegate sensitive data to different areas within a system. Rather than leaving it all in one place behind a firewall, this enables the user to have another layer of protection, which also prevents a hacker/virus from potentially obtaining all the data at once. 

(2) Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
> Prior to reading this article, yes I would have agreed. However, after reading it I disagree. You can never be too safe when trying to protect sensitive data/information. Also, the article points out that the firewall has too many competing tasks (protection vs user interface) so it is a valuable point to use something else like network segmentation to help with the firewall. Also, by using network segmentation you limit the amount of data that a hacker/virus can access at one time; thus limiting widespread cyberattacks. This article also points out that you can increase network performance by using network segmentation since all active users wouldn't be working in the same zones.

(3) What is a screened subnet?
> Screened subnet is a type of network zone that is established to help achieve network segmentation. It essentially consists of subnetworks that are in communication with the user-facing portion of the network. For example, where the 3-way handshakes take place in the system (syn>syn/ack<ack). The goal of this type of network zone is limiting what access the public has to your local network, while also aiming to protect your data. 

(4) Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
> These are all examples of Traditional Physical Security which should be in its own separate network zone. This should not be avoided considering history has shown us physical threats can be more detrimental than digital threats.


Source Title: CIDR Block Notation Explained in 2 Minutes  &  What Is Network Segmentation and Why It Matters?
Source Link: https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15   &   https://www.comptia.org/blog/security-awareness-training-network-segmentation

## Things I want to know more about
Which of the network segmentation is easiest to hack and hardest to hack? My guess would be that users are easiest to hack/most vulnerable, and servers by department would be the hardest to hack/least vulnerable.