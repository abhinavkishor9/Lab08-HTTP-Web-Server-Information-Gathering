
# Timeline – Lab 08: HTTP Web Server Information Gathering

## Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Started Metasploitable 2 in VMware | Target VM running |
| 2 | Executed `ifconfig` on Metasploitable | Confirmed target IP `192.168.174.129` |
| 3 | Executed `ping -c 4 192.168.174.129` from Ubuntu WSL | Four responses received; 0% packet loss |
| 4 | Launched `msfconsole` | Metasploit console started |
| 5 | Checked database using `db_status` | PostgreSQL connection confirmed |
| 6 | Selected `auxiliary/scanner/http/title` | HTTP title module loaded |
| 7 | Reviewed module information using `info` | Module purpose examined |
| 8 | Reviewed module options using `show options` | Available configuration examined |
| 9 | Configured RHOSTS | Target set to `192.168.174.129` |
| 10 | Configured RPORT | HTTP port set to 80 |
| 11 | Configured TARGETURI | Root resource set to `/` |
| 12 | Configured SSL and THREADS | SSL disabled; one thread selected |
| 13 | Executed the HTTP title scanner | HTTP response code 200 returned |
| 14 | Reviewed title scan results | Page title and Apache server banner identified |
| 15 | Selected `auxiliary/scanner/http/http_header` | HTTP header module loaded |
| 16 | Reviewed module information and options | HEAD and GET methods identified as supported options |
| 17 | Configured target and URI | Target set to `192.168.174.129`, port 80, URI `/` |
| 18 | Configured HTTP_METHOD as HEAD | HEAD request selected |
| 19 | Executed the header scanner | Three response headers displayed |
| 20 | Changed HTTP_METHOD to GET | GET request selected |
| 21 | Executed the header scanner again | Same three displayed headers returned |
| 22 | Compared the results | No difference in displayed header values |
| 23 | Documented the investigation | Findings and limitations recorded |

## HTTP Title Detection Results

| Field | Result |
|---|---|
| HTTP status code | 200 |
| Redirect location | None displayed |
| Server | Apache/2.2.8 (Ubuntu) DAV/2 |
| Page title | Metasploitable2 - Linux |

## HTTP Header Detection Results

| Header | Returned value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

Both HEAD and GET scans returned the same three displayed headers.

## Key Observations

- The target was reachable from Ubuntu WSL.
- Metasploit started despite non-blocking Ruby gem warnings.
- PostgreSQL database connectivity was confirmed.
- The HTTP title scanner returned HTTP 200.
- The webpage title was `Metasploitable2 - Linux`.
- The server banner disclosed `Apache/2.2.8 (Ubuntu) DAV/2`.
- The header scanner returned `CONTENT-TYPE: text/html`.
- The header scanner disclosed `X-POWERED-BY: PHP/5.2.4-2ubuntu5.10`.
- HEAD and GET returned the same three displayed headers.
- Default header filtering remained enabled.

## Final Status

**Lab status:** Completed

**Assessment type:** HTTP web server information gathering

**Target:** 192.168.174.129

**Target port:** TCP 80

**Modules used:**

- auxiliary/scanner/http/title
- auxiliary/scanner/http/http_header

**HTTP response code:** 200

**Page title:** Metasploitable2 - Linux

**Server banner:** Apache/2.2.8 (Ubuntu) DAV/2

**Application technology disclosed:** PHP/5.2.4-2ubuntu5.10

**Request methods tested:** HEAD and GET

**Exploitation performed:** No

**Post-exploitation performed:** No

**Conclusion:** HTTP title and response-header information were successfully collected. The target disclosed Apache and PHP identification information, along with its webpage title and content type.
