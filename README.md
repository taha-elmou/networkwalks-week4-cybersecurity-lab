🏥 Mediroza General Hospital — Penetration Testing Assessment
Program: Networkwalks Batch  B084
Target: https://medirozahospital.com
Engagement Type: Black-Box Penetration Test
Duration: 5 Days

📖 Project Overview
This repository documents a black-box penetration test conducted against a simulated healthcare environment, Mediroza General Hospital. The objective was to identify vulnerabilities, exploit them to demonstrate real-world impact, and document the findings in a professional report.

⚠️ Disclaimer: This assessment was conducted in a controlled educational environment. The techniques demonstrated here must never be applied to any system without explicit written permission.

🛠️ Methodology & Tools Used
Reconnaissance: Nmap, FFUF

Web Application Testing: Burp Suite

Password Cracking: John the Ripper, pdf2john

OS: Kali Linux

🎯 Milestone Execution & Findings
M1: Initial Access (SQL Injection)
Objective: Gain unauthorized access to the patient portal.

Action: Performed directory brute-forcing which revealed a login portal. Tested the authentication mechanism for SQL Injection vulnerabilities.

Exploit: Successfully bypassed the login screen using the payload admin'-- in the username field.

Result: Gained access to the restricted "My Lab Reports" dashboard, exposing three confidential patient PDF laboratory reports.

Evidence: evidence/redacted/1.png (Portal access), evidence/redacted/2.png (SQLi payload).

M2: Data Extraction (PDF Cracking)
Objective: Crack the encryption on the retrieved PDF files.

Action: Downloaded the three encrypted PDF files. Extracted the password hashes using pdf2john.

Exploit: Utilized John the Ripper with the rockyou.txt wordlist to perform a dictionary attack against the hashes.

Result: Successfully cracked the passwords for all three PDFs (e.g., 123456, password), gaining access to the sensitive patient lab results.

Evidence: evidence/redacted/3.png (Hash extraction), evidence/redacted/4.png (John the Ripper success).

M3: Attack / Data Exposure
Objective: Identify critical data exposures (Salaries & Shareholders).

Action: Continued enumeration of the server. Discovered a misconfigured directory listing at /staff/.

Result: Successfully identified a Directory Listing vulnerability, exposing internal server files (e.g., login.php). Note: Due to time constraints during the engagement window, the specific SQL backup file containing salary and shareholder data was not retrieved, but the exposure vector (directory listing) was confirmed.

Evidence: evidence/redacted/5.png (Directory listing at /staff/).

🚨 Risk Rating & Remediation
Finding	Severity	Remediation
SQL Injection (Authentication Bypass)	Critical	Implement parameterized queries and prepared statements. Sanitize all user input.
Weak PDF Encryption	High	Enforce strong password policies for PDFs. Use AES-256 encryption instead of legacy algorithms.
Directory Listing Enabled	Medium	Disable directory indexing (e.g., Options -Indexes in Apache) on the web server.
📂 Repository Structure
/evidence/redacted/ - Screenshots of the exploits (patient data redacted).

/report/ - The full professional penetration testing report (PDF).

💡 Key Takeaways
This project reinforced the critical importance of input sanitization (preventing SQLi) and secure data storage in the healthcare sector. Exposing patient data not only breaks trust but violates strict compliance regulations like HIPAA/GDPR.
