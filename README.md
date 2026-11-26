
# Wk4-Penetration-Testing-Project
COMPREHENSIVE TECHNICAL SECURITY ASSESSMENT
Security Assessment & Evidence Findings Report
Target Organisation: Mediroza General Hospital (medirozahospital.com)


Target Domain & Infrastructure
medirozahospital.com (199.188.201.16 / server274-1.web-hosting.com)
Organisation Location
14 Cedar Avenue, Johannesburg, South Africa | Tel: +27 11 555 0100
Assessment Window
22 – 26 November 2026 (Reconnaissance, Portal & Evidence Review)
Report Date & Classification
26 November 2026  |  CONFIDENTIAL — Authorised Assessment Use
Sources Synthesised
Baseline Assessment Report (Phoenix) & 9 Visual Evidence Screenshots


DATA HANDLING & PRIVACY PROTECTION NOTICE
The supplied assessment evidence contains sensitive database backup records (staff compensation, national identifiers, and shareholder ownership) as well as patient pathology laboratory reports. To uphold data privacy and responsible disclosure standards, this report redacts personal identifiers, individual salaries, and confidential clinical test values. Raw evidence files must not be redistributed and should be stored exclusively in an approved, access-controlled repository while system owners are notified via authorised channels.


1.  Executive Summary
This report consolidates technical findings from the security assessment of Mediroza General Hospital (medirozahospital.com), integrating passive reconnaissance outputs with visual evidence captured from the web portal, directory listings, database backup excerpts, and encrypted patient laboratory reports.
The assessment identified multiple critical and high-severity vulnerabilities that expose highly sensitive organisational, financial, and clinical data:
Critical — Publicly Addressable SQL Database Backup: An SQL dump file (mediroza_db_backup_2019.sql) located in a legacy web path contains the mediroza_hr database, exposing 30 staff records (names, roles, salaries, contact details, national IDs) and 10 shareholder records (names, share counts, ownership percentages, and share classes).
Critical — Weak PDF Encryption on Patient Pathology Reports: Encrypted PDF pathology reports hosted via the patient portal (/patient/) rely on legacy 128-bit RC4/MD5 encryption and trivial dictionary passwords (such as '123456' and 'password'), enabling rapid offline password cracking and full disclosure of Personally Identifiable Information (PII) and Protected Health Information (PHI).
High — Unauthenticated Directory Indexing & Error Log Exposure: Public auto-indexing is enabled on both /staff/ and /patient/ directories, exposing internal PHP application endpoints (login.php, logout.php, portal.php, download.php), a /reports/ subfolder, and a ~251 KB error_log file updated on 25 November 2026.
Medium / Low — Network Attack Surface & DNS Hardening: Eleven externally reachable TCP ports (including clear-text-capable FTP, POP3, and IMAP services) and unsigned DNSSEC records expand the external attack surface and warrant access restrictions and protocol hardening.
While the collected evidence confirms severe exposure vectors and cryptographic weaknesses, it does not establish whether external threat actors previously downloaded the exposed files or compromised live production systems. Immediate containment, credential/encryption remediation, and server log forensics are strongly recommended.
2.  Scope, Objectives & Methodology
The review targeted medirozahospital.com and its resolved shared-hosting infrastructure (199.188.201.16) to evaluate external visibility, web-server access controls, and data protection mechanisms. All findings are derived from authorised passive lookups, non-destructive service enumeration, and supplied evidence artifacts.
Assessment Method
Tool / Artifact Source
Scope & Evidence Purpose
Domain & DNS Recon
WHOIS, dig
Verified registrar (NameCheap), registration dates, nameservers, DNSSEC status, A/MX/TXT/PTR records.
Subdomain Discovery
Subfinder
Enumerated publicly resolvable subdomains (www and heartpatient).
Port & Service Scan
Nmap (Top 100 TCP)
Identified 11 open TCP ports and 89 filtered ports using conservative timing.
HTTP / Tech Profiling
curl, WhatWeb
Evaluated HTTP-to-HTTPS 301 redirects, HTTP/2 200 responses, LiteSpeed server headers, and 403 behavior.
Web Directory Inspection
Browser Screenshot & HTML
Inspected exposed directory index of /patient/ (showing reports/, PHP scripts, and 251 KB error_log) and /staff/.
Database Backup Audit
SQL Dump Screenshot & Excerpt
Reviewed mediroza_db_backup_2019.sql schema and row counts for staff and shareholders tables.
Portal & Report Access
Patient Portal Screenshot
Reviewed 'My lab reports' portal UI listing encrypted PDF pathology reports for three patients.
Cryptographic Audit
PDF Hash & Cracker Screenshots
Evaluated PDF encryption strength (PDF R3 / 128-bit RC4 + MD5) and dictionary attack susceptibility.

3.  Detailed Technical Findings & Visual Evidence
3.1 Critical: SQL Database Backup Exposure (HR & Shareholder Records)
A publicly addressable SQL backup file (mediroza_db_backup_2019.sql) was identified within a legacy directory path on the web server. Inspection of the SQL dump excerpt reveals the schema and table contents for the mediroza_hr database, including both staff and shareholders tables.
Staff Table Exposure (30 Records): Contains employee names, job titles, departments, corporate/personal email addresses, telephone numbers, national identifiers, monthly salary figures, and joining dates.
Shareholder Table Exposure (10 Records): Reveals full shareholder names (individuals, medical practitioners, holding companies, and family trusts), exact ownership percentages totaling 100%, share counts (40,000 to 180,000 shares), and share classes (Ordinary and Preferential).
Timeline Anomaly & Integrity Caveat: SQL header comments indicate a dump creation date of 27 August 2019, whereas WHOIS records show medirozahospital.com was registered on 14 August 2026. System owners must investigate whether legacy production data was migrated onto a newly registered domain or whether staging/test datasets were inadvertently deployed to a public web root.
3.2 Critical: Weak PDF Encryption & Patient Pathology Report Disclosure
Visual evidence from the patient web portal (https://www.medirozahospital.com/patient/...) shows the 'My lab reports' interface, which serves downloadable PDF pathology reports protected by laboratory-issued passwords. Cryptographic analysis of the extracted PDF hashes demonstrates severe encryption weaknesses:
Outdated Cryptographic Standard: The PDF files utilise PDF Revision 3 (R3) with 128-bit RC4 encryption and MD5 key derivation ($pdf$2*3*128*...), a legacy algorithm vulnerable to high-speed offline brute-force and dictionary attacks.
Trivial Dictionary Passwords: Offline dictionary auditing against the extracted PDF hashes cracked two patient report passwords almost instantaneously—recovering '123456' on the first wordlist attempt (1/100) and 'password' on the second attempt (2/100). A third test hash yielded '!@#$%^&' after 3,546 attempts.
Confirmed Clinical PHI Disclosure: Unlocking the three pathology reports (Lab Refs LR-2024-1187, LR-2024-1192, and LR-2024-1205, dated 4–6 November 2024) exposes full patient names, patient IDs (MG-P-10231, MG-P-10244, MG-P-10258), dates of birth, genders, referring physicians, specimen types, and diagnostic laboratory panels (haematology, lipid profiles, endocrine/vitamin markers, and glucose/renal results).
3.3 High: Unauthenticated Directory Indexing & Error Log Exposure
Web server directory auto-indexing is enabled on both the /patient/ and /staff/ paths, allowing any unauthenticated visitor to enumerate internal application files and subdirectories.
Patient Directory (/patient/) Exposure: The captured index page (Figure 5) reveals a /reports/ subdirectory alongside core PHP scripts (download.php, login.php, logout.php, portal.php) dated 4 September 2026, as well as an active error_log file modified on 25 November 2026 at 13:56 with a file size of approximately 251 KB.
Staff Directory (/staff/) Exposure: Auto-indexing on /staff/ exposes login.php and confirms the directory structure of internal staff portals.
Security Impact: Exposing download.php and /reports/ facilitates direct object reference (IDOR) or unauthenticated file retrieval testing, while publicly accessible PHP error_log files frequently leak absolute filesystem paths, database connection errors, stack traces, and session identifiers.
3.4 Medium / Low: Network Attack Surface, Web Server & DNS Configuration
External reconnaissance established the broader infrastructure footprint of medirozahospital.com:
Domain Registration & DNS Configuration: Registered via NameCheap, Inc. (created 14 August 2026, expires 14 August 2027) using privacy-protected WHOIS contacts and NameCheap hosting nameservers (dns1/dns2.namecheaphosting.com). The domain resolves to 199.188.201.16 (PTR: server274-1.web-hosting.com), has three MX records, uses a soft-fail SPF record (~all), lacks an AAAA record, and has DNSSEC unsigned.
Subdomain Enumeration: Subfinder identified two subdomains: www.medirozahospital.com and heartpatient.medirozahospital.com. The heartpatient subdomain represents a specialised clinical portal that requires ownership verification and dedicated access-control testing.
Externally Reachable TCP Ports: An Nmap top-100 TCP scan identified 11 open ports: 21 (FTP), 26 (rsftp), 53 (DNS), 80 (HTTP), 110 (POP3), 143 (IMAP), 443 (HTTPS), 465 (SMTPS), 587 (Submission), 993 (IMAPS), and 995 (POP3S), with 89 ports filtered. Clear-text-capable protocols (ports 21, 110, 143) risk credential interception if unencrypted logins are permitted.
HTTP/HTTPS & Web Server Behaviour: Port 80 issues a 301 redirect to HTTPS (HTTP/2 200) running on LiteSpeed. Automated WhatWeb probes triggered a 403 Forbidden response, indicating partial user-agent or WAF filtering that does not block standard browser access to directory indexes.
4.  Consolidated Findings Register & Risk Matrix
Severity ratings below reflect qualitative risk based on data sensitivity (PII, PHI, financial/shareholder records), ease of exploitation, and confirmed exposure in the supplied artifacts.
ID
Finding Title & Evidence Source
Severity
Primary Remediation Action
F-01
Public SQL Backup Exposure (mediroza_db_backup_2019.sql) exposing 30 HR & 10 shareholder records
CRITICAL
Remove SQL file from web root immediately; audit access logs for downloads; execute breach-response protocol.
F-02
Weak PDF Encryption (128-bit RC4/MD5) & Trivial Passwords ('123456', 'password') on Patient Lab Reports
CRITICAL
Migrate to AES-256 PDF encryption; enforce high-entropy random passwords; rotate all issued patient report files.
F-03
Unauthenticated Directory Indexing Enabled on /patient/ and /staff/ Paths
HIGH
Disable auto-indexing globally (Options -Indexes); enforce authentication on all portal directories and endpoints.
F-04
Publicly Accessible PHP error_log (~251 KB) in /patient/ Directory
HIGH
Delete error_log from web root; configure PHP to log errors outside public_html; block *.log access via web server rules.
F-05
Unverified Subdomain Attack Surface (heartpatient.medirozahospital.com)
MEDIUM
Verify ownership, SSL/TLS posture, and authentication controls on heartpatient.medirozahospital.com.
F-06
Externally Reachable Clear-Text-Capable Mail & FTP Services (Ports 21, 110, 143)
MEDIUM
Disable legacy FTP/POP3/IMAP or enforce mandatory TLS (FTPS/SFTP, IMAPS, POP3S); restrict admin ports by IP.
F-07
Unsigned DNSSEC & Soft-Fail SPF Policy (~all)
LOW
Enable DNSSEC via registrar/DNS host; tighten SPF to hard-fail (-all) and implement DKIM and DMARC.

5.  Prioritised Remediation Roadmap
Phase 1: Immediate Containment (0 – 24 Hours)
1. Purge Exposed Database Backups: Remove mediroza_db_backup_2019.sql and any other .sql, .bak, .zip, or .tar.gz archives from all public web directories. Preserve an encrypted forensic copy offline prior to deletion.
2. Disable Directory Indexing & Secure Logs: Add 'Options -Indexes' to the root .htaccess / LiteSpeed virtual host configuration. Immediately delete /patient/error_log and reconfigure PHP error_log directives to write to a non-public system path.
3. Revoke & Re-Encrypt Patient Pathology Reports: Temporarily restrict access to /patient/reports/ and download.php until all patient PDFs are re-generated using AES-256 encryption and unique, cryptographically random passwords (minimum 12+ alphanumeric/special characters) delivered out-of-band.
Phase 2: Short-Term Hardening & Forensic Investigation (1 – 7 Days)
4. Access Log Forensics & Breach Assessment: Inspect LiteSpeed access logs for historical GET requests targeting mediroza_db_backup_2019.sql, /patient/error_log, and /patient/reports/. If unauthorised downloads are identified, initiate statutory breach notifications under applicable data protection regulations (e.g., POPIA in South Africa).
5. Application & Endpoint Security Review: Audit download.php, portal.php, and login.php to enforce strict session-based authorisation checks (preventing direct URL downloads of patient PDFs without an authenticated session matching the patient ID).
6. Investigate Data Provenance Anomaly: Reconcile the 2019 SQL backup timestamp against the August 2026 domain registration date to ensure no legacy staging databases remain exposed across any virtual hosts.
Phase 3: Infrastructure & Ongoing Governance (7 – 30 Days)
7. Harden Network Services & Mail Security: Disable plaintext FTP (port 21), POP3 (port 110), and IMAP (port 143) in favour of SFTP/FTPS, POP3S (995), and IMAPS (993). Configure SPF (-all), DKIM, DMARC, and DNSSEC.
8. Subdomain Audit & Verification Retest: Conduct an authorised security review of heartpatient.medirozahospital.com and perform a post-remediation external scan to verify closure of all critical and high findings.
6.  Assessment Limitations & Conclusion
Limitations: This assessment relies strictly on supplied reconnaissance outputs, SQL dump excerpts, and nine visual screenshots captured between 22 and 26 November 2026. No authenticated penetration testing, source-code auditing, UDP port scanning, or server-side configuration inspection was performed. Consequently, findings confirm the presence of exposed files and cryptographic flaws but cannot independently verify whether external parties previously accessed the exposed data.
Conclusion: Mediroza General Hospital faces acute confidentiality and regulatory compliance risks stemming from a publicly exposed HR/shareholder database backup, unauthenticated directory listings, an exposed error log, and trivially crackable patient pathology PDFs. Executing Phase 1 containment actions immediately—followed by forensic log review and cryptographic remediation—will substantially reduce the organisation's external risk posture.
