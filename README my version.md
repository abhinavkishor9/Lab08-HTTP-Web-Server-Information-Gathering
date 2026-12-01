# Lab08-HTTP-Web-Server-Information-Gathering
## Overview
### 1. Introduction to HTTP

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

When a browser accesses a website, it sends HTTP requests to a server. The server processes those requests and returns HTTP responses.

Commonly used ports include:

| Port | Protocol |
|---|---|
| TCP 80 | HTTP |
| TCP 443 | HTTPS |

### 2. What Is an HTML Page Title?

An HTML page title identifies a webpage and is normally defined using the `<title>` element inside the HTML document's head section.

Example:

```html
<html>
<head>
    <title>Example Web Application</title>
</head>
<body>
    Welcome
</body>
</html>
```

In this example, the page title is:

`Example Web Application`

A webpage title can provide useful information about the application or resource being served.

### 3. What Are HTTP Response Headers?

HTTP response headers contain metadata returned by a web server.

They provide additional information about the server response, content, and communication behavior.

Common HTTP response headers include:

| Header | Purpose |
|---|---|
| Server | Identifies server software information when disclosed |
| Content-Type | Specifies the response content type |
| Content-Length | Indicates the response body length |
| Location | Provides a redirect destination when applicable |
| Set-Cookie | Sends cookie information |
| X-Powered-By | May disclose application technology |
| Cache-Control | Provides caching instructions |
| Strict-Transport-Security | Communicates an HTTPS security policy |

A server does not necessarily return every possible header.

### 4. What Is HTTP Information Gathering?

HTTP information gathering is the process of collecting information from a web server through its responses.

An analyst may examine:

- HTTP response codes.
- HTML page titles.
- Server banners.
- Redirect information.
- Content types.
- Application technology disclosures.
- Security-related response headers.

This information helps analysts understand the exposed web application and identify areas requiring further assessment.

### 5. Metasploit HTTP Title Detection

Metasploit provides an auxiliary scanner for identifying webpage title information:

`auxiliary/scanner/http/title`

The module sends an HTTP GET request and attempts to retrieve:

- Server response header.
- HTML title attribute.
- HTTP response code.
- Redirect location, if provided.

The module can also store collected information in Metasploit database notes when note storage is enabled.

### 6. Metasploit HTTP Header Detection

Metasploit provides another auxiliary scanner for collecting HTTP response headers:

`auxiliary/scanner/http/http_header`

The module supports two HTTP request methods:

- HEAD
- GET

#### HEAD request

A HEAD request asks for response headers without requesting the response body.

It can be useful when the objective is to examine response metadata without retrieving the webpage content.

#### GET request

A GET request asks the server to return a resource.

Its response can include both the headers and the resource body. The header detection module focuses on displaying the response headers.

### 7. Important Module Options

#### HTTP Title Detection

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target IP address |
| RPORT | Specifies the HTTP service port |
| TARGETURI | Specifies the resource path |
| SSL | Enables or disables SSL/TLS |
| THREADS | Controls concurrent scanning |
| SHOW_TITLES | Controls title display |
| STORE_NOTES | Controls storage of captured information in database notes |
| VHOST | Specifies an HTTP virtual host |

#### HTTP Header Detection

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target IP address |
| RPORT | Specifies the HTTP service port |
| TARGETURI | Specifies the resource path |
| HTTP_METHOD | Selects HEAD or GET |
| IGN_HEADER | Specifies headers excluded from displayed results |
| SSL | Enables or disables SSL/TLS |
| THREADS | Controls concurrent scanning |
| VHOST | Specifies an HTTP virtual host |

The actual module options should always be reviewed using:

`show options`

### 8. Understanding HTTP Server Identification

A server banner may disclose information about the web server implementation.

For example:

`Apache/2.2.8 (Ubuntu)`

An application technology header may disclose additional information.

For example:

`X-Powered-By: PHP/5.2.4`

These values are examples of server information, not automatic proof of the exact installed binaries.

Banner information should be treated as service-reported identification that may require independent verification.

### 9. Why HTTP Information Gathering Matters

Web server responses may disclose information useful during reconnaissance.

Security analysts examine these responses to identify:

- Web server software.
- Application technologies.
- Page titles and resource information.
- Redirect behavior.
- Content types.
- Potentially missing security-related headers.
- Unnecessary technology disclosure.

These observations can guide further security assessment.

However, a disclosed software version does not automatically prove that a vulnerability exists.

Likewise, an absent header in a scanner's displayed output does not necessarily mean the server failed to return it.

### 10. Understanding Header Filtering

The HTTP Header Detection module provides the `IGN_HEADER` option.

This option specifies header names that are excluded from the module's displayed results.

If common headers are listed in `IGN_HEADER`, they may not appear in the scanner output even when the server returned them.

Therefore, the headers displayed by the module should not automatically be treated as the complete HTTP response-header set.

### 11. Application to This Lab

In Lab 08, two Metasploit modules were used against the Metasploitable 2 web server:

`auxiliary/scanner/http/title`

`auxiliary/scanner/http/http_header`

The title scanner returned:

- HTTP response code: 200.
- Page title: `Metasploitable2 - Linux`.
- Server banner: `Apache/2.2.8 (Ubuntu) DAV/2`.

The header scanner displayed:

| Header | Value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

The header scan was performed using both HEAD and GET requests. Both returned the same three displayed headers.

The default ignored-header configuration was retained.

### 12. Conclusion

HTTP web server information gathering helps security analysts identify information disclosed through webpage content and HTTP responses.

Metasploit's title and header detection modules provide practical methods for collecting page titles, response codes, server information, and response headers.

The important analytical principle is to distinguish between information disclosed by the server, information omitted by the scanner's display settings, and vulnerabilities that require separate validation.

All findings should be documented according to the actual HTTP responses and module output.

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

## Lab Objectives

### Primary Objective

To collect and analyze webpage information and HTTP response headers disclosed by a web server using Metasploit's auxiliary scanning capabilities.

### Technical Objectives

1. Understand the role of HTTP in web client-server communication.
2. Identify the purpose of HTML page titles.
3. Understand HTTP response headers and their functions.
4. Explore the Metasploit HTTP Title Detection module.
5. Explore the Metasploit HTTP Header Detection module.
6. Examine the configuration options of both modules.
7. Configure the target IP address and HTTP resource path.
8. Retrieve webpage title and server identification information.
9. Collect HTTP response headers using HEAD requests.
10. Collect HTTP response headers using GET requests.
11. Compare the displayed results from HEAD and GET.
12. Understand the effect of header filtering on scanner output.

### Analytical Objectives

- Identify server and application technology disclosures.
- Interpret HTTP response codes and page titles.
- Distinguish server-reported version information from independently verified software.
- Understand the difference between response headers and response body content.
- Recognize the security relevance of technology disclosure.
- Understand why ignored headers may not appear in scanner output.
- Avoid claiming that displayed headers represent the complete server response.
- Separate information disclosure observations from confirmed vulnerabilities.

### Investigation Outcome

Perform HTTP title and response-header information gathering against the designated Metasploitable 2 web server.

Collect and document the webpage title, HTTP response code, server identification, content type, and application technology information returned by the scanners.

Compare HEAD and GET header results and explain any limitations introduced by module filtering.

The investigation must remain limited to HTTP information gathering. Authentication attacks, file modifications, exploitation, and post-exploitation are outside the scope of this lab.

## Lab Scenario

### Background

During an earlier network reconnaissance exercise, a Metasploitable 2 virtual machine was identified as exposing an HTTP service over TCP port 80.

Previous service enumeration identified Apache web server information, but further examination was required to understand what additional information the web application disclosed through its webpage and HTTP response headers.

### Investigation Scenario

As part of a controlled web server assessment, a security analyst is tasked with collecting information about the HTTP service running on the Metasploitable 2 target.

The analyst uses Ubuntu WSL to communicate with the target virtual machine hosted in VMware.

After confirming network connectivity and verifying Metasploit database connectivity, the analyst selects the HTTP Title Detection auxiliary module.

This module is used to collect the webpage title, HTTP response code, server identification, and redirect information.

The analyst then selects the HTTP Header Detection module to examine the response metadata returned by the web server.

Both HEAD and GET requests are used to compare the displayed HTTP response headers.

### Investigation Tasks

The analyst will:

- Verify the target's current IP address.
- Confirm connectivity from Ubuntu WSL.
- Review both HTTP information-gathering modules.
- Configure the target IP address and HTTP port.
- Identify the webpage title and HTTP response code.
- Collect server identification information.
- Examine the HTTP response headers.
- Compare HEAD and GET request results.
- Review the effect of ignored-header settings.
- Record technology disclosures and investigation limitations.

### Assessment Boundaries

The exercise is restricted to webpage information gathering and HTTP response-header analysis.

No authentication attacks, file uploads, file deletion, PUT or DELETE operation testing, directory brute-forcing, exploitation, or post-exploitation will be performed.

The analyst must distinguish between information disclosed by the server and vulnerabilities that require additional validation.

The default header filtering configuration must also be considered when interpreting the results.

### Expected Outcome

The analyst is expected to produce an investigation record containing the webpage title, HTTP response code, server identification, and response headers returned by the target.

The assessment should compare HEAD and GET results and explain what information was disclosed by the web server.

The final report must distinguish confirmed observations from potential security concerns and avoid treating technology disclosure as proof of a vulnerability.

This exercise provides practical experience in HTTP response analysis and web server reconnaissance.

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

