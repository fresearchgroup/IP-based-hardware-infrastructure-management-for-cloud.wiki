# **IPMI**
 
Intelligent Platform Management Interface (IPMI) is a series of specifications that provide monitoring (system temperature, fans, power supplies and so forth) and management (booting and shutting down the server) capabilities. It is independent of host system's CPU, firmware and Operating System.
 
### **Components:**
 
Baseband Management Controller (BMC) which is present in servers. It acts as an interface between system management software and the hardware. It monitors and create logs.
Intelligent Platform Management Bus (IPMB) for communication to and between the management controllers.
Intelligent Chassis Management Bus (ICMB): ICMB provides a standardized interface for communication and control between chasses.
 
### **Memory Areas:**
 
System Event Log (SEL) Repository: BMC contains a central, non-volatile System Event Log (SEL). It must need to be periodically checked and deleted because of limited memory.
Field Replaceable Unit (FRU) Information: Contains information like serial number, port number, models and inventory number.
 
### **Communication Interface:**
 
System interfaces (local access): Interface between system software to BMC.
Keyboard controller style
System Management Interface Chip
Block Transfer
SMBus system interface 
LAN Interface: Defines how IPMI message is transmitted to and from BMC in Remote Management Control Protocol (RMCP), UDP datagram.
 
 

## **SNMP**

### **What is SNMP?**

Simple Network Management Protocol (SNMP) is an Internet standard protocol for managing devices remotely and locally on IP network like routers, switch, servers, workstation etc. It is an application level protocol designed for application layer.

SNMP Versions

Two major versions:
1. SNMPv1 is a recommended standard
2. SNMPv2:
    2.1 SNMP v2c - SNMPv2 with user-based security
    2.2 SNMP v2*- SNMPv2 with user-based security and additional features
    2.3 SNMP v2c- SNMPv2 without security
3. SNMPv3: Started from SNMPv1 addressing security

### **How SNMP works?**

SNMP Architecture: Manager and Agent 
1. A manager checks an agent by requesting information that reflects the behavior of the agent.
2. A manager forces an agent to perform a task by resetting values in the agent database.
3. An agent contributes to management process by warning the manager of an unusual situation through traps.
 The SNMP agent receives requests on UDP port 161. The manager may send requests from any available source port to port 161 in the agent. The agent response will be sent back to the source port on the manager. The manager receives notifications (Traps and Inform Requests) on port 162. The agent may generate notifications from any available port. 

### **SNMP Components**

Management information base (MIB):  SNMP protocol provides information about devices and that variables information is provided by management information base (MIB). It is collection of objects and their types in hierarchical tree format.
Structure of management information (SMI): SMI defines rule for naming objects, defining object types and showing how to encode objects and data.


 
 
# **SMTP**
      ### **What is SMTP?**
Simple Mail Transfer Protocol is a protocol that allows to send email from email client to mail server. SMTP uses domain name in an email address to locate the recipient's email server where the email remains until the recipients receive it. It is a part of TCP/IP protocol suite. It defines the message transfer agent (MTA) and message format. Originally SMTP sends only text but MIME and other encoding enable executable program and multimedia file to attach to transported email. SMTP uses TCP port 25
Operation
When an SMTP client has a message to transmit, it establishes a two- way transmission channel to an SMTP server. The responsibility of an SMTP client is to transfer mail messages to one or more SMTP servers.
Once the transmission channel is established and initial handshaking completed, the SMTP client normally initiates a mail transaction. Such a transaction consists of a series of commands to specify the originator and destination of the mail and transmission of the message content (including any headers or other structure) itself.
The server responds to each command with a reply; replies may indicate that the command was accepted, that additional commands are expected, or that a temporary or permanent error condition exists. 
Once a given mail message has been transmitted, the client may either request that the connection be shut down or may initiate other mail transactions.
Problems
SMTP does not require authentication. This allows anyone on internet to send email to anyone else or even large number of people. Because of this junk mails or spam mails are possible.
If the client and server have different timeout then one of them may give up while other is still busy, unexpectedly terminate the connection.
Older implementation cannot handle messages exceeding 64KB.
 
 
 
 
 
 
## **Distributed System**
 
### **What is distributed system?**
 
A distributed system is a collection of autonomous computers linked by a computer network that appear to the user of system as a single computer.
 
### **Challenges of distributed system:**
 
Security is a big challenge in distributed environment.
Fault tolerance is tough when distributed model is built based on unreliable components
Coordination and resource sharing can be difficult if proper protocols are not in place.
Process knowledge should be put in place for the administrators and users of the distributed model.
 
### **Distributed Monitoring Solutions for  Nagios**
The goal of distributed monitoring is to allow your Nagios environment to monitor a large infrastructure. No single solution is the “right” solution for every environment. The method you choose to implement should be based on your end-goals, as well as the time and effort required to deploy and maintain the chosen solution.
 
### **Various distributed monitoring models**
Mod-Gearman:
Mod-Gearman approaches the problem of scalability and complexity of distributed Nagios setups with a master/worker configuration, where one Nagios server hands out jobs to worker nodes. These worker nodes have the Nagios plugins installed, but do not have any configuration of their own, and no checks actually “assigned” to them. This relieves the administrator of the problem of having to maintain configurations on multiple machines and losing service checks if a worker node goes down. Performance graphing and other I/O intensive tasks are handled on the central server, which may limit scalability.
 
Nagios Fusion:
Fusion allows you to scale your monitoring environment by deploying additional Nagios Core servers to monitor additional hosts, services, and applications. Each Core server monitors a portion of the entire infrastructure, and Fusion provides a central dashboard that allows you to quickly see the status of everything from a single page.
