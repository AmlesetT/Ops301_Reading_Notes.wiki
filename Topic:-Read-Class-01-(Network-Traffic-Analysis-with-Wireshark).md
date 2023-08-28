Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 01 (Network Traffic Analysis with Wireshark)

This topic matters as it relates to what we are studying in this entire Ops course. Furthermore, it highlights the importance of network traffics and simply how the internet works. By understanding how the internet operates, it enables us to create better solutions to protect valuable data and information being transmitted on the internet.

Layers of OSI Model:

(1) What does “OSI” stand for?
> OSI stands for Open System Interconnection Model, which was developed in 1984.

(2) List the 7 layers of the OSI model and what each one is responsible for.
> The 7 layers of the OSI Model consist of: The Physical Layer (first or bottom layer) which is responsible for the physical connection between computers/devices that are communicating with each other. The Data Link Layer (second layer) is responsible for the data being transmitted from node to node. The Network Layer (third layer) is responsible for the data transmission from one computer/device to a different computer/device on a separate network. The Transport Layer (fourth layer) is responsible for data being transported from the lower Network Layer to the higher Application Layer. The Session Layer (fifth layer) is responsible for establishing and maintaining connections, sessions, authentication, as well as security. The Presentation Layer (Translation Layer or sixth layer) is responsible for collecting data from the Application Layer and formatted here to ensure it is in correct format before being transmitted on the network. The Application Layer (seventh or top layer) is responsible for the data becoming available to the client while establishing network synchronization.

(3) Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
> The hardware layers consist of the Physical (1st), Data Link (2nd), and Network (3rd) Layers. This indicates the layers that have duties pertaining to the hardware components of the computer system. Whereas the software layers have duties pertaining to the virtual software components of the computer system. The software layers consist of the Session (5th), Presentation (6th), and Application (7th) Layers. The Transport (4th) layer is in the middle and considered the "Heart of the OSI."

(4) How can the OSI model be used in troubleshooting?
>The OSI model can be used in troubleshooting to better understand where the issue is occurring as well as how to fix the issue.

What Is Wireshark and How Is It Used?:

(1) What is Wireshark?
> Wireshark is a network protocol analyzer, in other words it is an application that collects packets of data within a network connection from one computer/device in order to transmit it to another computer/device or onto the internet.

(2) What is a packet?
> A packet is used to describe a specific group of data in a network. It is essentially a smaller piece of data cut from a larger piece of data or message.

(3) What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
> Wireshark accomplishes 3 high-level tasks including: capturing packets of data, filtering through data, and visualizing data on the network. These could be used for nefarious purposes as data on the internet can be hacked. It can be used for benevolent purposes like sending data from your work computer to your home computer or vice versa. 


Source Title: Layers of OSI Model & What Is Wireshark and How Is It Used?
Source Link: https://www.geeksforgeeks.org/layers-of-osi-model/  &   https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it 

## Things I want to know more about
Does data compression only occur in the Presentation Layer, because it seems like each layer is essentially compressing different types of data formats prior to receiving or sending from one layer to another.