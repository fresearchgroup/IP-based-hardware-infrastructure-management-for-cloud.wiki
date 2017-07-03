**# SNMP**

**## What is SNMP?**
Simple Network Management Protocol (SNMP) is an Internet standard protocol for managing devices remotely and locally on IP network like routers, switch, servers, workstation etc.
It is an application level protocol designed for application layer.

**## SNMP Versions**
Two major versions:
1. SNMPv1 is a recommended standard
2. SNMPv2:
	2.1 SNMPv2u - SNMPv2 with user-based security
	2.2 SNMPv2*- SNMPv2 with user-based security and additional features
	2.3 SNMPv2c- SNMPv2 without security
3. SNMPv3: Started from SNMPv1 addressing security

**## How SNMP works?**
SNMP Architecture:
Manager and Agent 
1. A manager checks an agent by requesting information that reflects the behavior of the agent
2. A manager forces an agent to perform a task by resetting values in the agent database.
3. An agent contributes to management process by warning the manager of an unusual situation through traps
 
Agent will receives request on UDP port no. 161 and manager will send request on UDP port no.
Manager receives notifications from agent on port no. 162 that called trap event.

**## SNMP Components**
Management information base (MIB):  SNMP protocol provide information about devices and that variables information is provided by management information base(MIB). It is collection of objects and their types in hierarchical tree format.
Structure of management information (SMI): SMI defines rule for naming objects, defining object types and showing how to encode objects and data.