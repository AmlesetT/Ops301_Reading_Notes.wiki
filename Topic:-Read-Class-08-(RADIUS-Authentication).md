Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 08 (RADIUS Authentication)

This topic matters because it is the basis of privacy, security, and safety in terms of protecting data/information on a computer system, network, or internet-based application. 

Computer Network - AAA (Authentication, Authorization and Accounting):

(1) Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
> AAA (Authentication, Authorization, Accounting) management is a framework used to ensure authentication (verifying the identity of the user: who are you), authorization (what things does the user have access to: what are you allowed to do), and accounting (auditing and logging of access/users on the computer system: what did you do) in regards to computer control, access, permissions, and overall security. In other terms, authentication is your ID card to enter a building, to which only certain floors or elevators are authorized areas for you to access, all while your steps are being accounted for by cameras in the building. 

(2) What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
> According to the article, "if the ACS server fails to authenticate a user during AAA implementation then the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA."

(3) What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
> The role of the NAS (Network Access Server) in the AAA implementation using an ACS server is to send the authentication requests to the ACS server. The server then takes that decision to enable or deny the user access to the network resource given the user-provided credentials.

<img width="571" alt="Screen Shot 2023-09-11 at 12 24 31 AM" src="https://github.com/AmlesetT/Ops301_Reading_Notes/assets/139098353/e1d7e301-8cf3-4d1b-a53b-7603e589c0fd">

[Above NAS diagram is from: https://www.certificationkits.com/cisco-certification/ccna-security-certification-topics/ccna-security-aaa-on-cisco-routers/ccna-security-aaa-overview/]

RADIUS Concepts:

(1) What are the benefits of using RADIUS for authentication and authorization?
> RADIUS configuration ensures that under certain permissions you are only allowed certain access (authorization), of which can only be accessed after using verified credentials (authentication). These are all logged and audited in the computer’s system logs (for accounting).

(2) What is RADIUS and what does it stand for?
> "RADIUS stands for Remote Authentication Dial-In User Service. It's a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service" (from RADIUS Concepts).

(3) Research: What encryption algorithms does RADIUS use?
> Per ChatGPT, RADIUS does not specifically use a particular encryption algorithm. However, it does rely on other protocols and mechanisms for securing data such as: Transport Layer Security (TLS), Message Digest Algorithm (MD5) and Secure Hash Algorithm (SHA), CHAP (Challenge-Handshake Authentication Protocol), PAP (Password Authentication Protocol), and EAP (Extensible Authentication Protocol).


Source Title: Computer Network - AAA (Authentication, Authorization and Accounting)  &  RADIUS Concepts
Source Link: https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/   &   https://archive.ph/27Y19

## Things I want to know more about
What are the differences between RADIUS and VPN? 
Which of the two is more secure and/or easily hackable?