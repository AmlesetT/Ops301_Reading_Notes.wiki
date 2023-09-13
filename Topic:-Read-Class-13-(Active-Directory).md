Welcome to the Ops301_Reading_Notes wiki!

Topic: Read Class 13 (Active Directory)

This topic is important for organizations and businesses that need a centralized user to control and manage functions across an entire domain on a network.

What is Active Directory?:

(1) What exactly is “Active Directory” and are the key services it provides?
> The article states that "Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks." Furthermore, Active Directory consists of many various directory functions in addition to a schema, a query and index mechanism, a global catalog, and a replication service.

(2) What are the differences between a domain, forest, and tree in Active Directory?
> 'Active Directory stores information within a network based on a hierarchy of data. Specifically, a domain is the collection of objects (such as users, devices, etc.) that are within the same Active Directory database (such as globexpower.com). The domain is within a tree, which is a collection of one or more domains that share a common DNS root name (such as corp.globexpower.com and sales.globexpower.com). The tree is within a forest, which is a collection of one or more trees that utilize a common schema, global catalog, and directory configuration but do not share the same DNS root name' (What is Active Directory?).

(3) How can objects (e.g. users, devices) within a domain be grouped?
> Objects (e.g. users, devices) within a domain can be grouped what are called organizational units (OUs) which are established to help organize and simplify administration and policy management by enabling (or disabling) certain permissions or access to certain OUs. 

(4) Explain the benefits of Active Directory, as you would to a family member.
> Active Directory enables a single network administrator control and management over multiple users/systems all from a single place. It helps simplify and organize processes, limits security risks, improves scalability, and can even help mitigate data loss. 


Source Title: What is Active Directory?
Source Link: https://www.cyberark.com/what-is/active-directory/ 

## Things I want to know more about
Can the active directory be overridden by another user other than the network administrator? (Is this a function that could potentially be hacked?)