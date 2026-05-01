# Wireshark Network Traffic Analysis
Author: Ankit Bhattacharjee

## Objective
This analysis was performed on locally generated traffic in a controlled environment

## Tools Used
- Wireshark

## Methodology
- Captured live network traffic from local system
- Applied filters (dns, tcp, http)
- Analyzed packet-level details

## Findings

### DNS Analysis
- Observed domain resolution for sites like google.com and tryhackme.com
- DNS server responded with IP addresses

### TCP & TLS Analysis
- Identified TCP 3-way handshake (SYN, SYN-ACK, ACK)
- Observed TLS handshake (Client Hello, Server Hello)
- Demonstrates secure HTTPS communication

TCP ensures reliable communication using sequence and acknowledgment numbers.

### HTTP Analysis
- Observed HTTP GET requests
- Example: GET /ncc.txt HTTP/1.1
- Server response: 200 OK

HTTP traffic is unencrypted, allowing visibility of request details such as headers and paths.

## Screenshots

### DNS Traffic
![DNS](dns.png)

### TCP & TLS Traffic
![TCP](tcp.png)

### HTTP Traffic
![HTTP](http.png)

## Capture File
[Download Capture](capture.pcapng)

## Key Learnings
- DNS resolves domain names to IP addresses
- TCP establishes reliable connections
- TLS ensures encrypted communication
- HTTP handles web requests and responses

- Observed **TCP 3-way handshake**
- Detected **TLS encrypted communication**
