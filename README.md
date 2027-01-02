
How CSRF worksHow CSRF works9# cybersecurity writeups 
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










STRIDE Model in Cybersecurity


STRIDE Model is a threat-modelling framework used in cybersecurity to identify, understand and prevent security threats in a computer system or application.

STRIDE was developed by Microsoft.


Six Types of STRIDE Mod


Stride model
STRIDE Model in Cybersecurity
STRIDE Model is a threat-modelling framework used in cybersecurity to identify, understand and prevent security threats in a computer system or application.

STRIDE was developed by Microsoft.

Six Types of STRIDE Model
Phishing awareness Images - Free Download on Magnific (formerly Freepik)




1. S – Spoofing

Pretending to be another user or identity to gain unauthorized access.

Example: Attacker uses someone else's stolen login credentials.

The Federal Union, Ministry of Education Email Modification

2. T – Tampering

Unauthorized modification of data or information.

Example: Attacker changes information in a database.

The Role of Audit Trails in Insider Threat Detection

3. R – Repudiation

Denying an action without proper evidence to prove who performed it.

Example: A user denies making an online transaction.

Illustration of Personal Information Leaking from a Laptop

4. I – Information Disclosure

Exposing confidential information to unauthorized people.

Example: Personal information gets leaked from a database.

Veľký slovenský hosting čelil druhému kyberútoku. Bol masívny a špecifický, aké mal následky | Živé.sk

5. D – Denial of Service (DoS)

Making a system or service unavailable to legitimate users.

Example: A website becomes unavailable due to excessive malicious traffic.

Elevating your Access: Privilege Escalation - Cybersecurity

6. E – Elevation of Privilege

Gaining higher access permissions without authorization.

Example: A normal user gains administrator-level access.





STRIDE Model Summary


Letter	           Threat.              	Meaning 

S.               spoofing.            Fake identity 

T.              Tampering.            changingdata

R.             Repudiation.          Denying action 


I.            Information         Data leakage
               Disclosure 

D.       Denial of service.       service                

                                  unavailable 
                 

E.        Elevation of          Unauthorised higher
            privilege.          access





How to prevent STRIDE threats?


1. Spoofing – Use Multi-Factor Authentication (MFA).
2. Tampering – Use data integrity checks.
3. Repudiation – Maintain audit logs.
4. Information Disclosure – Use encryption.
5. Denial of Service – Use rate limiting and traffic protection.
6. Elevation of Privilege – Apply access control and least privilege.
          










TCP and UDP in Computer Networks


TCP and UDP are two main communication protocols used to transfer data over the internet. Both work at the Transport Layer (Layer 4) of the OSI model.


1. TCP (Transmission Control Protocol)

Definition: TCP is a connection-oriented protocol that provides reliable and ordered data transmission between devices.



Features:

1. Connection-oriented.
2. Reliable data transfer.
3. Ensures data arrives in order.
4. Error detection and recovery.
5. Uses acknowledgements.

Examples:

- Web browsing (HTTPS)
- Email
- File transfer
- Online banking




2. UDP (User Datagram Protocol)


Definition: UDP is a connectionless protocol that sends data quickly without guaranteeing delivery or order.



Features:

1. Connectionless.
2. Faster and lightweight.
3. No delivery guarantee.
4. No acknowledgements.
5. Less overhead.


Examples:
- Online gaming
- Live video streaming
- Voice calls
- DNS queries


Difference Between TCP and UDP



TCP.                       	      UDP

Connection-oriented	         Connectionless
Reliable	                 No delivery guarantee
Generally slower.        	Generally faster
Ordered delivery	         No order guarantee
Uses acknowledgements	    No acknowledgements
More overhead	            Less overhead



Real-Life Example

- TCP: Sending a document through email. Correct delivery matters.

- UDP: Live video call. Fast communication matters, and a little data loss may be acceptable







CSRF

CSRF (Cross-Site Request Forgery)


1. Definition

CSRF (Cross-Site Request Forgery) is a web security attack in which an attacker tricks a logged-in user into performing an unwanted action on a website without their knowledge or permission.

It is also known as a one-click attack or session riding.


4. Types of CSRF

1. GET-based CSRF: An unwanted action is triggered through a GET request.
2. POST-based CSRF: An unwanted action is triggered through a POST request.
3. Login CSRF: An attacker attempts to make a victim log into an account controlled by the attacker.





How CSRF works




1. User logs in to a trusted website (e.g., a banking website).
2. User's browser saves the authentication cookie.
3. Attacker tricks the user into visiting a malicious website.
4. Malicious website causes the browser to send an unwanted request.
5. The trusted website may accept the request because the browser includes the user's authentication cookie.







Prevention of CSRF

- CSRF Tokens: Use unique tokens to validate requests.
- SameSite Cookies: Restrict when cookies are sent across sites.
- Origin Validation: Verify the request's origin.
- Re-authentication: Ask users to confirm sensitive actions.


XSS Fundamentals (Cross-Site Scripting)

1. What is XSS?

XSS stands for Cross-Site Scripting. It is a web application security vulnerability in which an attacker injects malicious JavaScript into a website, which can execute in another user's browser.


2. Basic fundamentals of XSS

1. Injection: Inserting malicious code into a website.
2. JavaScript: Language that can be used in malicious scripts.
3. Browser: Executes website scripts.
4. Input Validation: Checking user-provided data.
5. Output Encoding: Safely displaying user input.
6. Web Vulnerability: A weakness in website security.


3. Types of XSS

- Stored XSS: Malicious input is saved on the website.
- Reflected XSS: Malicious input is reflected in the website response.
- DOM-Based XSS: Unsafe JavaScript processing causes script execution in the browser.



5. Effects of XSS

- Stealing sensitive information.
- Account misuse.
- Website content manipulation.
- Phishing attacks.
- Unauthorized actions.


6. Prevention of XSS

- Input validation.
- Output encoding.
- Content Security Policy (CSP).
- Secure cookie configuration.
- Safe JavaScript coding practices.


7. How does XSS work


             Attackers 

                 !

            Injects malicious input

                 !

           vulnerable Website 

                  !

            victims  Browser 





                 