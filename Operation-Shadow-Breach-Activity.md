**Question 1: What version of Apache is this company using?**

2.4.49 version apache 

* http://10.0.17.5/index.html

* http://10.0.17.5/LinkedIn.html

* http://10.0.17.5/GitHub.html

**Question 2: What CVE is associated with Apache 2.4.49 that allows path traversal?**

 CVE-2021-41773-allows attackers to access files outside configured directories due to improper path normalization.

Research the Apache vulnerability discovered

CVE-2021-41773 affecting Apache HTTP Server 2.4.49

Determine what type of attack it enables

Attack Type: Path traversal

Impact: Bypasses security restrictions and allows access to files outside the intended web root directory

**Question 3: What is the MITRE ATT&CK Technique ID?** 

[T1190](https://attack.mitre.org/techniques/T1190/).

**Question 4: What ports are open and what services are running? Which service can be used to start a remote session on the target VM?**

* 21/tcp – FTP 

* 22/tcp – SSH 

* 80/tcp – HTTP 

* 139/tcp – Netbios

* 445/tcp – Netbios

* SSH on port 22 can be used to start a remote session on the target VM

**Question 5: What is the username of the privileged account? **

arodriquez(correct username)

I found the email [arodriguez@technova.local](mailto:arodriguez@technova.local) belonging to Security Analyst Alex Rodriquez who most likely has privileged access. 

**Question 6: What is the decrypted password?**

Original: Cqrwt-Lxuunlc-Yajlcrlju-Knbc-Proc

Caesar cipher: Think-Collect-Practical-Best-Gift(correct password)

Task:
You now have a username, a password, and the IP address of the web server for TechNova Solutions. Use SSH to get into the network. Poke around and see if you find anything interesting (think hidden directories).

**Question 7:  What did you find?** Successfully logged into the system using SSH with the provided credentials and confirmed access to the server, but did not locate additional hidden directories.

## Reflection

1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?
Identified the Apache version running on the web server
Researched the vulnerability tied to that version (CVE-2021-41773)
Performed an Nmap scan to find open ports and services
Discovered SSH was open on port 22
Found a valid username and decrypted the password
Used SSH with the credentials to access the system

2. If you were TechNova's security team, at which stage do you think you could have detected this attack? How? Most likely during the network scan phase since port scanning activity could be logged.
3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context. CVE-2021-41773 has a CVSS base score of 7.5 or High severity. In a business context vulnerability that allows unauthorized file access on a public server creates a serious risk to confidentiality and could lead to further compromise.

4. After reading the risk acceptance form, explain WHY TechNova chose to  keep the vulnerable server running instead of patching immediately. I believe to prevent downtime and to maintain availability due to operations that could not be interrupted.

5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs. I understand the business reason for avoiding downtime but I disagree with leaving a known critical vulnerability unpatched because I think the security risk outweighs the short term business convenience.

6. What compensating controls did TechNova put in place? TechNova isolated the vulnerable Apache server in a test environment instead of production and limited its exposure. SSH was moved to a non-standard port, plan to move toward SSH key based authentication and the issue was documented with a planned upgrade scheduled. 

7. Are these compensating controls adequate? What additional controls would you recommend? The controls help but are not fully adequate because the server remains vulnerable. Fully implementing SSH keys, adding Multi-Factor Authentication, and patching Apache sooner would provide stronger protection.

8. Is it ethical for a company to knowingly run vulnerable systems? It can be ethical in limited situations if the system is isolated, monitored, and scheduled for remediation. But knowingly running vulnerable software still creates risk and should only be temporary.

9. Under what circumstances is this acceptable vs. negligent? It is acceptable when the vulnerability is documented, the system is isolated, and there is a clear plan to fix it. It becomes negligent when vulnerabilities are ignored or left unpatched long term without real safeguards.

10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not? Legal consequences would depend on the impact of the breach and applicable regulations. Because TechNova acknowledged the risk and planned remediation, leadership liability could be reduced, but failure to act quickly could still have consequences.