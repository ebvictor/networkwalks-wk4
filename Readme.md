NETWORKWALKS
PENETRATION TESTING
REPORT
Mediroza General Hospital
Batch B084  |  Week 4  |  Educational Security Assessment

Assessment target	https://medirozahospital.com
Assessment type	Web application and exposed-file security assessment
Prepared by	[Your full name]
Assessment period	[Insert assessment dates]
Report date	[Insert submission date]
Classification	Confidential – contains security findings; do not distribute publicly

Prepared with reference to the Networkwalks Mediroza General Hospital – Pentest Project Solution.

Document Control and Handling

This report documents the assessment workflow and findings described in the supplied Networkwalks solution guide. It is intended for the authorised project owner, assessor, and training reviewers. The assessment guide states that the target is authorised for security testing. 

This report does not independently certify that every test was repeated or that the live site currently has the same weaknesses.
The supplied SQL backup contains confidential staff and shareholder information, including personal identifiers and contact details. Those values are deliberately not reproduced in this report. Do not attach the raw SQL dump, unredacted staff records, patient documents, or recovered passwords to a public GitHub repository or public LinkedIn post.

1. Executive Summary

The assessment identified a connected chain of weaknesses affecting the Mediroza General Hospital web application and its publicly reachable files. The chain began with information disclosure through the login workflow, progressed to a SQL injection authentication bypass, and allowed access to three password-protected PDF reports. Weak PDF passwords were recoverable using wordlist-based password testing. Metadata in one unlocked PDF then revealed a clue pointing to an old server directory. That directory exposed a historical SQL database backup through directory listing.

The most serious issue is the publicly exposed database backup. The backup is not merely an old technical file: its contents include staff names, job titles, departments, email addresses, telephone numbers, national identification numbers, monthly salary information, joining dates, and shareholder names and ownership details. This creates a significant confidentiality and privacy risk. The SQL injection login bypass is also Critical because it defeats the intended authentication boundary and provides access to protected portal resources.

The solution guide records seven findings: username enumeration (Medium), SQL injection login bypass (Critical), access to encrypted PDFs after bypass (High), weak PDF passwords (High), sensitive PDF metadata (Medium), directory listing and forgotten backup exposure (Critical), and confidential staff/shareholder data in a plaintext SQL backup (Critical).

2. Objectives
Identify publicly discoverable paths and exposed application entry points.
Assess whether the patient portal login process discloses account information or permits authentication bypass.
Review the protection applied to downloadable PDF reports.
Examine document metadata for unintended disclosure of internal information.
Determine whether historical backup files are exposed through the web server.
Assess the business and privacy impact of the exposed information and recommend corrective actions.

3. Scope and Assessment Boundaries
Item	Description
Target	Mediroza General Hospital website: https://medirozahospital.com
Application area	Patient portal login and reports area, as identified in the solution guide
File exposure area	Old server directory and historical SQL backup, as identified in the solution guide
Assessment activities	Reconnaissance, login behaviour review, SQL injection validation, PDF access/password review, metadata review, exposed-file review

Out of scope / not evidenced	Internal network testing, production database modification, persistence, destructive testing, patient-record alteration, and proof of exploitation beyond the documented workflow

The guide describes an authorised educational assessment. Testing should remain within the written scope and approved time window. No data should be modified, deleted, redistributed, or accessed beyond what is necessary to demonstrate the finding.

4. Methodology and Work Performed

4.1 Reconnaissance and path discovery
The guide begins by reviewing the website's robots.txt file. The response listed /patient/, /staff/, and /old/ as disallowed paths. A robots.txt entry is not an access-control mechanism; it is a crawler instruction and should never be relied upon to hide confidential resources. The /patient/ path led to the patient login page, while /old/ later became relevant to the backup exposure finding.

4.2 Login behaviour and username enumeration
The login page returned different responses for an unrecognised username and a recognised account with an incorrect password. This behaviour disclosed whether a username existed. The guide classifies this as Medium severity because it assists account discovery and can make targeted attacks more effective. A secure application should return a generic authentication failure message regardless of whether the username or password was incorrect.

4.3 SQL injection and authentication bypass
The guide records that a single quotation mark in the username field caused a database syntax error to be displayed. This is evidence that user input was being incorporated into a database query unsafely and that internal database error details were being exposed. The guide then records a successful login bypass, after which the portal displayed three report files. This is a Critical finding because an unauthenticated or unauthorised user could cross the login boundary and reach protected content.

The report intentionally does not repeat the bypass string. The defensive significance is that authentication logic was alterable through crafted input. The underlying query construction must be corrected rather than attempting to block one specific input pattern.

4.4 PDF collection and password assessment

After the portal became accessible, the guide records that three PDF reports were available. Password-based encryption was assessed by extracting PDF password hashes and testing them against wordlists. The first two reports were recovered using the built-in common-password list. The third did not match that smaller list but was recovered using the larger JTR wordlist supplied for the exercise. The guide then describes creating an unlocked working copy of the third PDF so its metadata could be examined.
The result demonstrates that password protection alone is not an adequate security boundary when passwords are predictable. The recovered passwords are not reproduced in this report because they are credentials and are unnecessary for communicating the security impact.

4.5 Metadata review and backup discovery

The guide records that metadata in the third PDF contained an author value associated with an IT staff account and a comment indicating that a database backup had been moved to /old before a site migration. This information connected the document to the earlier robots.txt discovery. The guide then records that directory listing was enabled in /old/ and that a historical SQL backup file was visible and downloadable.

4.6 Database backup review

The SQL backup was a readable database export containing staff and shareholder tables. The staff table included identifying and employment information; the shareholder table included shareholder names, share percentages, shares held, and share class. The backup's age does not remove the risk: historical personal and corporate information remains sensitive and may still be useful for impersonation, social engineering, targeted phishing, fraud, or privacy abuse.

5. Findings Summary

ID	Finding	Location	Risk	Summary

F-01	Username enumeration	patient/login.php	Medium	Different login responses reveal whether an account name exists.

F-02	SQL injection authentication bypass	patient/login.php	Critical	Unsafe query handling permits authentication logic to be bypassed.

F-03	Protected PDF reports reachable after bypass	patient/reports/	High	The bypass exposed three report downloads that should have been access-controlled.

F-04	Weak PDF passwords	patient_report_*.pdf	High	Wordlist testing recovered passwords protecting the downloaded PDFs.

F-05	Sensitive PDF metadata	patient_report_3.pdf	Medium	Document metadata disclosed an internal username clue and a reference to a backup directory.

F-06	Directory listing and forgotten backup exposure	/old/	Critical	The web server listed files in an old directory and exposed a database backup.

F-07	Confidential staff and shareholder data in plaintext backup	/old/mediroza_db_backup_2019.sql	Critical	The downloadable SQL dump contained personal, salary, and ownership information.

6. Detailed Risk and Impact Analysis

6.1 Critical: SQL injection login bypass

The login form did not safely separate user-supplied input from SQL query logic. The observed database error disclosed implementation details, and the guide records a successful bypass into the portal. An attacker could potentially gain access to protected reports without valid credentials. Depending on the database account's privileges and the application's design, SQL injection can also create risks beyond the immediate login page. The exact extent of database access was not established by the supplied guide.

6.2 Critical: exposed database backup

The backup exposure is particularly serious because the file can be downloaded and read without the protections expected around a database. Staff information may enable targeted phishing, business email compromise attempts, impersonation, harassment, or identity fraud. Salary and shareholder information may also create internal confidentiality, competitive, governance, and reputational risks. National identification numbers and direct contact details increase the potential harm to individuals.

6.3 High: report access and weak PDF passwords

The report files became available following the login bypass. Passwords that can be recovered from common or supplied wordlists do not provide meaningful protection against an attacker who obtains the files. If the PDFs contain patient or other confidential information, the exposure could have serious privacy consequences. The supplied guide does not provide the contents of the three reports in the text available for this report, so no assumptions are made about the specific patient information they contain.

6.4 Medium: enumeration and metadata disclosure

Username enumeration makes it easier to identify valid accounts. Metadata can disclose internal usernames, software details, document history, and file locations. In this assessment, the metadata clue helped connect an exposed document to the forgotten backup directory. These issues are meaningful because they support the larger attack chain.

7. Attack Path / Relationship Between Findings

The documented sequence shows how individually preventable weaknesses combined into a larger compromise path:

Robots.txt disclosed the existence of application and legacy paths.

The patient login page disclosed valid usernames through inconsistent error messages.

Unsafe SQL query handling exposed a database error and enabled the documented login bypass.

The authenticated portal view exposed three downloadable PDF reports.

Weak PDF passwords allowed the reports to be opened and their metadata inspected.

PDF metadata pointed to the old backup directory, reinforcing the earlier /old/ discovery.

Directory listing exposed a historical SQL backup containing staff and shareholder information.

This chain demonstrates why remediation must address the root causes and the exposed data, not just the individual URLs. Removing the old backup alone would not fix the SQL injection; fixing the login alone would not make a publicly accessible backup safe.

8. Recommendations and Remediation Plan

Priority / Area	Recommended action

Immediate – remove exposed backup	Remove the SQL backup and any copies from the public web directory. Store backups outside the web root 

in access-controlled storage. Restrict access by least privilege, require strong authentication, and encrypt backups at rest. Check web-
server caches, mirrors, deployment artefacts, and backups for additional copies.

Immediate – contain potential data exposure	Treat the backup as potentially disclosed. Preserve relevant logs and evidence, restrict access to the file, and have the system owner and privacy/legal team assess notification obligations under applicable law and policy. Do not circulate the dump during remediation.

Immediate – disable directory listing	Disable directory indexing at the web-server level and ensure every sensitive route requires server-side authorisation. Return a safe 403/404 response for unauthorised access. Do not rely on robots.txt to protect files.

Critical – fix SQL injection	Replace dynamically concatenated SQL with parameterised queries or prepared statements throughout the application. Validate input using allowlists where appropriate, use least-privileged database accounts, and ensure database errors are logged privately rather than returned to users.

High – strengthen authentication	Use generic login failure messages, implement rate limiting and monitoring for repeated failures, apply secure password hashing, enable multi-factor authentication for privileged accounts, and review existing accounts for weak or unused credentials.

High – protect report downloads	Keep sensitive PDFs outside the public web root or serve them through an authenticated download handler that verifies the user's authorisation for each file. Do not treat an unguessable URL or PDF password as a substitute for access control.

High – improve PDF password policy	Avoid predictable or shared passwords. Where file-level encryption is necessary, use long, unique, randomly generated passphrases and deliver them through a separate secure channel. Prefer controlled authenticated access to files over password-protected public downloads.

Medium – sanitise document metadata	Remove unnecessary author, comments, internal paths, usernames, and other metadata before external distribution. Add metadata sanitisation to document-generation and publishing workflows, and verify the output before release.

Ongoing – secrets and data governance	Classify personal, payroll, shareholder, and patient information. Limit collection and retention, restrict access by role, encrypt sensitive data, maintain audit trails, and securely dispose of obsolete exports.

Ongoing – security testing	Perform a code-level review of authentication and database access, run a retest after fixes, scan for other exposed backups and directory listings, and add security checks to deployment pipelines.

9. Suggested Remediation Priorities

Priority	Recommended timeframe	Actions
P0 – Emergency	Immediately / same day	Remove public backup exposure; disable directory listing; restrict report and backup access; preserve logs; initiate data exposure assessment.

P1 – Critical	As soon as possible	Fix SQL injection with prepared statements; review database privileges; invalidate any exposed credentials or secrets if applicable.

P2 – High	Within 7–14 days	Repair report authorisation; improve password controls; review authentication, rate limiting, and MFA for privileged accounts.

P3 – Medium	Within 30 days	Standardise login errors; sanitise PDF metadata; improve retention and secure document publishing.

P4 – Continuous	Ongoing	Conduct retesting, code review, monitoring, staff awareness, and periodic backup exposure checks.

10. Evidence Register – Five Screenshot Slots

Insert your own screenshots in the five spaces below. Capture only the minimum evidence needed to demonstrate each finding. Before submission, blur or crop personal identifiers, phone numbers, email addresses, national ID numbers, patient names, medical details, live passwords, session cookies, and any other secrets. Do not include the raw SQL rows in screenshots.

Evidence 1: Reconnaissance and login behaviour
Screenshot to insert: A screenshot showing the relevant robots.txt path discovery and/or the two different login error responses.
[ INSERT SCREENSHOT 1 HERE ]

Evidence purpose: Supports the discovery of the patient portal and the username-enumeration finding. Avoid showing real passwords or unnecessary account details.
Caption: Figure 1. Reconnaissance and login behaviour.

Evidence 2: SQL injection validation and portal access
Screenshot to insert: A screenshot of the database error evidence and the resulting portal page showing that the report area became accessible. Redact session identifiers and any sensitive report details.
[ INSERT SCREENSHOT 2 HERE ]

Evidence purpose: Demonstrates the authentication weakness and the resulting access-control impact. Keep the screenshot focused on the application response.
Caption: Figure 2. SQL injection validation and portal access.

Evidence 3: Three PDF reports collected
Screenshot to insert: A screenshot of the authorised portal report listing or the downloaded file list showing patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.
[ INSERT SCREENSHOT 3 HERE ]

Evidence purpose: Documents the three report files made available through the portal. Do not display report contents or patient-identifying information.
Caption: Figure 3. Three PDF reports collected.

Evidence 4: PDF hash assessment and password recovery
Screenshot to insert: A screenshot of the hash-calculator/cracking results showing that the files were recoverable, with the actual recovered passwords masked.
[ INSERT SCREENSHOT 4 HERE ]

Evidence purpose: Supports the weak-PDF-password finding while avoiding disclosure of working passwords in the report.
Caption: Figure 4. PDF hash assessment and password recovery.

Evidence 5: Metadata clue and exposed SQL backup
Screenshot to insert: A screenshot of the relevant PDF metadata clue and a separate view of the /old/ directory listing showing the backup filename. If one image cannot show both clearly, use a carefully composed evidence page with two cropped images.
[ INSERT SCREENSHOT 5 HERE ]

Evidence purpose: Connects the metadata disclosure to the exposed backup directory. Do not show or attach the SQL dump contents or any staff personal data.
Caption: Figure 5. Metadata clue and exposed SQL backup.

11. Limitations and Notes

This report is based on the supplied five-page Networkwalks solution guide and the SQL excerpt shared for interpretation. It does not claim an independent retest of the live target.

The solution guide documents the three PDF filenames and password-testing outcomes, but the actual PDF contents were not provided for this report. Their contents and any patient-data exposure therefore remain unverified here.

The SQL excerpt demonstrates the types of staff and shareholder data present in the backup. Personal identifiers and direct contact details are intentionally omitted from this report.

The guide identifies the SQL injection bypass and backup exposure as Critical. A formal production risk rating should be confirmed by the system owner using business impact, likelihood, and applicable organisational risk criteria.

No attempt should be made to modify production records, access unrelated accounts, download additional sensitive data, or test beyond the written authorisation.

12. Conclusion

The assessment demonstrates a serious breakdown in layered security. A login implementation vulnerable to SQL injection, weakly protected downloadable reports, metadata disclosure, directory listing, and a publicly reachable historical database backup combined to expose information that should have remained confidential. The exposed SQL backup is especially concerning because it contains identifiable staff and shareholder information, including national identification numbers and salary details.
The hospital should treat the exposed backup and authentication bypass as urgent incidents, remove public access to the backup, disable directory listing, and remediate SQL injection using prepared statements. It should then review report access controls, password practices, document metadata, and backup-handling procedures. A controlled retest should confirm that each weakness has been corrected and that the attack path can no longer be reproduced within the authorised scope.

13. Reference
Networkwalks, “Mediroza General Hospital – Pentest Project Solution,” Batch B08, Week 4, Confidential, 5 pages. The guide provides the assessment sequence, recorded outcomes, findings summary, and baseline remediation recommendations.

END OF REPORT
