## Practical Guide to Network Port Scanning with Nmap - Cybersecurity Hands-on Project.

## DISCLAIMER: 
I Only scanned networks i own and have explicit permission to test.

 The only real-life scanning i did in this exercise was done with my isolated machine !!!

## 01. Opening Command Prompt (Windows):
 ## To begin our port scanning practical, we first need access to the terminal:

Press Windows key + R to open the Run dialog.

Type cmd and press Enter.

This opens the Command Prompt, where we will run all Nmap commands.

Why Command Prompt? Nmap works best from the terminal and gives us full control over scan types and options.

![](./img/01.Open_cmd_by-pressing_window-key_plus_r_then_type_cmd_and_press_enter.png)

## 02. Verifying Nmap Installation:

Before scanning, confirm Nmap is correctly installed.

Run the following command:
Bashnmap --version
Expected Output:

Nmap version number (e.g., Nmap 7.95)
Platform details
Usage summary and common options

If you see this output, Nmap is ready. 
If you get an error like "command not found," download and install Nmap from the official site (nmap.org).

![](./img/02.Bash_nmap_if_installed_correctly_you_will_see_nmap_version_command_options_etc.png)


## 03. Initial Host Discovery Issue & Using -Pn:

The target initially appeared down-because icmp echo requests were blocked.
![](./img/03a.The_target_initially_appeared_down-because_icmp_echo_requests_were_blocked.png)

After addind -pn open ports latency host names results were seen..
![](./img/03b.After_addind_-pn_open_ports_latency_host_names_results_were_seen..png)


Many modern networks and firewalls block ICMP Echo Requests (ping), causing Nmap to report the host as "down" even when it's active.

Without -Pn:
Bashnmap <target_ip>
→ Nmap sends ping probes → Target appears down.

Solution - Skip Host Discovery:
Bashnmap -Pn <target_ip>
What -Pn does:

Treats the host as online (skips ping).
Proceeds directly to port scanning.

Results shown in screenshot:

Open ports discovered
Latency information
Hostname resolution (if available)

This is a very common real-world technique when scanning firewalled or hardened targets.

## 04. Version Detection:

![](./img/04.Version_detection_here_you_see_service_names_versions_running_technologies..png)

Explanation:

Knowing what is running on open ports is crucial for vulnerability assessment.
Command:
Bashnmap -sV <target_ip>
-sV flag:

Performs service/version detection.

Probes open ports to identify service names, exact versions, and sometimes underlying technologies (e.g., Apache 2.4.41, OpenSSH 8.2, etc.).

Value: Version information helps identify outdated software with known exploits (CVEs).


## 05. Aggressive Scanning (-A):

Aggressive_port scanning 0s detection script scanning traceroute version detection.
![](./img/05.Aggressive_port_scanning_0s_detection_script_scanning_traceroute_version_detection.png)


Further results from Aggressive scanning.
![](./img/05b.Further_results_from_Aggressive_scanning..png)

Explanation:
The -A flag enables Aggressive mode — a powerful combination of multiple techniques.
Command:
Bashnmap -A <target_ip>
What -A includes:

Version Detection (-sV)
OS Detection (-O)
Script Scanning (default NSE scripts)
Traceroute

Results typically show:

Detailed service versions
Operating System guess (with accuracy %)
Traceroute to the target
Additional script-based findings (e.g., vulnerabilities, HTTP headers, etc.)

This is very noisy but extremely informative for reconnaissance.


## 06. Full Port Scanning (All 65,535 TCP Ports):

Full port scanning scan all TCP ports

![](./img/06.Full_port_scanning_scan_all_TCP_ports..png)

Explanation:
By default, Nmap scans only the top 1,000 most common ports. For thorough analysis:

Bashnmap -p- <target_ip>
-p- = Scan all 65,535 TCP ports.

Note:  This scan takes significantly longer and is more likely to be detected by IDS/IPS.
## Use it responsibly.


## 07. Scanning Your Own Windows Machine:

Scanning my own windows to discover some ports.

![](./img/07.Scanning_my_own_windows_to_discover_some_ports.png)

Explanation:
For safe practice, scan your localhost or your own machine:
Bashnmap localhost!!!
# or
nmap 127.0.0.1
# or your local IP
This helps you discover services running on your own Windows PC (File Sharing, Remote Desktop, etc.) and understand your local attack surface.


## Some progressive approach i documented:
Bash# 1. Basic scan
nmap <target>

# 2. Skip ping + version detection
nmap -Pn -sV <target>

# 3. Aggressive (most informative)
nmap -A <target>

# 4. Full ports (when needed)
nmap -p- -sV <target>


## Summary:
This project demonstrated the practical use of Nmap, a powerful and essential tool for network discovery and security auditing.

Through various scanning techniques, we successfully:

Verified Nmap installation and basic usage
Overcame host discovery issues using -Pn when ICMP is blocked
Identified open ports, running services, and their exact versions
Performed aggressive scanning (-A) to gather OS details, traceroute, and script-based information
Conducted full port scans to ensure no ports were missed

## Key Takeaways:

Port scanning is a fundamental step in reconnaissance and vulnerability assessment.
Proper flag combinations (-Pn, -sV, -A, -p-) significantly improve scan results.
Understanding Nmap helps security professionals identify weaknesses before attackers do.

## Conclusion:
Nmap remains one of the most versatile and widely used tools in cybersecurity. Mastering it is critical for penetration testers, network administrators, and security enthusiasts. Always remember to use these techniques responsibly and only on authorized targets.# Cybersecurity-port-scanning-practical
