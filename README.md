## Issue 1
**Log Entries:**
'''plaintext
2023-02-17 09:33:54 192.168.1.24 216.58.194.206 TCP 443 Allow 752489
'''
**Description of log entries:** Unusually large HTTPS data transfer to an external Google IP.
**Reason for concern:** The byte count is much larger than most other HTTPS connections so it is an outlier.
**Potential Impact:** If malicious, this could show data exfiltration of sensitive information to an external service.
**Possible explanations:** It could be a cloud backup, software update, legitament large upload or download, or an unauthorized data transfer.

## Issue 2
**Log Entries:**
'''plaintext
2023-02-17 09:33:57 192.168.1.33 116.132.235.228 ICMP 0 Allow 98
'''
**Description of log entries:** ICMP traffic from internal hosts to external internet IPs. 
**Reason for concern:** ICMP is often restricted and can be abused.
**Potential Impact:** Allows for external mapping of internal hosts or covert signaling.
**Possible explanations:** Monitoring tools, troubleshooting activity, or reconnaissance.

## Issue 3
**Log Entries:**
'''plaintext
2023-02-17 09:34:01 192.168.1.211 62.128.197.131 UDP 51820 Allow 1440
'''
**Description of log entries:** Outbound UDP traffic on port 51820.
**Reason for concern:** This port is commonly used for WireGuard VPNs and can bypass security monitoring.
**Potential Impact:** Data exfiltration, concealed traffic, or access to unauthorized networks.
**Possible explanations:** Authorized VPN usage, shadow IT, or attacker-controlled tunnel.

## Issue 4
**Log Entries:**
'''plaintext
2023-02-17 09:34:14 192.168.1.49 216.109.119.63 TCP 25 Allow 7421 
'''
**Description of log entries:** Direct outbound SMTP traffic on port 25. 
**Reason for concern:** Internal endpoints shouldn't send mail directly to the internet.
**Potential Impact:** Data exfiltration or spam distribution.
**Possible explanations:** Legacy system, misconfigured mail client or malware.

## Issue 5
**Log Entries:**
'''plaintext
2023-02-17 09:34:09 127.0.0.1 127.0.0.1 TCP 3000 Allow 57289
'''
**Description of log entries:** Localhost traffic communicating over a non-standard application port.
**Reason for concern:** Port 3000 is commonly used for development servers and may indicate unsanctioned services.
**Potential Impact:** Increased attack surface or exposure if misconfigured.
**Possible explanations:** Local development enviornment, testing tools, or rogue process.

## Issue 6
**Log Entries:**
'''plaintext
2023-02-17 09:34:20 192.168.1.201 96.8.173.100 TCP 22 Allow 7326
'''
**Description of log entries:** Outbound SSH connection to an external IP address. 
**Reason for concern:** SSH access to the internet should be controlled tightly.
**Potential Impact:** Attacker persistence or unauthorized remote access.
**Possible explanations:** Legitament admin access or compromised host.

## Issue 7
**Log Entries:**
'''plaintext
2023-02-17 09:34:50 fdf8:f53b:82e4::53 fdf8:f53b:82e4:0:1652:14ff:fe0b:b71c TCP 22 Deny 0
'''
**Description of log entries:** Denied SSH traffic over IPv6.
**Reason for concern:** IPv6 traffic is inconsistently filtered and monitored less.
**Potential Impact:** Security control bypass if IPv6 is exploited.
**Possible explanations:** Proper firewall enforcement or attempted unauthorized access.

## Issue 8
**Log Entries:**
'''plaintext
2023-02-17 09:35:36 192.168.1.163 13.107.246.57 TCP 443 Allow 73240
'''
**Description of log entries:** Large outbound HTTPS transfer to a Microsoft-owned IP. 
**Reason for concern:** Much larger than nearby traffic.
**Potential Impact:** Misuse of trusted services or potentially a bulk data transfer.
**Possible explanations:** Cloud sync, software updates or data exfiltration.

## Issue 9
**Log Entries:**
'''plaintext
2023-02-17 09:36:23 192.168.1.229 239.255.255.250 UDP 1900 Allow 459
'''
**Description of log entries:** SSDP traffic sent to a multicast address. 
**Reason for concern:** SSDP is commonly abused in amplification attacks.
**Potential Impact:** Reflection abuse or network reconnaissance.
**Possible explanations:** Legitament device discovery or misconfigured services.

## Issue 10
**Log Entries:**
'''plaintext
2023-02-17 09:39:03 192.168.1.19 40.94.31.197 TCP 1433 Allow 37419
'''
**Description of log entries:** Direct outbound Microsoft SQL Server traffic over port 1433. 
**Reason for concern:** Database traffic shouldn't leave internal networks.
**Potential Impact:** Data exposure or remote database access.
**Possible explanations:** Cloud database usage or misconfiguration.

