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

