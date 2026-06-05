# WINDOWS-BRUTEFORCE-DETECTION-AND-LOG-ANALYSIS-LAB

In this lab, I simulated reconnaissance and brute-force activities against a Microsoft Windows Server 2019 environment using the terminal of a Kali Linux workstation and investigated security logs through the Event Viewer of the server.

# Objectives

- Understand reconnaissance techniques
- Identify exposed services
- Simulate authentication attacks
- Monitor Windows security logs
- Investigate brute-force indicators

# Lab Environment

In this lab, I used Microsoft Windows Server 2019, Microsoft Windows 10, and Kali Linux virtual machines hosted on VMware Workstation to simulate reconnaissance and brute-force attacks in a controlled environment and investigate related security events through Windows Event Viewer.

# Reconnaissance and Enumeration

I began the reconnaissance process by verifying connectivity between the Kali Linux workstation and the Windows Server 2019 machine using the `ping` command to confirm communication between both systems.

![Ping Test](screenshots/pinging_windows_server.png)

*Figure 1.1: Successful communication between Kali Linux and the Windows Server.*

After confirming connectivity, I used Nmap to identify exposed services running on the Windows Server environment. I first scanned specifically for Remote Desktop Protocol (RDP) and Server Message Block (SMB) services using:

```bash
nmap -p 3389,445 <server_ip_address>
```

The scan revealed that port **445 (SMB)** was open on the target server.

![Port Scan](screenshots/using_nmap_to_check_open_ports.png)

*Figure 1.2: Nmap scan identifying exposed ports on the Windows Server.*

To gather additional information about exposed services and operating system details, I performed SYN scanning, service version detection, and operating system detection using:

```bash
nmap -sS -sV -O <server_ip_address>
```

This provided additional information about running services and the target operating system.

![System Information Scan](screenshots/using_nmap_to_view_system_info.png)

*Figure 1.3: Nmap service version and operating system detection.*

I also used Wireshark to observe reconnaissance-related traffic generated during the scanning process.

![TCP SYN Traffic](screenshots/handshake.png)

*Figure 1.4: Wireshark capture showing SYN packets generated during reconnaissance and connection attempts.*

# SMB Authentication Testing

After identifying port **445 (SMB)** as active, I attempted to authenticate to the SMB service using incorrect credentials to verify accessibility and simulate unauthorized login attempts.

The failed login attempt was investigated through the **Windows Event Viewer**, where authentication activity originating from the Kali Linux workstation was successfully identified.

![Audit Failure Logs](screenshots/audit_failure_logs.png)

*Figure 2.1: Failed authentication attempts observed through Windows Event Viewer.*

![Audit Log Details](screenshots/details_of_audit_log.png)

*Figure 2.2: Detailed Windows security log showing authentication information including IP address, workstation name, and logon details.*

# Brute Force Attack Simulation

After confirming SMB accessibility, I simulated a brute-force authentication attack against the Windows Server environment using **Hydra** from the Kali Linux workstation.

The attack was performed using a controlled wordlist containing **10 passwords** in an isolated lab environment for learning and monitoring purposes.

The objective was to simulate repeated SMB authentication attempts and investigate whether related security events would be generated in Windows Event Viewer.

![Hydra Attack](screenshots/using_hydra.png)

*Figure 3.1: Controlled brute-force attack simulation against SMB using Hydra.*

# Windows Event Log Investigation

To investigate suspicious authentication activity, I monitored Windows security events through the **Event Viewer** on the Windows Server.

The failed SMB login attempts performed manually before the brute-force simulation were successfully logged and traced back to the Kali Linux machine.

I also used Wireshark to capture SMB-related network traffic and observe communication patterns during authentication attempts.

![SMB Traffic Monitoring](screenshots/packet_filtering_using_445.png)

*Figure 4.1: Wireshark traffic filtering focused on SMB communication over port 445.*

![Filtered Traffic](screenshots/packet_filtering_using_ports_443_80_53_22.png)

*Figure 4.2: Packet filtering based on common network service ports for traffic observation.*

![TCP Reset Traffic](screenshots/reset.png)

*Figure 4.3: Wireshark capture showing TCP reset packets during authentication and connection attempts.*

However, after executing the Hydra brute-force attack, expected failed authentication logs were not consistently observed in the Windows Event Viewer. This suggested the need for further investigation into Windows audit policies, SMB logging behavior, or Hydra authentication handling.

# Findings and Challenges

### Findings

- Successful network communication was established between Kali Linux and the Windows Server environment.
- Nmap reconnaissance identified **port 445 (SMB)** as an exposed service.
- Service version detection and operating system fingerprinting were successfully performed.
- SMB authentication attempts using invalid credentials generated observable Windows security logs.
- Wireshark successfully captured network traffic related to SMB communication.
- Hydra successfully simulated a controlled brute-force attack against the SMB service.

### Challenges

- Failed authentication logs generated during the Hydra brute-force attack were not consistently visible in Windows Event Viewer.
- Additional investigation is required to determine whether logging policies, SMB behavior, or Hydra authentication methods affected event generation.
  
# Skills Demonstrated

Through this lab, I demonstrated the following technical skills:

- Network Reconnaissance using Nmap
  
- Service Enumeration
  
- SMB Authentication Testing
  
- Windows Event Log Analysis
  
- Security Log Investigation
  
- Wireshark Network Traffic Analysis
  
- Brute Force Attack Simulation in a Controlled Lab Environment
