# Evidence index and provenance

## Included original screenshots

The four initial screenshots are unmodified image extracts from the individual project report. The three remediation screenshots are unmodified files supplied in the final evidence archive. All retain the isolated lab IP and generic Kali prompt; no personal identifiers are visible.

| File | What is visible |
|---|---|
| [02-homepage-headers.png](screenshots/02-homepage-headers.png) | Homepage 200 OK, Apache and PHP banners, content type |
| [04-public-twiki.png](screenshots/04-public-twiki.png) | Public TWiki page in browser |
| [06-webdav-directory-index.png](screenshots/06-webdav-directory-index.png) | Index of /dav, only Parent Directory |
| [09-security-headers.png](screenshots/09-security-headers.png) | Filtered homepage headers |
| [Evidence_12_WebDAV_Before_Fix.png](screenshots/Evidence_12_WebDAV_Before_Fix.png) | Saved pre-change directory listing body |
| [Evidence_13_WebDAV_After_Fix.png](screenshots/Evidence_13_WebDAV_After_Fix.png) | GET /dav/ returns 403 Forbidden |
| [Evidence_14_Homepage_After_Fix.png](screenshots/Evidence_14_Homepage_After_Fix.png) | Homepage HEAD request returns 200 OK |

## Saved response and scan files

| File | Observation |
|---|---|
| [01_HTTP_Nmap.txt](outputs/01_HTTP_Nmap.txt) | Port 80 open; Apache 2.2.8 banner (MAC redacted) |
| [02_HTTP_Headers.txt](outputs/02_HTTP_Headers.txt) | Homepage status and headers |
| [03_WebDAV_Headers.txt](outputs/03_WebDAV_Headers.txt) | Initial WebDAV 200 OK |
| [04_WebDAV_Directory_Listing.html](outputs/04_WebDAV_Directory_Listing.html) | Index of /dav; Parent Directory only |
| [05_HTTP_Security_Headers.txt](outputs/05_HTTP_Security_Headers.txt) | Selected header check |
| [06_TWiki_Headers.txt](outputs/06_TWiki_Headers.txt) | Public TWiki 200 OK |
| [07_HTTP_Nmap_Scripts.txt](outputs/07_HTTP_Nmap_Scripts.txt) | HTTP title, banner and methods (MAC redacted) |
| [08_WebDAV_Before_Headers.txt](outputs/08_WebDAV_Before_Headers.txt) | Pre-change HTTP 200 OK |
| [09_WebDAV_Before_Body.html](outputs/09_WebDAV_Before_Body.html) | Pre-change directory index |
| [10_WebDAV_After_Headers.txt](outputs/10_WebDAV_After_Headers.txt) | Post-change HTTP 403 Forbidden |
| [11_WebDAV_After_Body.html](outputs/11_WebDAV_After_Body.html) | Post-change forbidden response body |
| [12_Homepage_After_Fix.txt](outputs/12_Homepage_After_Fix.txt) | Post-change homepage HTTP 200 OK |
| [13_Homepage_After_Fix.html](outputs/13_Homepage_After_Fix.html) | Post-change homepage body (submission copy; default login removed) |

## Sanitization and boundaries

- The 13 outputs derive from the two uploaded HTTP evidence archives. The shared entries match byte-for-byte except for the homepage HTML, for which the supplied sanitized submission copy was selected. The two Nmap logs have only the virtual NIC MAC address replaced with `[REDACTED]`.
- The saved homepage header content length refers to the original HTTP response, not the sanitized HTML file size.
- The two embedded Nmap screenshots showing a hardware address and the embedded homepage screenshot showing default lab credentials were omitted from the first portfolio version. Their observations remain in the included logs.
- The separate all-port scan and group report are not included: they exceed the scope of the individual HTTP task and the group report contains other students' work and personal details. Relevant HTTP statements in the group report were consulted for corroboration only.
- The HTTP captures establish the before/after status and directory listing result for the tested path. They do not establish the exact Apache configuration change or the behavior of every WebDAV operation. Exact edit, backup verification, syntax-check output and snapshot record remain unavailable.
- No evidence has been recreated, and no new tests were performed during packaging.

## Commands recorded in the source report

These are a historical command log with the private authorized lab address, not an instruction to test external systems. No commands were re-run for this package.

```bash
ping -c 4 192.168.56.20
nmap -sV -p 80 192.168.56.20
curl -I http://192.168.56.20/
curl -I http://192.168.56.20/dav/
curl -s http://192.168.56.20/dav/ -o 04_WebDAV_Directory_Listing.html
curl -s -I http://192.168.56.20/ | grep -Ei "HTTP/|Server:|X-Powered-By:|X-Frame-Options:|X-Content-Type-Options:|Content-Security-Policy:|Strict-Transport-Security:"
curl -I http://192.168.56.20/twiki/
nmap -p 80 --script http-title,http-server-header,http-methods 192.168.56.20

# Instructor-approved remediation and verification (as recorded)
sudo cp -p /etc/apache2/sites-available/default /etc/apache2/sites-available/default.bak-before-dav-fix
sudo apache2ctl configtest
sudo /etc/init.d/apache2 reload
curl -i http://192.168.56.20/dav/
curl -I http://192.168.56.20/
```

