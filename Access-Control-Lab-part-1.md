# Access Control Lab – Network, File, and Remote Access

## Activity Summary

This lab focused on network access control, file-level permissions, and remote access control using Windows tools.

I worked with IIS, Windows Firewall, NTFS permissions, and Remote Desktop to see how access controls behave in real scenarios 

## **What I Did**

* Enabled Windows IIS and hosted a local webpage using localhost

* Created and tested a personal web page stored in C:\inetpub\wwwroot

* Adjusted folder permissions when access was denied to allow proper access

* Tested connectivity to a neighbor’s hosted webpage using their IP address

* Configured Windows Firewall rules to block outbound traffic on port 80

* Troubleshot a misconfigured inbound rule and corrected it to outbound

* Re-enabled HTTP rules to restore normal web access

* Created local user accounts and applied read-only vs read/write NTFS permissions

* Enabled Remote Desktop and validated access using different user roles

## **Tools & Concepts Used**

* Windows IIS (local web hosting)

* Windows Firewall (inbound vs outbound rules, port-based filtering)

* NTFS file permissions (read vs write access)

* Remote Desktop Protocol (RDP)

* Network Access Control

* File-Level Access Control

* Role-based access concepts

## **Key Takeaways**

* One security control is never enough—layered security matters

* Firewalls can stop access even when services are running correctly

* Misconfigured rules (inbound vs outbound) can completely change outcomes

* File permissions directly control what users can and cannot do, even over RDP

* Simple passwords may work in a lab but are dangerous in real environments

## **Why This Matters**

* Understanding access controls helps explain how breaches happen and how damage is limited

* Firewall logs and permission settings are critical evidence during investigations

* Knowing how access should work makes it easier to spot misconfigurations and abuse

* This lab mirrors real-world scenarios involving insider access, mispermissions, and network restrictions