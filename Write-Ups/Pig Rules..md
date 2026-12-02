#  TDX Arena challenges
## - These are write-ups based on my experiences in the TDX Arena. The platform and its challenges have changed names several times, so some may appear under different names. The strategies for solving them may also have changed.
Pig Rules
10/31/2025
Executive Summary
As a SOC analyst at the “Flying Piglet” post office, you receive intelligence that hacktivists around the globe are planning a hacking campaign against your country. To stay ahead, you must monitor incoming traffic, identify malicious activity, and configure Snort IDS rules to detect it without capturing legitimate traffic.
Findings and Analysis
Note: Select up to five relevant findings from the list in Appendix A.
Finding	Port	Finding details
Open port receiving traffic with a window size of 1024	36730	This port stood out during traffic analysis because it repeatedly received packets with a window size of 1024. I considered this suspicious because that value can be associated with malware or hacking tools, while modern systems often use larger window sizes.


Methodology
Tools and Technologies
- tcpdump: Captures and analyzes network traffic.
- Snort: Open-source intrusion detection and prevention system.
Investigation Process
1. I first checked for active connections with netscan, but didn’t find anything suspicious. I then used tcpdump to monitor traffic, filtering out ports associated with legitimate services that weren’t relevant to the investigation, such as SSH (22), HTTPS (443), RDP (3389), HTTP (80), and MySQL/MariaDB (3306), which may be used by the lab. Port 8443 can also be excluded if it’s used for alternative HTTPS traffic.
![res](../img/opigrules1.png)

2. I found an IP address sending traffic over port 36730 with a TCP window size of 1024. To investigate further, I filtered for packets with that window size using tcp[14:2] = 1024. Once I confirmed the suspicious traffic, I added a rule to /etc/snort/rules/local.rules:
alert tcp any 36730 -> any any (msg:"Suspicious TCP traffic on port 36730"; sid:1000001; rev:1;)
For this lab, I didn’t need to set a priority, filter by window size, or restrict the rule to the source IP. Filtering by the IP address didn’t produce the flag for me, even though it matched the same traffic.
![res](../img/opigrules1.png)

3. I checked the rule by running Snort in console mode:
sudo snort -c /etc/snort/snort.conf -A CONSOLE
The output should show traffic similar to what appeared in tcpdump. 
![res](../img/opigrules3.png)
If the rule is incorrect, Snort will report an error that can help you troubleshoot it.
![res](../img/opigrules4.png)
4. I then ran Snort to send the traffic to the web interface:
sudo snort -c /etc/snort/snort.conf
The alert should appear in the Sensors tab along with the flag. Sometimes it doesn’t show up; in that case, I had to delete the event and send it again.
![res](../img/opigrules5.png)
