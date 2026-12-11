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
