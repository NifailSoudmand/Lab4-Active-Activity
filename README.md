## **1. Introduction**

This lab involved active footprinting, reconnaissance, and vulnerability testing against  Damn Vulnerable Web Application (DVWA) using Kali Linux. Many techniques had been used for this lab work, including host discovery, port scanning, service and version detection, HTTP header enumeration, web technology fingerprinting and directory enumeration. To find the open ports, running services and network connectivity tools were used, such as Ping, Nmap, cURL, Gobuster and others. Vulnerability testing was performed with DVWA, such as SQL Injection and OS Command Injection.
___

## **2. Lab Environment**

Target Machine
<img width="940" height="220" alt="image" src="https://github.com/user-attachments/assets/0dfede09-df71-4c16-b278-8d4b051b8c17" />

Attacker Machine
<img width="941" height="165" alt="image" src="https://github.com/user-attachments/assets/04b16315-7abe-4422-9d5e-d3e08ab4cec2" />
___

## **3. Active Footprinting**<br>
### *3.1 Ping*
<img width="917" height="192" alt="image" src="https://github.com/user-attachments/assets/3d87cafd-b892-4a2c-ac35-a54659af58bf" />
Command used: **ping -c 4 192.168.56.1**<br>
To start, I used the 'ping' command to just verify if there is an established connection between the attacker and the target machine. The 'ping' would send a request to the target and see if it responds back.

### *3.2 Nmap*
<img width="885" height="190" alt="image" src="https://github.com/user-attachments/assets/d942bed9-5200-4c56-b86a-dd1e2fadf584" />
Command used: **nmap -p 80,443 192.168.56.1**<br>
Next I used the 'nmap' command because I wanted to identify any open ports in the system and see if there are any available services. The scan had identified 2 open ports:<br>
*Port 80 - HTTP* <br>
*Port 443 - HTTPS*

This shows that the target has accessible web services on the network.

## ***Your Working Heading***

**Port 80 - HTTP**
**Port 443 - HTTPS**
