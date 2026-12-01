
# Troubleshooting Notes – Lab 08: HTTP Web Server Information Gathering

## 1. Overview

This document records the environment checks, startup warnings, database connection, module configuration, HTTP scanner execution, and observations encountered during HTTP information gathering against Metasploitable 2.

The lab was performed using Ubuntu WSL, VMware Workstation, Metasploitable 2, and Metasploit Framework.

## 2. Target Network Verification

### Observation

The Metasploitable 2 network configuration was checked using:

`ifconfig`

The `eth0` interface reported:

- IPv4 address: `192.168.174.129`
- Broadcast address: `192.168.174.255`
- Subnet mask: `255.255.255.0`
- Interface state: UP

### Validation

From Ubuntu WSL:

`ping -c 4 192.168.174.129`

### Result

- Four packets transmitted.
- Four packets received.
- Zero percent packet loss.
- Average response time: 1.661 ms.

### Conclusion

Network connectivity was working. No network troubleshooting or VMware adapter changes were required during this exercise.

## 3. Metasploit Startup Warnings

### Observation

When `msfconsole` was launched, Ruby displayed warnings involving unresolved or ambiguous gem specifications.

The affected gems were:

- `base64`
- `logger`

Multiple installed versions were listed.

### Result

Despite the warnings:

- Metasploit started successfully.
- The console displayed version `6.5.12-dev-`.
- The database connection was confirmed.
- Both HTTP modules loaded successfully.
- Both scanners executed successfully.

### Conclusion

The Ruby warnings were non-blocking during this lab.

No gem cleanup, package modification, or Ruby environment changes were required.

**Troubleshooting lesson:** Do not modify installed gems merely because a warning appears. First determine whether the warning causes an actual operational problem.

## 4. PostgreSQL Database Connectivity

### Observation

During Metasploit startup, the following message appeared:

`Existing database found, attempting to start it`

### Validation

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Conclusion

PostgreSQL was connected to Metasploit during this session.

There was no database connection failure affecting the HTTP information-gathering activities.

## 5. HTTP Title Detection Module

### Observation

The following module was selected:

`auxiliary/scanner/http/title`

Module information was reviewed using:

`info`

The module description stated that it generates an HTTP GET request and returns:

- Server header.
- HTML title attribute.
- Location header, if set.

### Configuration

The following settings were applied:

- RHOSTS: `192.168.174.129`
- RPORT: `80`
- TARGETURI: `/`
- SSL: `false`
- THREADS: `1`
- SHOW_TITLES: `true`

The final configuration was reviewed using:

`show options`

### Result

The module returned HTTP 200, the server banner, and the page title.

### Conclusion

The title detection module loaded and executed successfully. No target configuration or banner retrieval issue occurred.

## 6. HTTP Header Detection Module

### Observation

The following module was selected:

`auxiliary/scanner/http/http_header`

Module information was reviewed using:

`info`

The module description stated:

`This module shows HTTP Headers returned by the scanned systems.`

### Configuration

The target was configured with:

- RHOSTS: `192.168.174.129`
- RPORT: `80`
- TARGETURI: `/`
- HTTP_METHOD: `HEAD`
- SSL: `false`
- THREADS: `1`

The configuration was reviewed using:

`show options`

### Result

The module executed successfully and displayed three headers.

No module loading or target connection failure was reported.

## 7. Default Ignored-Header Configuration

### Observation

The `IGN_HEADER` option contained the default value:

`Vary,Date,Content-Length,Connection,ETag,Expires,Pragma,Accept-Ranges`

### Interpretation

The module was configured to ignore these header names when displaying collected information.

Therefore, the three headers displayed by the scanner should not be interpreted as the complete response-header set.

### Result

The module displayed:

- CONTENT-TYPE: text/html
- SERVER: Apache/2.2.8 (Ubuntu) DAV/2
- X-POWERED-BY: PHP/5.2.4-2ubuntu5.10

### Conclusion

The default ignored-header setting was retained throughout the exercise.

No configuration change was required for the intended header collection.

## 8. HEAD Request Execution

### Observation

The header scanner was executed with:

`HTTP_METHOD HEAD`

### Result

The module displayed three headers:

- CONTENT-TYPE
- SERVER
- X-POWERED-BY

The scanner reported:

`detected 3 headers`

### Conclusion

The HEAD request completed and returned the displayed response metadata.

## 9. GET Request Comparison

### Observation

After the HEAD request, the method was changed using:

`set HTTP_METHOD GET`

The configuration was reviewed again using:

`show options`

The scanner was then executed using:

`run`

### Result

The GET request returned the same three displayed headers as the HEAD request.

The scanner again reported:

`detected 3 headers`

### Conclusion

No difference in the displayed header values was observed between HEAD and GET.

## 10. Issues That Did Not Occur

The following problems were not encountered:

- Target connectivity failure.
- Metasploit startup failure.
- PostgreSQL connection failure.
- HTTP title module loading failure.
- HTTP header module loading failure.
- Missing target configuration.
- HTTP scanner execution failure.
- Failure to retrieve the webpage title.
- Failure to display the configured response headers.

## 11. Final Status

| Component | Status |
|---|---|
| Metasploitable VM | Running |
| Target IP verification | Successful |
| WSL-to-target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| HTTP title module selection | Successful |
| HTTP title scanner | Successful |
| HTTP header module selection | Successful |
| HEAD header scan | Successful |
| GET header scan | Successful |
| Result collection | Successful |

## 12. Key Takeaway

Both HTTP information-gathering modules completed successfully.

The title scanner identified the HTTP response code, page title, and server banner. The header scanner displayed three response headers during both HEAD and GET requests.

The default ignored-header setting was retained, so the displayed headers should not be treated as the complete response-header set.

No technical blocker was encountered during this exercise.
