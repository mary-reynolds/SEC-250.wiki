# **Activity Summary**

* Identified a vulnerable Apache web server

* Researched a real-world CVE and its impact

* Performed reconnaissance and network scanning

* Gained remote access using valid credentials

* Evaluated risk, compensating controls, and business trade-offs

## **What I Did**

* Checked the target website to identify the Apache version

* Researched CVE-2021-41773 and confirmed it allows path traversal

* Ran an Nmap scan to identify open ports and services

* Determined SSH was available for remote access

* Used the recovered username and decrypted password to log in via SSH

* Confirmed system access but did not find hidden directories

## **Important Commands Used / Learned**

nmap -sV -sC -p- 10.0.17.5
Used to scan the target system and identify open ports, running services, and versions. This is critical for reconnaissance and understanding the attack surface.

ssh arodriquez@10.0.17.5 (or with a port if specified)
Used to establish a remote session on the target system once valid credentials were obtained.

## **Tools / Concepts Used or Learned**

* prox01.cyber.local – using a remote VDI environment to perform security tasks

* Nmap – identifying open ports and services

* CVE research – understanding known software vulnerabilities

* MITRE ATT&CK – mapping activity to technique T1190

* SSH – remote system access

* Caesar cipher – basic password decryption

## **Key Takeaways**

* Public-facing vulnerabilities create risk even before exploitation

* Reconnaissance and credentials can be enough to gain access

* Remote environments like prox01.cyber.local are useful for safely running tools and labs

## **Why This Matters**

* Helps explain how attackers gain initial access to systems

* Supports forensic reconstruction of attack paths

* Reinforces the importance of patching, authentication controls, and environment isolation
