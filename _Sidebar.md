TASK 4 : NMAP 

Nmap (Network Mapper) is a powerful tool used for network discovery and security auditing. The -O and -A options are used for operating system detection and advanced scanning, respectively. Here’s a step-by-step guide on how to use these options effectively:
Step-by-Step Guide for Nmap -O (Operating System Detection)
Step 1: Install Nmap
Download Nmap:
Visit the Nmap download page and download the installer for your operating system (Windows, macOS, Linux).
Install Nmap:
Run the installer and follow the on-screen instructions to install Nmap.
Step 2: Run Nmap with -O Option
Open Command Prompt or Terminal:
Windows: Press Win + R, type cmd, and press Enter.
macOS/Linux: Open Terminal.
Run Nmap with -O:
Use the following command to perform OS detection on a target host:
sh
nmap -O <target_ip>
Replace <target_ip> with the IP address or hostname of the target.
Analyze the Output:
Nmap will display information about the operating system of the target host, including OS details and uptime.
Example Command
sh
nmap -O 192.168.1.1
Step-by-Step Guide for Nmap -A (Aggressive Scan)
Step 1: Install Nmap
Download and Install Nmap (if not already installed):
Visit the Nmap download page and download the installer.
Run the installer and follow the on-screen instructions.
Step 2: Run Nmap with -A Option
Open Command Prompt or Terminal:
Windows: Press Win + R, type cmd, and press Enter.
macOS/Linux: Open Terminal.
Run Nmap with -A:
Use the following command to perform an aggressive scan on a target host:
sh
Copy code
nmap -A <target_ip>
Replace <target_ip> with the IP address or hostname of the target.
Analyze the Output:
Nmap will display detailed information about the target host, including:
OS detection
Version detection
Script scanning
Traceroute

![nmappp](https://github.com/user-attachments/assets/a3b0736d-f695-4d39-b583-d994690877a1)
