# Mediroza General Hospital — Penetration Testing Assessment

**Target:** `https://medirozahospital.com`
**Engagement type:** Black-box penetration test
**Environment:** Authorised educational lab
**Tools used:** Kali Linux, Nmap, FFUF, Burp Suite, John the Ripper

---

## 1. Project Overview

This repository documents a penetration-testing assessment carried out against the authorised educational lab target `medirozahospital.com`. The goal of the engagement was to identify and demonstrate real security weaknesses across the application's authentication, data-handling, and server-configuration layers, and to report them the way a professional penetration tester would: with evidence, risk ratings, and honest limitations.

The assessment was carried out across three milestones:

1. **M1 — Initial Access:** gain unauthorised access to the patient portal.
2. **M2 — Data Extraction:** recover the contents of protected files obtained from the portal.
3. **M3 — Data Exposure:** identify further server misconfigurations exposing internal application files.

## 2. Authorisation and Scope

This assessment was performed exclusively against the authorised lab target listed above, as part of an educational cybersecurity exercise. No other systems, domains, or third parties were tested.

**Important:** This repository documents authorised testing against a designated lab environment only. It does not authorise, and should not be used to justify, testing against any system you do not have explicit written permission to assess.

## 3. Methodology and Findings

### M1 — Initial Access via SQL Injection

**Objective:** Identify and exploit a weakness in the patient portal's authentication mechanism.

**Process:**
1. Reconnaissance of the target application surface to identify the patient portal login.
2. Manual testing of the login form for classic authentication-bypass patterns.
3. Submission of the payload `admin'--` in the username field, which successfully bypassed the login logic.
4. Confirmed access to the authenticated patient portal area.

**Result:** The login form was vulnerable to SQL Injection. Supplying `admin'--` as the username bypassed authentication entirely, granting access to the portal without valid credentials. Once inside, three confidential patient lab reports (PDF files) were visible and downloadable.

![M1 - SQL Injection Login Bypass](evidence/1.png)
![M1 - Patient Portal Access](evidence/2.png)

### M2 — Data Extraction via Weak PDF Encryption

**Objective:** Assess the protection applied to the three PDF files retrieved during M1.

**Process:**
1. Downloaded the three password-protected PDF lab reports from the portal.
2. Extracted a crackable hash from each file using `pdf2john`.
3. Ran the extracted hashes through John the Ripper using the `rockyou.txt` wordlist.
4. Successfully recovered the password for all three files.

**Result:** All three PDF files were protected with weak, dictionary-crackable passwords. Using `pdf2john` to extract the password hash and John the Ripper with `rockyou.txt`, the passwords for **all three files were successfully cracked**, fully exposing the confidential lab report contents.

![M2 - pdf2john Hash Extraction](evidence/3.png)
![M2 - John the Ripper Cracked Passwords](evidence/4.png)

### M3 — Unresolved Exposure: Directory Listing

**Objective:** Identify further misconfigurations on the server beyond the patient portal.

**Process:**
1. Used FFUF to brute-force common directories on the target.
2. Identified an accessible `/staff/` directory with directory listing enabled.
3. Confirmed that `login.php` and other internal files were exposed and browsable without authentication.

**Result:** Directory listing was enabled on `/staff/`, exposing `login.php` and the internal directory structure to any unauthenticated visitor. This is a configuration weakness that increases the attack surface by revealing file names and application structure that should not be publicly visible.

![M3 - Directory Listing Exposure](evidence/6.png)

## 4. Findings Summary

| ID | Finding | Severity |
|----|---------|----------|
| F-01 | SQL Injection in patient portal login (`admin'--` authentication bypass) | **Critical** |
| F-02 | Weak PDF encryption — all 3 password-protected lab reports cracked via John the Ripper | **High** |
| F-03 | Directory listing enabled on `/staff/`, exposing `login.php` | **Medium** |

## 5. Limitations

This assessment did not achieve full coverage of every possible exposure on the target. Specifically:

- **No SQL database backup file was located.** Unlike some similar engagements, no exposed `.sql` backup or equivalent database dump was found during this assessment. This is recorded here as an **unresolved area** rather than a confirmed non-issue — it is possible such a file exists outside the directories and wordlists used during testing, and a more exhaustive search (larger wordlists, additional fuzzing targets) could still surface it in a follow-up engagement.
- Testing was limited to the techniques and tools listed above; a full engagement would typically include broader enumeration, authenticated testing of deeper portal functionality, and a second pass with expanded wordlists.

Findings are reported honestly based on what was actually demonstrated, not on what might theoretically be present.

## 6. Recommendations

- **F-01:** Use parameterised queries / prepared statements for all authentication logic. Never concatenate user input into SQL queries.
- **F-02:** Enforce strong, randomly generated passwords for any encrypted document, and consider AES-256 encryption with a password policy that resists dictionary attacks.
- **F-03:** Disable directory listing at the web-server level (e.g. `Options -Indexes` in Apache) and ensure internal application files are not reachable from outside the intended application flow.

## 7. Repository Structure

```
.
├── README.md
├── evidence/
│   ├── 1.png   # SQLi login bypass
│   ├── 2.png   # Patient portal access
│   ├── 3.png   # pdf2john hash extraction
│   ├── 4.png   # John the Ripper cracked passwords
│   └── 5.png   # Directory listing exposure
```

## 8. Disclaimer

This assessment was conducted solely against an authorised educational lab target as part of a cybersecurity training exercise. It is not an endorsement of unauthorised access, data extraction, or testing of any system without explicit written permission. All techniques described here must only be used in scopes you are legally authorised to test.
