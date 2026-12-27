# Linux HTTP Service Investigation

An academic cybersecurity lab project documenting authorized HTTP service enumeration, security observations, a narrowly scoped configuration improvement, and post-change verification on an isolated Linux web server.

## Project overview

| | |
|---|---|
| Environment | Kali Linux, Metasploitable 2, VirtualBox isolated network |
| Target service | HTTP, TCP port 80 |
| Tools | Nmap, curl, Firefox, Apache administration utilities |
| Approach | Non-destructive enumeration followed by instructor-approved WebDAV remediation |
| Test date | December 2026 |

## Findings and outcomes

| ID | Finding | Severity | Outcome |
|---|---|---|---|
| F-01 | Apache and PHP version disclosures | Low / Informational | Observed; hardening recommended |
| F-02 | Directory indexing enabled on `/dav/` | Low | Remediated for the tested path; before/after evidence supplied |
| F-03 | Selected browser security headers not observed | Informational / Low | Observed on the tested homepage; hardening recommended |

### Remediation verification

| Check | Before | After |
|---|---|---|
| `GET /dav/` | HTTP 200 OK; directory index showed only Parent Directory | HTTP 403 Forbidden |
| Homepage | HTTP 200 OK | HTTP 200 OK (HEAD check) |

See the [before-change response](evidence/outputs/08_WebDAV_Before_Headers.txt), [after-change response](evidence/outputs/10_WebDAV_After_Headers.txt), and [homepage verification](evidence/outputs/12_Homepage_After_Fix.txt). The results show directory listing was no longer publicly accessible at the tested path and the homepage remained responsive. No sensitive files were exposed in the observed listing. No exploitation or authentication bypass was performed.

## Portfolio contents

- [Sanitized technical report (PDF)](reports/HTTP_Security_Assessment.pdf) — scope, methodology, findings, remediation, verification and limitations.
- [Technical report (Markdown)](reports/HTTP_Security_Assessment.md) — readable directly on GitHub.
- [Evidence index](evidence/README.md) — source provenance, 13 captured output files, 7 original screenshots, and limitations.

## Skills demonstrated

- Linux and HTTP service enumeration
- Nmap service detection and HTTP scripts
- HTTP response and header analysis using curl
- Security finding classification and documentation
- Scoped Apache configuration remediation, backup, and verification
- Ethical testing boundaries and evidence handling

## Evidence and limitations

This is a sanitized adaptation of the original academic report, not a new assessment. The included captures support the reported before/after HTTP results. Thirteen saved response/scan files and seven original screenshots are included. The virtual NIC MAC address is redacted in two logs; the original submission copy of the homepage body omits default login details. The exact Apache directive, syntax-check output and snapshot record remain unavailable. No missing evidence was recreated.

Only an intentionally vulnerable, isolated lab was assessed. Do not run these checks against systems without authorization.
