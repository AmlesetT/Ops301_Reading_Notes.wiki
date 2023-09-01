Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 04 (Routing)

This topic matters because networking is important to computer systems. Moreover, the increasing popularity of hardware virtualization leads to the necessity for understanding and learning how virtual machines operate and how these can be used to help networks and computer systems run more efficiently.

VirtualBox Network Settings Guide:

(1) Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
> The network mode in VirtualBox that can be used to emulate unplugging the Ethernet cable from the network is 'Not Attached.'

(2) Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
> The network mode that would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network is 'Bridged Adapter.'

(3) What are the three options of promiscuous mode and what does each do?
> The 3 options of promiscuous mode are:

> a. Deny - 'This is the default option which indicates that any traffic that is not meant for the virtual network adapter on the VM is hidden from the VM.'

> b. Allow VMs - 'This option indicates that all traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.'

> c. Allow All - 'This option indicates that there are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.'

(4) What is Port Forwarding?
> Port forwarding enables a user/computer on a private network is able to access/connect with other public or private computers/networks via the internet.


Source Title: VirtualBox Network Settings Guide 
Source Link: https://www.nakivo.com/blog/virtualbox-network-setting-guide/ 

## Things I want to know more about
Which network type is safest against hacking and which network is most prone to hacking?