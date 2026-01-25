**Activity Summary**

* Completed Module 1 of the KC7 Cyber Detective game

* Goal was to analyze web traffic logs and identify how an attacker gained access to a target’s accounts

* Used Kusto Query Language (KQL) to filter, review, and interpret log data

* Focused on understanding attacker behavior rather than just answering questions

**What I Did**

* Reviewed background context to understand the scenario and suspects

* Used KQL to filter logs by:

  - Date range: 4/10/24 – 4/11/24

  - IP address: 18.66.52.227

* Analyzed 19 log results, paying close attention to:

  -  URLs accessed

  - Search queries

  - Response data

* Identified searches attempting to discover Dwake’s email address

* Found a password reset request tied to:

  -  dwake_audrey@owl-records.com

* Traced how the operator answered security questions by pulling information directly from Dwake’s song lyrics:

  - Mother’s maiden name: Washington

  - Childhood pet’s name: Fluffy

* Added additional query parameters using this information to narrow results further

* Located the exact URL confirming the password reset was successful

* Observed account takeover behavior:

  - Email account compromise

  - Followed by Instagram access and impersonation

**Tools & Concepts Used**

* Kusto Query Language (KQL)

  - Filtering large datasets

  - Adding parameters to isolate relevant activity

* Log analysis

  - Reviewing timestamps, URLs, and query strings

* Account takeover techniques

  - Password reset abuse

  - Credential recovery exploitation

**Key Cybersecurity Takeaways**

* Publicly shared personal information can easily be used against someone

* Security questions are a weak form of authentication and are often exploitable

* Logs provide a clear timeline of attacker intent and actions when analyzed correctly

* Email access is a critical pivot point for further account compromise

* Human behavior is often the weakest link in security, not technology

**Why This Matters**

* This activity mirrors real-world digital forensics and incident response workflows

* Reinforced how attackers chain small mistakes into full account takeovers

* Helped build practical experience with log analysis and investigative thinking

* Directly relevant to digital forensics and cybersecurity analyst roles
       