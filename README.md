#  Task 4: Setup and Use a Firewall on Windows

### Cyber Security Internship | Firewall Configuration & Network Traffic Filtering

![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Security](https://img.shields.io/badge/Domain-Cyber%20Security-red)
![Firewall](https://img.shields.io/badge/Tool-Windows%20Defender%20Firewall-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

##  Project Overview

This project demonstrates the configuration and testing of Windows Firewall rules to improve system security by controlling incoming network traffic.

The practical implementation focuses on creating an inbound firewall rule to block TCP traffic on port 23, commonly associated with the insecure Telnet protocol.

The project also demonstrates firewall rule management, connectivity testing and removal of a temporary test rule.

##  Objectives

- Understand the fundamentals of firewall technology.
- Explore inbound and outbound firewall rules.
- Configure a firewall rule to block a specific network port.
- Test network connectivity using Windows PowerShell.
- Understand how firewalls help prevent unauthorized network access.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Windows Defender Firewall | Firewall configuration |
| Windows PowerShell | Network connectivity testing |
| TCP/IP | Network communication protocol |
| GitHub | Project documentation and submission |

## ⚙️ Practical Implementation

### Step 1: Open Windows Firewall
Opened Windows Defender Firewall with Advanced Security to access firewall management settings.

### Step 2: Inspect Existing Rules
Reviewed the existing inbound firewall rules to understand how Windows manages network traffic.

### Step 3: Create a Blocking Rule
Created a new inbound firewall rule with the following configuration:

- Rule Name: Block Telnet Port 23
- Direction: Inbound
- Protocol: TCP
- Local Port: 23
- Action: Block the connection

### Step 4: Test Network Connectivity

Executed the following PowerShell command:

```powershell
Test-NetConnection localhost -Port 23
```

**Observed Result:**

```text
PingSucceeded    : True
TcpTestSucceeded : False
```

The TCP connection attempt failed. This result confirms that no TCP connection was established, although it does not independently prove that the firewall caused the failure.

## Step 5: Remove the Temporary Rule

Removed the test firewall rule after completing the practical exercise to restore the previous firewall configuration.

## Project Screenshots
The following screenshots provide evidence of the practical implementation:
Screenshot | Description
| 01-firewall-opened.png | Windows Firewall interface |
| 02-existing-rules.png | Existing inbound firewall rules |
| 03-block-port-23.png | TCP port 23 blocking rule |
| 04-firewall-test.png | PowerShell connectivity test |
| 05-rule-removed.png | Firewall rule removal |

## Key Concepts Learned

- Firewall configuration and management
- Inbound and outbound traffic filtering
- TCP ports and network communication
- Telnet security risks
- Windows PowerShell networking commands
- Basic network security practices

##What Is a Firewall?

A firewall is a network security mechanism that monitors and controls incoming and outgoing network traffic according to predefined security rules.

It helps protect computers and networks from unauthorized connections and unwanted traffic.

## Conclusion

Successfully performed a practical Windows Firewall configuration exercise by creating an inbound rule to block TCP traffic on port 23 and testing connectivity using PowerShell.

This exercise provided practical exposure to firewall management, network traffic filtering and basic cybersecurity principles.

## Internship Project Information

**Project:** Cyber Security Internship – Task 4  
**Topic:** Setup and Use a Firewall on Windows/Linux  
**Platform:** Windows  
**Primary Tool:** Windows Defender Firewall  
**Testing Tool:** Windows PowerShell
