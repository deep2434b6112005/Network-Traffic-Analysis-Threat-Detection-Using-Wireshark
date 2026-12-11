# Exercise 1: TCP Three-Way Handshake Analysis

**Tool:** Wireshark  
**Environment:** Windows Server 2022 VM  
**Target:** Google HTTP connection

### Objective
Analyze the TCP three-way handshake and understand how a client establishes a connection with a remote server.

### Observations
- Identified the SYN packet from the client.
- Identified the SYN-ACK response from the server.
- Identified the final ACK packet.
- Observed client IP: 10.135.24.168.
- Observed server IP: 142.251.223.238.
- Observed destination port: 80.
- Identified an HTTP GET request.
- Observed HTTP 301 Moved Permanently response.

### Conclusion
Successfully captured and analyzed a TCP connection using Wireshark. Verified the TCP three-way handshake and observed subsequent HTTP communication.

# Exercise 2: DNS Traffic Analysis Using Wireshark

## Objective
Analyze DNS queries and responses to understand how domain names are resolved into IP addresses.

## Environment
- Operating System: Windows Server 2022
- Tool: Wireshark
- DNS Server: 8.8.8.8

## Observations
- Captured DNS queries from the client.
- Identified DNS server IP address 8.8.8.8.
- Observed UDP communication using destination port 53.
- Identified A record queries.
- Observed DNS queries for google.com and ecs.office.com.
- Identified a matching DNS response using transaction ID 0x3635.

## Conclusion
Successfully captured and inspected DNS traffic using Wireshark. Learned how DNS queries and responses work and how to identify DNS server communication using packet analysis.

# Exercise 3: HTTP Traffic Analysis Using Wireshark

## 1. Objective
To capture and analyze HTTP network traffic using Wireshark and understand how clients communicate with web servers through HTTP requests and responses.

## 2. Tools & Environment
- Tool: Wireshark
- Operating System: Windows Server 2022
- Command-line Tool: Windows Command Prompt (curl)
- Test Website: neverssl.com
- Protocol: HTTP
- Default Port: 80

## 3. Procedure
1. Started packet capture on the active Ethernet network interface.
2. Generated HTTP traffic using the following command:

   `curl -v http://neverssl.com`

3. Stopped the packet capture after receiving the server response.
4. Applied Wireshark display filters to identify HTTP traffic.
5. Inspected HTTP GET requests and server responses.
6. Examined HTTP request and response headers.

## 4. Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `http` | Display HTTP packets |
| `http.request` | Identify HTTP requests |
| `http.response` | Identify HTTP responses |
| `http.request.method == "GET"` | Identify GET requests |
| `http.response.code == 200` | Identify successful responses |
| `http.response.code == 301` | Identify permanent redirects |

## 5. Packet Analysis

### HTTP Request Analysis
Inspected the HTTP GET request and examined:
- Request Method
- Request URI
- HTTP Version
- Host Header
- User-Agent Header

### HTTP Response Analysis
Inspected the server response and examined:
- HTTP Status Code
- Status Phrase
- Server Header
- Content-Type
- Content-Length

## 6. Security Observations
- HTTP communication does not provide TLS encryption.
- Request paths, hostnames and headers may be visible to network observers.
- HTTPS uses TLS to protect application data during transmission.
- Packet analysis helps identify unencrypted communication and potential security risks.

## 7. Conclusion
Studied HTTP client-server communication using Wireshark. Learned to identify HTTP GET requests, inspect response status codes, analyze HTTP headers and understand the security differences between HTTP and HTTPS.

## 8. Tools & Technologies
Wireshark, HTTP, TCP/IP, Windows Server 2022, Command Prompt, curl.
