Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 09 (Traffic Mirroring)

This topic is important because monitoring network traffic is crucial to the security and stability for the network to run efficiently without issues.

How to capture network traffic? SPAN vs TAP:

(1) What are the differences between SPAN and TAP?
> "Port mirroring, also known as SPAN or roving analysis, is a method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLAN) of a switch to another port where the analysis device is connected. Port mirroring can be managed locally or remotely." Whereas a network TAP (Terminal Access Point) is a hardware device which can passively capture traffic on a network. It is commonly used to monitor the traffic between two points in the network. If the network between these two points consists of a physical cable, a network TAP may be the best way to capture traffic" (from How to capture network traffic? SPAN vs TAP). SPAN is a lower cost method, remote configuration is possible, can capture intra-switch network traffic, can monitor traffic on several ports simultaneously, and filters out physical errors. TAP is a more expensive method, cannot capture intra-switch network traffic, has no risk of dropped packets, monitors all packets including hardware, and provides full visibility (even congested areas).

(2) What types of network devices can support network traffic mirroring?
> Types of network devices that can support network traffic mirroring may include but are not limited to: APS, routers, firewalls, switches, network taps, network interface cards (NICs), and network packet brokers (NPB).

(3) How can network traffic mirroring be used for network security?
> Network traffic mirroring can be used for network security as they are non-obtrusive, undetectable on the network, and can manage full-duplex and non-shared networks. Furthermore, network traffic mirroring will continue despite the tap discontinuing or even if power is lost.

(4) Are there any legal or ethical considerations when using network traffic mirroring? 
> Yes there are legal and ethical considerations when using methods such as network traffic mirroring. Some may include consent, compliance, privacy, security, transparency, accountability, and data protection among other considerations. 


Source Title: How to capture network traffic? SPAN vs TAP
Source Link: https://accedian.com/blog/capture-network-traffic-span-vs-tap/

## Things I want to know more about
How can you safely and securely implement network traffic mirroring in a large-scale enterprise network to balance security and performance effectively all while ensuring transparency, privacy, consent, and accountability?