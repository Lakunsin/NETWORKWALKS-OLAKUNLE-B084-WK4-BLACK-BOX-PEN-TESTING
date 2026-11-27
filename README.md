# PENETRATION TESTING REPORT: MEDIZORA GENERAL HOSPITAL


| Field | Details |
| :--- | :--- |
| **Pen Tester Name** | Olakunle Odesanya |
| **Program Batch** | B084 – Networkwalks (Week 4 Lab) |
| **Date** | 26 November 2026 |
| **Target** | https://medirozahospital.com |
| **Scope** | Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report. |
| **Rules** | Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope. |
| **Authorization** | The client has provided written authorization to conduct security testing on their web infrastructure |

> **NOTE:** This is for educational purposes only



## Executive Summary

An authorized penetration test was conducted against medirozahospital.com to assess authentication controls, data protection on exposed patient records, and backup/metadata exposure. Testing progressed through three technical milestones (Initial Access, Data Extraction, and Critical Data Exposure).

* **SQL Injection Authentication Bypass:** Unsanitized input handling in `/patient/login.php` exposed a raw MySQL syntax error and allowed unauthorized login to `/patient/portal.php` without valid credentials.
* **Weak PDF Encryption & Password Reuse/Guessability:** Three retrieved patient pathology PDFs used Standard V2.3 (128-bit) RC4 encryption with weak passwords, allowing full decryption and access to patient lab reports.
* **Metadata Clue & Unauthenticated SQL Backup Exposure:** Custom PDF metadata in `patient_report_3.pdf` revealed a migration note pointing to a backup directory (`/XXXX`), where an index listing exposed `mediroza_XXXX_backup_20XX.sql` containing 30 staff salary records and 10 shareholder records.

**Overall Risk:** **Critical.** An unauthenticated attacker can bypass patient portal login, crack weak PDF passwords to read sensitive medical results, and download a full SQL database dump containing employee salaries and shareholder ownership details.  



## Scope and Methodology

* **Target:** medirozahospital.com (authorized testing across Milestones 1 through 4).
* **Tools Used:** Web browser with Developer Tools (Inspector, Console, Network, Storage), PDF hash extraction, password-cracking tools (networkwalks.com/password-cracker/), `exiftool`, `pdftotext`, `pdfinfo`, `qpdf`, `strings`, and `grep`.
* **Approach Taken:**
  1. **Milestone 1 (Initial Access):** Checked the physical layout of the website—information that is publicly available—and enumerated login portals (`/patient/login.php` and `/staff/login.php`), inspected HTTP headers and session storage, tested input validation and SQL injection authentication bypass, accessed `/patient/portal.php`, and downloaded the three encrypted PDF lab reports.
  2. **Milestone 2 (Data Extraction):** Extracted encryption hashes from all three PDFs (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`), ran dictionary attacks against each hash, and opened the decrypted pathology reports.
  3. **Milestone 3 (Critical Data Exposure):** Inspected PDF metadata and internal PDF objects/strings, followed a directory note, and retrieved the database backup file to extract staff salaries and shareholder records.

Testing was restricted to authorized scope and rules on medirozahospital.com.  
![1_M1_STEP1](1_M1_STEP1.png)



## Findings and Proof of Exploitation

### 1: SQL Injection Authentication Bypass on Patient Portal (Milestone 1)

* **Location:** `medirozahospital.com/patient/login.php`
* **Evidence & Proof:**
  * Headers on `/patient/login.php` and `/staff/login.php` showed `LiteSpeed` and `PHP/8.2.36`, along with a `PHPSESSID` cookie    
    ![2.1_M1_STEP2P](2.1_M1_STEP2P.png)
    ![2.2_M1_STEP2P](2.2_M1_STEP2P.png)
    ![2.4_M1_STEP2S](2.4_M1_STEP2S.png)
    
  * Submitting input via `POST` to `/patient/login.php` returned `Warning: mysqli_query(): You have an error in your SQL syntax... near "''" at line 1`,  
    ![3.1_M1_STEP3P](3.1_M1_STEP3P.png)

    whereas `/staff/login.php` returned `Invalid username or password`.
    ![3.2_M1_STEP3S](3.2_M1_STEP3S.png)
    
  * Submitting SQL injection authentication-bypass payloads in the username field resulted in a `302 POST` redirect to `/patient/portal.php` (`200 GET`), granting access to **My lab reports** and exposing three encrypted pathology PDFs (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`)
    ![4_M1_STEP4P](4_M1_STEP4P.png)


### 2: Weak PDF Encryption & Cracked Passwords on Patient Lab Reports (Milestone 2)

* **Location:** Downloaded all three patient pathology PDFs locally.
   ![5_M1_STEP5Pr](5_M1_STEP5Pr.png)
 
* **Evidence & Proof:**
  * Hash extraction showed all three files used `$pdf$2*3*128*4294967292*1*32*...` (Standard V2.3 128-bit RC4 encryption).  
     ![6.1_M2_STEP1](6.1_M2_STEP1.png)
     ![6.2_M2_STEP1](6.2_M2_STEP1.png)
     ![6.3_M2_STEP1](6.3_M2_STEP1.png)
      
  * Dictionary attacks cracked all three passwords.
     ![7.1_M2_STEP2r](7.1_M2_STEP2r.png)
     ![7.2_M2_STEP2r](7.2_M2_STEP2r.png)
     ![7.3_M2_STEP2r](7.3_M2_STEP2r.png)
   

### 3: Sensitive Metadata Note & Unauthenticated SQL Backup Exposure (Milestone 3)

* **Location:** `patient_report_3.pdf` metadata (`/Comments`) and `medirozahospital.com/XXXXX/mediroza_XXX_backup_20XX.sql`.
* **Evidence & Proof:**
  * `pdfinfo` on decrypted `patient_report_3.pdf` showed `Author: j.malik` and `Custom Metadata: yes`.
     ![8.3_M3_STEP3r](8.3_M3_STEP3r.png)
  
  * Decrypting `patient_report_3.pdf` with `qpdf` and inspecting raw strings revealed object 2 containing: `/Comments (DB backup moved to /XXXX before site migration, do not delete)`.
     ![8.4_M3_STEP4r](8.4_M3_STEP4r.png)
  
  * Accessing `medirozahospital.com/XXXXX/` revealed `mediroza_XXX_backup_20XX.sql` (Mediroza hospital database).
     ![8.5.1_M3_STEP5](8.5.1_M3_STEP5.png)
   
    
* The SQL dump exposed two full tables:
    * `staff` (30 employees with job titles, departments, emails, phone numbers, national IDs, monthly salary, and join dates).
    * `shareholders` (10 shareholders with share percent, shares held, and share class — Ordinary and Preferential shares).



## Risk Rating

| Finding | Risk Rating | Justification |
| :--- | :--- | :--- |
| **Unauthenticated SQL Backup Exposure (`/XXXX/mediroza_XXX_backup_20XX.sql`)** | **Critical** | Directly exposes a complete SQL dump of employee salaries, national IDs, contact details, and shareholder holdings without authentication. |
| **SQL Injection Authentication Bypass (`/patient/login.php`)** | **Critical** | Allows unauthenticated attackers to bypass login controls and reach restricted patient portal records via unsanitized SQL input. |
| **Weak PDF Encryption & Guessable Passwords** | **High** | Standard 128-bit RC4 PDF encryption paired with common/default passwords allows unauthorized reading of confidential medical lab reports. |
| **Sensitive Operational Note in PDF Metadata (`patient_report_3.pdf`)** | **Medium** | Embedding an internal migration path (`/XXXX`) in document metadata aids reconnaissance and chaining into higher-impact data exposure. |
| **Verbose PHP/SQL Error & Directory Listing Disclosure** | **Low–Medium** | Exposing `mysqli_query()` syntax errors, `PHP/8.2.36` version headers, and `/XXXX/` directory indexing leaks implementation details that assist attackers. |



## Recommendations and Remediation

1. **Remove Exposed Backups & Disable Directory Indexing:**
   * Immediately remove `mediroza_XXX_backup_20XX.sql` and any legacy migration files from web-accessible directories (store backups offline or in restricted, encrypted storage outside the web root).
   * Disable directory auto-indexing (`Options -Indexes` / web server equivalent) across the web server.
2. **Fix SQL Injection & Enforce Strong Authentication:**
   * Refactor authentication queries in `/patient/login.php` (and verify `/staff/login.php`) to use parameterized prepared statements instead of concatenating user input into `mysqli_query()`.
   * Enforce per-user authentication, authorization checks on `/patient/portal.php`, and strong password policies.
3. **Eliminate Guessable Passwords & Upgrade Document Protection:**
   * Stop using predictable or default passwords for protected reports and use strong, randomly generated per-document secrets delivered over a secure channel.
   * Consider stronger modern PDF encryption standards or authenticated portal access controls rather than relying on weak/guessable file passwords alone.
4. **Sanitize Document Metadata & Suppress Verbose Errors:**
   * Strip internal notes, paths, and operational comments (such as `/Comments` pointing to directory `/XXXX`) from generated PDFs before distribution.
   * Disable verbose SQL/PHP error display in production (`display_errors = Off` in PHP configuration) and log errors securely server-side instead.








## Author

* **Olakunle Odesanya** — Aspiring SOC Analyst
* **GitHub:** Lakunsin
* **LinkedIn:** https://www.linkedin.com/in/olakunle-o-04a51a257
