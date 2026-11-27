# Week 4 — Mediroza General Hospital Penetration Test

**Student:** Bwalya Adrian Mange
**Target:** `medirozahospital.com` (authorised black-box pentest, NetworkWalks training exercise)
**Full report:** see `Mediroza_Pentest_Report.docx` in this repo for the complete write-up (executive summary, methodology, risk ratings, recommendations). This README is the evidence index.

## Flags / Deliverables Summary

| Milestone | Result |
|---|---|
| M1 — Initial Access | SQL injection auth bypass (`admin'--`) on `/patient/login.php`; 3 confidential patient PDFs retrieved |
| M2 — Data Extraction | All 3 PDFs decrypted via `pdfcrack` (John failed on all 3): `123456`, `password`, `!@#$%^&` |
| M3 — Critical Data Exposure | `mediroza_db_backup_2019.sql` recovered from `/old/` — 30 staff salary records + 10 shareholder records |
| M4 — Reporting | `Mediroza_Pentest_Report.docx` |

**Note on sensitive data:** the staff/shareholder backup contains real-format national ID numbers and salaries. Raw tables are **not** included in this repo — only a redacted 3-row sample (IDs blacked out) appears in the report, per NetworkWalks' own guidance.

---

## M1 — Reconnaissance

| Screenshot | Shows |
|---|---|
| `screenshots/m1-01-whois-1.png` | WHOIS — domain registered Aug 2026, privacy-protected |
| `screenshots/m1-02-whois-2.png` | WHOIS (cont.) |
| `screenshots/m1-03-whois-3.png` | WHOIS (cont.) — nameservers |
| `screenshots/m1-04-whatweb.png` | WhatWeb — LiteSpeed, 403 on bare domain/homepage |
| `screenshots/m1-05-nslookup.png` | nslookup — resolves to 199.188.201.16 |
| `screenshots/m1-06-dnsrecon.png` | dnsrecon — MX/SRV records |
| `screenshots/m1-07-curl-headers.png` | curl -I — security headers, CSP nonce |
| `screenshots/m1-08-robots-blocked-curl.png` | curl on /robots.txt — blocked, returns obfuscated JS (bot challenge) |
| `screenshots/m1-09-homepage.png` | Homepage in real browser (bot challenge doesn't block normal browsing) |
| `screenshots/m1-10-robots-browser.png` | Real robots.txt — discloses `/patient/`, `/staff/`, `/old/` |
| `screenshots/m1-11-sitemap-browser.png` | sitemap.xml — only 4 public pages, confirms hidden paths aren't indexed |

## M1 — Directory Discovery

| Screenshot | Shows |
|---|---|
| `screenshots/m1-12-old-dir-listing.png` | `/old/` — directory listing exposes `mediroza_db_backup_2019.sql` |
| `screenshots/m1-13-staff-dir-listing.png` | `/staff/` — directory listing exposes `login.php` |
| `screenshots/m1-14-patient-dir-listing.png` | `/patient/` — directory listing exposes login.php, portal.php, download.php, error_log, reports/ |
| `screenshots/m1-25-staff-login-page.png` | Staff login page (tested, not pursued once patient-portal bypass succeeded) |

## M1 — SQL Injection / Authentication Bypass

| Screenshot | Shows |
|---|---|
| `screenshots/m1-15-sqli-baseline-error.png` | Baseline — single quote (`'`) triggers raw MySQL syntax error |
| `screenshots/m1-16-sqli-or-incorrect-password.png` | `admin` / `' OR '1'='1'#` → "Incorrect password", no SQL error |
| `screenshots/m1-17-sqli-username-not-found.png` | `patient` / same payload → "Username not found" (confirms `admin` is real, `patient` isn't) |
| `screenshots/m1-18-sqli-extractvalue.png` | `extractvalue()` error payload in password field → still clean rejection (password never reaches SQL) |
| `screenshots/m1-19-sqli-orderby1.png` | `' ORDER BY 1-- -` test |
| `screenshots/m1-20-sqli-orderby9.png` | `' ORDER BY 9-- -` test — identical generic error (rules out column-count theory) |
| `screenshots/m1-21-sqli-parenthesis-test.png` | Parenthesis-closing theory test — ruled out |
| `screenshots/m1-22-sqli-or-parenthesis-test.png` | Second parenthesis variant — also ruled out |
| `screenshots/m1-23-admin-bypass-success.png` | **The successful bypass:** `admin'--` / any password → authenticated, no error |
| `screenshots/m1-24-portal-3-reports.png` | Authenticated portal — all 3 confidential patient reports listed (M1 deliverable met) |

## M2 — Cracking the 3 Patient PDFs

| Screenshot | Shows |
|---|---|
| `screenshots/m2-01-ls-patient-reports.png` | 3 downloaded reports confirmed |
| `screenshots/m2-02-mv-commands.png` | Files organised into working folder |
| `screenshots/m2-03-pdf2john-hash-extraction.png` | Hashes extracted for all 3 (`$pdf$2*3*128...`) |
| `screenshots/m2-04-john-fails-all-three.png` | John the Ripper fails on all 3 ("No password hashes loaded") despite PDF format being supported |
| `screenshots/m2-05-pdfcrack-success.png` | **pdfcrack succeeds on all 3** — passwords `123456`, `password`, `!@#$%^&` |
| `screenshots/m2-06-report1-redacted.png` | patient_report_1.pdf opened (password `123456`) — name/ID/DOB redacted |
| `screenshots/m2-07-report2-redacted.png` | patient_report_2.pdf opened (password `password`) — name/ID/DOB redacted |
| `screenshots/m2-08-report3-redacted.png` | patient_report_3.pdf opened (password `!@#$%^&`) — name/ID/DOB redacted |

## M3 — Critical Data Exposure

Covered by `m1-12-old-dir-listing.png` above (the discovery) plus the redacted staff/shareholder tables in the full report. Raw `.sql` file and unredacted tables are intentionally **not** published here.

---

## How to use this repo

1. Place all screenshots listed above into a `screenshots/` folder at the repo root, using **exactly** these filenames.
2. Keep `Mediroza_Pentest_Report.docx` at the repo root (or linked from here).
3. This README renders the evidence index directly; the `.docx` has the full narrative report.
