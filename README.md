# Lab 08 – HTTP Web Server Information Gathering
## Overview

This lab focuses on collecting webpage and HTTP response information from a Metasploitable 2 web server using the Metasploit Framework.

The investigation uses two auxiliary scanner modules:

1. `auxiliary/scanner/http/title` – retrieves the webpage title, HTTP response code, server header, and redirect information.
2. `auxiliary/scanner/http/http_header` – collects HTTP response headers using HEAD and GET requests.

The target was configured at `192.168.174.129` on TCP port 80.

The HTTP title scanner returned a successful HTTP 200 response, identified the server banner as `Apache/2.2.8 (Ubuntu) DAV/2`, and retrieved the page title `Metasploitable2 - Linux`.

The HTTP header scanner identified three displayed headers:

- `CONTENT-TYPE: text/html`
- `SERVER: Apache/2.2.8 (Ubuntu) DAV/2`
- `X-POWERED-BY: PHP/5.2.4-2ubuntu5.10`

Both HEAD and GET scans returned the same three displayed headers.

The exercise was restricted to HTTP information gathering. No authentication attacks, file modifications, exploitation, or post-exploitation activities were performed.

## Lab Environment

| Component | Details |
|---|---|
| Attacker environment | Ubuntu 24.04 under WSL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Target network interface | eth0 |
| Framework | Metasploit Framework |
| Metasploit version | 6.5.12-dev- |
| Database | PostgreSQL connected |
| Target service | HTTP |
| Target port | TCP 80 |
| Target URI | / |

## Modules Used

| Module | Purpose |
|---|---|
| auxiliary/scanner/http/title | Identify webpage title and selected response information |
| auxiliary/scanner/http/http_header | Collect HTTP response headers |

## Objectives

- Understand webpage titles and HTTP response headers.
- Identify information disclosed by an HTTP server.
- Use Metasploit's HTTP Title Detection module.
- Use Metasploit's HTTP Header Detection module.
- Understand the difference between HEAD and GET requests.
- Identify server and application technology information.
- Interpret HTTP response information without assuming vulnerability.
- Document findings using actual scanner output.

## Activities Performed

1. Started Metasploitable 2 in VMware.
2. Verified the target IP address.
3. Tested connectivity from Ubuntu WSL using `ping`.
4. Launched Metasploit Framework.
5. Verified PostgreSQL connectivity using `db_status`.
6. Selected the HTTP Title Detection module.
7. Reviewed module information and available options.
8. Configured the target IP, port, and resource path.
9. Executed the HTTP title scan.
10. Recorded the HTTP status code, server banner, and page title.
11. Selected the HTTP Header Detection module.
12. Reviewed module information and available options.
13. Configured the target and HTTP request method as HEAD.
14. Executed the HTTP header scan using HEAD.
15. Recorded the displayed response headers.
16. Changed the request method to GET.
17. Executed the header scan again using GET.
18. Compared the displayed headers from both requests.
19. Documented findings and investigation limitations.

## Module 1 – HTTP Title Detection

### Module

`auxiliary/scanner/http/title`

### Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 80 |
| TARGETURI | / |
| SSL | false |
| THREADS | 1 |
| SHOW_TITLES | true |
| STORE_NOTES | Default enabled |

### Result

The scanner returned:

```text
[+] [192.168.174.129:80] [C:200] [R:] [S:Apache/2.2.8 (Ubuntu) DAV/2] Metasploitable2 - Linux
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Identified Information

| Field | Result |
|---|---|
| HTTP response code | 200 |
| Redirect location | None displayed |
| Server header | Apache/2.2.8 (Ubuntu) DAV/2 |
| Webpage title | Metasploitable2 - Linux |

## Module 2 – HTTP Header Detection

### Module

`auxiliary/scanner/http/http_header`

### Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 80 |
| TARGETURI | / |
| HTTP_METHOD | HEAD, followed by GET |
| SSL | false |
| THREADS | 1 |
| VHOST | Not configured |

### HEAD Request Results

| Header | Value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

The scanner reported three detected headers.

### GET Request Results

| Header | Value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

The scanner again reported three detected headers.

Both request methods returned the same displayed header values.

## Key Findings

- The HTTP title scanner returned response code 200.
- The webpage title was `Metasploitable2 - Linux`.
- The server banner disclosed `Apache/2.2.8 (Ubuntu) DAV/2`.
- The HTTP header scanner displayed `CONTENT-TYPE: text/html`.
- The server disclosed `X-POWERED-BY: PHP/5.2.4-2ubuntu5.10`.
- The HEAD and GET scans returned the same three displayed headers.
- Both scanners completed against one target.

The header module used a default ignored-header list. Therefore, the three displayed headers are not necessarily the complete set returned by the web server.

## Analysis

The HTTP title and header scans disclosed information about the target's web server and application technology.

The server banner identified Apache 2.2.8 on Ubuntu and included the `DAV/2` string. The X-Powered-By header disclosed PHP 5.2.4-2ubuntu5.10.

The webpage returned an HTTP 200 response and the title `Metasploitable2 - Linux`.

These observations provide useful reconnaissance information and may support subsequent software-version and configuration research.

However, banner information alone does not independently verify the installed software or prove a vulnerability.

The presence of `DAV/2` in the server banner does not establish that WebDAV operations are accessible or permitted.

## Scope and Limitations

This lab was restricted to HTTP webpage and response-header information gathering.

The following activities were not performed:

- Authentication attacks.
- SQL injection testing.
- File uploads.
- File deletion.
- PUT or DELETE operation testing.
- WebDAV exploitation.
- Directory brute-forcing.
- Payload execution.
- Session creation.
- Post-exploitation.

The HTTP header module's default ignore list also means the displayed headers may not represent every header returned by the server.

## Conclusion

Both Metasploit HTTP information-gathering modules completed successfully against the Metasploitable 2 target.

The title scanner identified an HTTP 200 response, the page title `Metasploitable2 - Linux`, and the server banner `Apache/2.2.8 (Ubuntu) DAV/2`.

The header scanner displayed three headers, including the server identification and PHP version information. The HEAD and GET requests returned the same displayed values.

The investigation demonstrated how HTTP responses can disclose web server and application technology information during reconnaissance.

No vulnerability or successful exploitation was established.

## Tools Used

- Metasploit Framework
- Ubuntu 24.04 under WSL
- Metasploitable 2
- VMware Workstation
- PostgreSQL database

## Key Learning

HTTP responses can reveal useful information about a web server, webpage, and application technology. Page titles, status codes, server banners, and response headers should be collected and interpreted carefully. Information disclosure is a reconnaissance finding, not automatic proof of vulnerability.
