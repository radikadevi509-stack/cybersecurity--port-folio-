9# cybersecurity writeups 
my cybersecurity learning,journey, technical  writeups, security concept and pratical lab documentation


=What is cybersecurity 

Cybersecurity protects computers, networks, applications, and digital information from cyberattacks, unauthorized access, damage, and theft.

TYPES of cybersecurity 

1. Network Security
2. Application Security
3. Information Security
4. Cloud Security
5. Endpoint Security
6. Mobile Security
7. IoT Security
8. Operational Security

COMMON TYPE OF CYBERSECURITY 

1. Phishing
2. Malware
3. Ransomware
4. Social Engineering
5. SQL Injection
6. Cross-Site Scripting (XSS)
7. Denial-of-Service (DoS)
8. Man-in-the-Middle (MITM) Attack











INTRODUCTION TO CVE





CVE (Common Vulnerabilities and Exposures) is a public system that identifies and tracks known cybersecurity vulnerabilities using unique identification numbers.

Example: CVE-2021-44228 – A critical Apache Log4j vulnerability that could allow attackers to execute malicious code remotely.



Why is CVE important?




1. Identifies security vulnerabilities.
2. Provides a unique ID to each vulnerability.
3. Helps security professionals understand risks.
4. Helps organizations fix security weaknesses.
5. Improves overall cybersecurity.


CVE ID Format

Every CVE has a unique identification number.

Format: CVE-YYYY-NNNNN

Example: CVE-2021-44228
- CVE = Vulnerability identification system.
- 2021 = Year the CVE ID was assigned.
- 44228 = Unique identification number.

Example of CVE

Real-world vulnerability
CVE-2021-44228 – Log4Shell
- A critical vulnerability in Apache Log4j.
- It affected applications using vulnerable versions of Log4j.
- Attackers could exploit the weakness remotely.
- It allowed remote code execution.
- Developers released security updates to fix it.








UNDERSTANDING TO CVSS

(common vulnerability scoring system)

What is CVSS?

CVSS is a standard system used in cybersecurity to measure the severity of security vulnerabilities in computer systems, applications, and networks.

It helps security professionals understand how dangerous a vulnerability is and how urgently it should be fixed.

Q2 Understanding CVSS

CVSS assigns a numerical score between 0.0 and 10.0 to a vulnerability.

1-A higher score means a more severe vulnerability.

2- A lower score means a less severe vulnerability.

For example, if a vulnerability has a CVSS score of 9.8, it is considered Critical and requires urgent attention.

3. CVSS Severity Levels

CVSS Score	                Severity
0.0	                         None
0.1–3.9.                   	Low
4.0–6.9	                    Medium
7.0–8.9.                    	High
9.0–10.0.                  	Critical


4. Main CVSS Metrics

CVSS Base Score considers important factors:

1. Attack Vector (AV): How can an attacker reach the vulnerability?
2. Attack Complexity (AC): How difficult is exploiting it?
3. Privileges Required (PR): Does the attacker need an account or permissions?
4. User Interaction (UI): Does another user need to perform an action?
5. Scope (S): Can the vulnerability affect other security components?
6. Confidentiality (C): Can private information be exposed?
7. Integrity (I): Can information be modified?
8. Availability (A): Can a system or service become unavailable?

6. Why is CVSS Important?

- Identifies the severity of vulnerabilities.
- Helps prioritize security fixes.
- Helps organizations manage cybersecurity risks.
- Supports security teams in making decisions.
- Provides a common scoring system worldwide.

7. Difference Between CVE and CVSS

CVE	                             CVSS
Identifies a vulnerability.   .	Measures its 
                                 severity.
Provides a unique ID.	           Provides  
                                  numerical score.
Example: CVE-XXXX	              Example: 9.8


