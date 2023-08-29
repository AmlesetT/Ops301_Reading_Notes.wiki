Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 02 (Network Scanning with NMAP)

This topic matters as ports are where data and information starts and ends when being transmitted through the network. It is essential to understand how these operate in order to better secure computer systems and networks.

What is a Port Scanner and How Does It Work?:

(1) What is a port? Describe it with an analogy that would help a family member understand.
> A port is a virtual portal in a computer system that allows access for network connectivity. For specific requests and sends you make within a computer system, it is done through the connection of the virtual port. In layman terms, it is sort of like a permission pass that allows you to enter certain areas of a building.

(2) What does a port scanner send to a port to check the current status?
> A port scanner sends a packet containing network data to a port to check the current status.

(3) When a port scanner sends a request to connect, what are the three possible responses? Describe them.
> When a port scanner sends a request to connect, one possible response is “Open, Accepted” which indicates the computer is responding and asking for instructions on what to do. A second possible response is “Closed, Not Listening” meaning the computer’s port is currently being used elsewhere and thus unable to be used at this time. A third possible response is “Filtered, Dropped, Blocked” which indicates the computer will not attempt to respond.

(4) What is the difference between TCP and UDP?
> TCP and UDP are the 2 types of network ports on a computer, each consisting of 65,536 ports (total: 131,082 ports). Transmission Control Protocol or TCP is the connection-based protocol of the Internet Protocol (IP) suite used for communication on a network. Whereas, User Datagram Protocol or UDP is the connectionless protocol of the IP suite used for communication on a network. UDP tends to be more efficient when using bandwidth. Also, UDP tends to work faster without delay compared to TCP, however UDP does not have an error-checking system in place so accuracy can be problematic when using this protocol, thus TCP is more reliable.

Common Ports:

(1) List and describe the ports used for the following:
> Telnet: The telecommunication network protocol, or Telnet uses TCP port 23 to communicate.

> SSH: Secure Shell or SSH uses TCP port 22 to communicate.

> DNS: Domain Name System or DNS uses UDP port 53 to communicate.

> SMTP: Simple Mail Transfer Protocol uses TCP port 25 to communicate in plaintext as well as TCP port 587 to communicate in encrypted forms of SMTP.

> HTTP: Hypertext Transfer Protocol uses TCP port 80 to communicate.

> HTTPS: Hypertext Transfer Protocol Secure uses TCP port 443 to communicate using encrypted forms of Secure Sockets Layer (SSL).

> RDP: Remote Desktop Protocol uses TCP port 3389 to communicate providing the desktop view that is being shared. 

> Ping: Internet Control Message Protocol or ICMP (ping) is not associated with a Layer 4 Transport TCP or UDP port, but rather falls into a Layer 3 Network protocol. It checks to see whether or not a specific host exists within a network.


Source Title: Network Scanning with NMAP & Common Ports
Source Link: https://www.varonis.com/blog/port-scanning-techniques   &   https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/

## Things I want to know more about
Are there other components (like ICMP/Ping) that exist within a network but do not pertain to a specific TCP or UDP port?