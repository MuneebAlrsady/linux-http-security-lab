# Linux HTTP Service Investigation
## Sanitized technical report

**Assessment type:** Academic ethical hacking mini-project; individual contribution  
**Assessment period:** December 2026  
**Environment:** Isolated VirtualBox lab, Kali Linux and Metasploitable 2  
**Scope:** HTTP on TCP port 80 and specified public pages

## 1. Executive summary

The investigation identified an HTTP service on port 80 with an Apache 2.2.8 (Ubuntu) DAV/2 banner and reviewed its public web resources and response headers. Three low or informational security observations were recorded: server and PHP version disclosure, directory indexing under `/dav/`, and selected browser security headers not observed on the homepage response.

An instructor-approved, limited configuration change addressed the WebDAV directory-indexing weakness. The supplied before/after HTTP captures corroborate a change from HTTP 200 OK with a directory listing to HTTP 403 Forbidden at `/dav/`, while the homepage continued to return HTTP 200 OK. No exploitation, sensitive file exposure, or compromise was demonstrated. The remaining findings were recommendations, not confirmed fixes.

## 2. Scope and ethical boundaries

- Target: Metasploitable 2 on a private, isolated VirtualBox network; testing machine: Kali Linux.
- Initial investigation: authorized, non-destructive testing restricted to TCP port 80 and specified public HTTP resources.
- No password guessing, injection, exploitation, denial-of-service testing, authentication bypass, or private-file access.
- No configuration changes during initial enumeration; the later change was specifically approved and restricted to `/dav/`.
- Commands below use the original private lab target address, which also appears in the retained screenshots. It is not a public target.

## 3. Methodology and observations

### 3.1 Reachability and service detection

The report records successful connectivity testing with `ping -c 4 192.168.56.20`, followed by `nmap -sV -p 80 192.168.56.20`. The supplied Nmap output confirms TCP port 80 as open, HTTP, with service banner `Apache httpd 2.2.8 (Ubuntu) DAV/2`. A banner does not independently establish patch status or exploitability.

### 3.2 Public pages and response headers

The Metasploitable 2 homepage loaded in Firefox; the reported page title was `Metasploitable2 - Linux`. It linked to TWiki, phpMyAdmin, Mutillidae, DVWA and WebDAV. Only TWiki and WebDAV were reviewed beyond the homepage. The public TWiki page returned HTTP 200 OK in the saved response; no login or private content access was attempted.

A homepage HEAD request (`curl -I http://192.168.56.20/`) returned the following selected lines, also visible in the embedded screenshot:

```text
HTTP/1.1 200 OK
Server: Apache/2.2.8 (Ubuntu) DAV/2
X-Powered-By: PHP/5.2.4-2ubuntu5.10
Content-Type: text/html
```

### 3.3 WebDAV directory page

The saved HTTP headers show HTTP 200 OK for `/dav/`. The browser screenshot shows “Index of /dav” with only “Parent Directory”; no child files or folders were displayed. The saved HTML body confirms this listing. Indexing was enabled, but sensitive-file exposure was not demonstrated.

### 3.4 Browser security headers

The filtered homepage response displayed the HTTP status, Server and X-Powered-By headers. X-Frame-Options, X-Content-Type-Options, Content-Security-Policy and Strict-Transport-Security were not observed in that response. HSTS is normally relevant to HTTPS; the target was accessed using HTTP. No site-wide conclusion or exploitable vulnerability is established by this check.

### 3.5 HTTP scripts

The saved Nmap output records scripts `http-title`, `http-server-header` and `http-methods`. They reported the page title, server banner and advertised methods: GET, HEAD, POST and OPTIONS. POST and OPTIONS alone are not vulnerabilities. No write or modification request was sent.

## 4. Security findings

| ID | Severity | Classification / evidence | Recommendation |
|---|---|---|---|
| F-01 | Low / Informational | Information disclosure: Apache and PHP version banners in homepage response and Nmap server-header check. Banners do not prove exploitability. | Reduce unnecessary version details where practical; maintain supported software. |
| F-02 | Low | Confirmed configuration weakness: HTTP 200 OK with an index at `/dav/`. Only Parent Directory visible; no sensitive files shown. | Disable unnecessary directory indexing; restrict WebDAV access to intended users and resources. |
| F-03 | Informational / Low | Hardening observation: X-Frame-Options, X-Content-Type-Options and Content-Security-Policy not observed on tested homepage response. | Review appropriate header values and test application compatibility. |

## 5. Approved remediation and verification

With instructor approval, the investigator created a VM snapshot, backed up the Apache site configuration, and made a limited change to address directory indexing for `/dav/`. The exact edited directive or configuration contents were not recorded in the source report. The following commands are listed there (not newly executed):

```bash
sudo cp -p /etc/apache2/sites-available/default /etc/apache2/sites-available/default.bak-before-dav-fix
sudo apache2ctl configtest
sudo /etc/init.d/apache2 reload
curl -i http://192.168.56.20/dav/
curl -I http://192.168.56.20/
```

The source lists a configuration syntax check and service reload but does not provide the syntax-check output in the supplied document.

| Verification check | Recorded before | Recorded after |
|---|---|---|
| GET `/dav/` | HTTP 200 OK; “Index of /dav”; only Parent Directory | HTTP 403 Forbidden |
| Homepage response | HTTP 200 OK | HTTP 200 OK (HEAD) |

**Interpretation:** the tested directory listing was no longer publicly accessible and the homepage remained responsive. The supplied response files and screenshots corroborate this scoped outcome; they are not evidence that all WebDAV operations or website routes were tested. No other remediation was documented as complete.

**Evidence boundary:** the supplied before/after header and body files, and original Task 4 screenshots, corroborate the recorded results. The HTTP response dates are 4 December 2026; screenshot timestamps represent later verification requests. The exact Apache edit, syntax-check output, backup verification and snapshot record were not supplied. No tests were re-run.

## 6. Limitations

- Only HTTP on TCP port 80 and the public resources described above were investigated.
- No exploitation, injection, authentication testing or password guessing was performed.
- The directory listing displayed only a parent directory; sensitive-file disclosure was not demonstrated.
- Header observations apply only to the response examined. No HTTPS/HSTS validation or site-wide header review was performed.
- Banner versions are self-reported, not proof of patch status.
- The exact remediation configuration, backup verification, snapshot record and syntax-check output are unavailable. Functional verification was limited to the tested path and homepage response; required WebDAV operations were not tested.
- No claim is made that F-01 or F-03 was remediated.

## 7. Evidence and references

See the [evidence index](../evidence/README.md) for the command log, included original screenshots, saved outputs, redactions and missing artifacts. This report is a sanitized rewrite of the supplied academic contribution and HTTP evidence; relevant group-report statements were consulted for corroboration, but no group members’ work is included. No new tests were carried out to create the portfolio.

References listed in the original report:
- [Nmap reference guide](https://nmap.org/book/man.html)
- [Apache HTTP Server documentation](https://httpd.apache.org/docs/)
- Academic ethical hacking mini-project brief (2026; course material, not supplied separately).
