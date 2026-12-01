
# Investigation Notes – Lab 08: HTTP Web Server Information Gathering

## 1. Investigation Summary

This investigation collected webpage and HTTP response information from the Metasploitable 2 web server using two Metasploit auxiliary scanner modules.

The first module, `auxiliary/scanner/http/title`, retrieved the webpage title and selected response information.

The second module, `auxiliary/scanner/http/http_header`, collected HTTP response headers using both HEAD and GET requests.

The title scanner returned an HTTP 200 response, identified the server banner, and retrieved the HTML page title.

The header scanner displayed three response headers during both request methods.

## 2. Target Information

| Attribute | Observed Value |
|---|---|
| Target system | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Network interface | eth0 |
| IPv4 address | 192.168.174.129 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.174.255 |
| Attacker environment | Ubuntu WSL |
| Target service | HTTP |
| Target port | TCP 80 |
| Target URI | / |

The target IP was verified from the Metasploitable console using:

`ifconfig`

The `eth0` interface was UP and reported the IPv4 address `192.168.174.129`.

## 3. Network Connectivity Validation

From Ubuntu WSL, the following command was executed:

`ping -c 4 192.168.174.129`

### Result

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum RTT | 0.783 ms |
| Average RTT | 1.661 ms |
| Maximum RTT | 3.511 ms |

### Observation

All four ICMP echo requests received responses from the target.

This confirmed network-level reachability between Ubuntu WSL and Metasploitable 2 at the time of testing.

## 4. Metasploit Environment Validation

Metasploit was launched using:

`msfconsole`

The console reported:

- Metasploit version: `6.5.12-dev-`
- Existing database found during startup.
- Ruby gem warnings involving `base64` and `logger`.

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Observation

Metasploit started successfully, and PostgreSQL connectivity was confirmed.

The Ruby gem warnings did not prevent the console from launching or either HTTP scanner from executing.

## 5. Module 1 – HTTP Title Detection

The following module was selected:

`use auxiliary/scanner/http/title`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | HTTP HTML Title Tag Content Grabber |
| Module path | auxiliary/scanner/http/title |
| Module category | Auxiliary scanner |
| Purpose | Retrieve server header, HTML title, and redirect location |
| Module rank | Normal |

The module description states that it generates an HTTP GET request and returns the server header, HTML title attribute, and location header when present.

### Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 80 |
| TARGETURI | / |
| SSL | false |
| THREADS | 1 |
| SHOW_TITLES | true |
| STORE_NOTES | true |

The configuration was reviewed using:

`show options`

All relevant values matched the intended target.

### Scanner Execution

The module was executed using:

`run`

### Actual Output

```text
[+] [192.168.174.129:80] [C:200] [R:] [S:Apache/2.2.8 (Ubuntu) DAV/2] Metasploitable2 - Linux
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Observed Results

| Field | Result |
|---|---|
| Target | 192.168.174.129:80 |
| HTTP response code | 200 |
| Redirect location | None displayed |
| Server header | Apache/2.2.8 (Ubuntu) DAV/2 |
| HTML page title | Metasploitable2 - Linux |

### Interpretation

The server returned an HTTP 200 response for the requested root resource.

The module extracted the page title `Metasploitable2 - Linux` and identified the server header as `Apache/2.2.8 (Ubuntu) DAV/2`.

The output did not display a redirect location.

## 6. Module 2 – HTTP Header Detection

The following module was selected:

`use auxiliary/scanner/http/http_header`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | HTTP Header Detection |
| Module path | auxiliary/scanner/http/http_header |
| Module category | Auxiliary scanner |
| Purpose | Display HTTP response headers |
| Supported request methods | HEAD and GET |
| Default request method | HEAD |

The module description states:

`This module shows HTTP Headers returned by the scanned systems.`

### Initial Configuration

The available options were reviewed using:

`show options`

Important defaults included:

| Option | Default value |
|---|---|
| HTTP_METHOD | HEAD |
| RPORT | 80 |
| SSL | false |
| TARGETURI | / |
| THREADS | 1 |

The `IGN_HEADER` option contained the default list:

`Vary,Date,Content-Length,Connection,ETag,Expires,Pragma,Accept-Ranges`

### Target Configuration

The following commands were executed:

`set RHOSTS 192.168.174.129`

`set RPORT 80`

`set TARGETURI /`

`set HTTP_METHOD HEAD`

The final configuration was reviewed using:

`show options`

### HEAD Request Execution

The scanner was executed using:

`run`

### Actual Output

```text
[+] 192.168.174.129:80   : CONTENT-TYPE: text/html
[+] 192.168.174.129:80   : SERVER: Apache/2.2.8 (Ubuntu) DAV/2
[+] 192.168.174.129:80   : X-POWERED-BY: PHP/5.2.4-2ubuntu5.10
[+] 192.168.174.129:80   : detected 3 headers
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### HEAD Results

| Header | Value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

The scanner displayed three headers.

## 7. GET Request Comparison

After the HEAD request completed, the request method was changed using:

`set HTTP_METHOD GET`

The configuration was reviewed again using:

`show options`

The scanner was executed using:

`run`

### Actual Output

```text
[+] 192.168.174.129:80   : CONTENT-TYPE: text/html
[+] 192.168.174.129:80   : SERVER: Apache/2.2.8 (Ubuntu) DAV/2
[+] 192.168.174.129:80   : X-POWERED-BY: PHP/5.2.4-2ubuntu5.10
[+] 192.168.174.129:80   : detected 3 headers
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### GET Results

| Header | Value |
|---|---|
| CONTENT-TYPE | text/html |
| SERVER | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-POWERED-BY | PHP/5.2.4-2ubuntu5.10 |

The GET request returned the same three displayed header values as the HEAD request.

## 8. Findings

### Finding 1 – HTTP Response Status

**Status:** Confirmed

The HTTP title module returned:

`C:200`

This indicates that the target returned HTTP status code 200 for the requested resource.

### Finding 2 – Webpage Title

**Status:** Confirmed

The page title was:

`Metasploitable2 - Linux`

This information was returned by the HTML title detection module.

### Finding 3 – Apache Server Identification

**Status:** Confirmed

The server header was:

`Apache/2.2.8 (Ubuntu) DAV/2`

The same server identification string appeared in both the title scan and HTTP header scans.

### Finding 4 – PHP Technology Disclosure

**Status:** Confirmed

The HTTP header module returned:

`X-POWERED-BY: PHP/5.2.4-2ubuntu5.10`

This indicates that the web server disclosed PHP-related technology information through the response header.

### Finding 5 – Content Type

**Status:** Confirmed

The header module returned:

`CONTENT-TYPE: text/html`

This identifies the response content type reported by the server.

### Finding 6 – HEAD and GET Comparison

**Status:** Confirmed

Both request methods returned the same three displayed headers:

- CONTENT-TYPE
- SERVER
- X-POWERED-BY

No difference in the displayed header values was observed.

### Finding 7 – Default Header Filtering

**Status:** Confirmed configuration

The `IGN_HEADER` setting contained a default list of excluded headers.

The scanner displayed three headers after applying this filtering configuration.

Therefore, the three displayed headers should not be interpreted as the complete set of headers returned by the web server.

## 9. Evidence-Based Assessment

| Observation | Interpretation |
|---|---|
| HTTP status 200 | Root resource returned a successful response |
| Page title disclosed | Metasploitable2 - Linux |
| Server header disclosed | Apache/2.2.8 (Ubuntu) DAV/2 |
| Content type disclosed | text/html |
| X-Powered-By disclosed | PHP/5.2.4-2ubuntu5.10 |
| HEAD returned three displayed headers | Header collection successful |
| GET returned same three displayed headers | No difference in displayed values |
| IGN_HEADER had default exclusions | Additional response headers may have been filtered |

### Potential Security Considerations

- Server software information disclosure may assist reconnaissance.
- PHP version disclosure may help guide further software-version research.
- The `DAV/2` string in the server header warrants configuration review if WebDAV is relevant.
- Response headers may reveal technologies that should not be unnecessarily exposed.

These are potential considerations, not proof of a specific vulnerability.

### What Was Not Established

The investigation did not establish:

- That the installed Apache binary matches the reported banner.
- That the PHP installation is independently verified.
- That WebDAV methods are accessible.
- That PUT or DELETE operations are permitted.
- That the server is vulnerable to a specific CVE.
- That sensitive data was exposed.
- That the web server was compromised.

## 10. Investigation Conclusion

The Metasploit HTTP Title Detection and HTTP Header Detection modules successfully collected information from the Metasploitable 2 web server on TCP port 80.

The title scan returned HTTP response code 200, the page title `Metasploitable2 - Linux`, and the server banner `Apache/2.2.8 (Ubuntu) DAV/2`.

The header scanner displayed three headers during both HEAD and GET requests:

- `CONTENT-TYPE: text/html`
- `SERVER: Apache/2.2.8 (Ubuntu) DAV/2`
- `X-POWERED-BY: PHP/5.2.4-2ubuntu5.10`

The results demonstrate that the HTTP service disclosed web server and application technology information.

The investigation remained limited to information gathering. No authentication, file modification, exploitation, or post-exploitation was performed.

## 11. Lessons Learned

- Understand the difference between webpage titles and HTTP response headers.
- Use GET and HEAD requests for different information-gathering purposes.
- Review scanner options before execution.
- Understand the effect of default ignored-header settings.
- Record server and application technology disclosures accurately.
- Distinguish disclosed version strings from independently verified installations.
- Do not infer WebDAV access or vulnerability from a server banner alone.
- Maintain a clear boundary between reconnaissance and exploitation.
