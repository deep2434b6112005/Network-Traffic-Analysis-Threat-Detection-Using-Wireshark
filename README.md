# Wireshark Network Traffic Analysis & Security Investigation

## Project Overview

This project focuses on capturing, analyzing, and investigating network traffic using Wireshark. It demonstrates practical knowledge of networking protocols, packet inspection, TCP communication, DNS resolution, and basic network security analysis.

The project is designed to develop hands-on skills relevant to Networking, IT Support, Network Troubleshooting, and SOC L1 roles.

## Objectives

- Capture and analyze live network traffic.
- Understand TCP three-way handshake communication.
- Investigate DNS queries and responses.
- Inspect HTTP requests and responses.
- Identify network protocols, ports, and IP addresses.
- Understand common network communication and security risks.
- Develop practical packet analysis and troubleshooting skills.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Wireshark | Network packet capture and analysis |
| Windows Server 2022 | Testing environment |
| Command Prompt | Generating network traffic |
| curl | Generating HTTP requests |
| TCP/IP | Network communication |
| DNS | Domain name resolution |
| HTTP | Web communication |

## Project Environment

- Operating System: Windows Server 2022
- Virtualization: Oracle VirtualBox
- Network Interface: Ethernet
- Client IP: 10.135.24.168
- DNS Server: 8.8.8.8
- Packet Analyzer: Wireshark

## Practical Exercises

### Exercise 1: TCP Three-Way Handshake Analysis

**Objective:** Understand how a TCP connection is established between a client and a server.

**Activities:**
- Captured TCP network packets.
- Identified SYN, SYN-ACK, and ACK packets.
- Analyzed source and destination IP addresses.
- Inspected TCP source and destination ports.
- Observed HTTP communication after connection establishment.

**Observed Details:**
- Client IP: 10.135.24.168
- Server IP: 142.251.223.238
- Destination Port: 80
- Identified HTTP GET request.
- Observed HTTP 301 Moved Permanently response.

**Display Filters:**
```wireshark
tcp
tcp.flags.syn == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
tcp.stream eq 0
```

### Exercise 2: DNS Traffic Analysis

**Objective:** Understand how DNS translates domain names into IP addresses.

**Activities:**
- Captured DNS queries and responses.
- Identified DNS server communication.
- Inspected DNS transaction IDs.
- Analyzed DNS A, CNAME, and RRSIG records.
- Observed DNS response status and answer records.
- Measured DNS response time.

**Observed Details:**
- DNS Server: 8.8.8.8
- Protocol: DNS over UDP
- Destination Port: 53
- Queried Domain: ecs.office.com
- Transaction ID: 0x3635
- DNS Response: No error
- Answer Records: 13
- Response Time: Approximately 42.872 milliseconds

**Display Filters:**
```wireshark
dns
dns.flags.response == 0
dns.flags.response == 1
dns.qry.name == "google.com"
udp.port == 53
dns.qry.type == 1
dns.qry.type == 28
```

### Exercise 3: HTTP Traffic Analysis

**Objective:** Analyze HTTP requests and responses to understand client-server communication.

**Planned Activities:**
- Capture HTTP traffic using curl.
- Inspect HTTP GET requests.
- Analyze HTTP request headers.
- Identify HTTP response status codes.
- Inspect server response headers.
- Understand security differences between HTTP and HTTPS.

**Command:**
```cmd
curl -v http://neverssl.com
```

**Display Filters:**
```wireshark
http
http.request
http.response
http.request.method == "GET"
http.response.code == 200
http.response.code == 301
```

## Repository Structure

```text
Wireshark-Network-Traffic-Analysis/
│
├── README.md
│
├── Captures/
│   ├── google_tcp_handshake.pcapng
│   ├── dns_analysis.pcapng
│   └── http_analysis.pcapng
│
├── Screenshots/
│   ├── tcp_handshake.png
│   ├── dns_query.png
│   ├── dns_response.png
│   ├── http_get_request.png
│   └── http_response.png
│
├── Reports/
│   ├── TCP_Traffic_Analysis.md
│   ├── DNS_Traffic_Analysis.md
│   └── HTTP_Traffic_Analysis.md
│
└── Filters/
    └── wireshark_filters.txt
```

## Learning Outcomes

Through this project, I am developing practical knowledge of:

- TCP/IP communication and connection establishment.
- DNS queries, responses, and record types.
- HTTP client-server communication.
- Network packet inspection and filtering.
- IP addressing and port identification.
- Basic network troubleshooting.
- Network security investigation fundamentals.

## Future Enhancements

- ICMP traffic analysis.
- TCP retransmission and connection reset investigation.
- Network endpoint and conversation analysis.
- Suspicious traffic pattern investigation.
- Advanced Wireshark filtering and troubleshooting.

## Disclaimer

This project is conducted in a controlled virtual machine environment for educational purposes. Network traffic is captured and analyzed only on systems and networks where I have authorization.

Sensitive information such as internal hostnames, IP addresses, credentials, and personal data should be removed before publishing packet captures.

---

**Project Status:** In Progress

**Focus Areas:** Networking | Packet Analysis | Network Troubleshooting | Cybersecurity | SOC Fundamentals
