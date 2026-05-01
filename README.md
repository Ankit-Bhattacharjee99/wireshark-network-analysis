# Wireshark Network Traffic Analysis

## Objective
This project demonstrates network traffic analysis using Wireshark by capturing and analyzing DNS, TCP, TLS, and HTTP protocols.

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

### HTTP Analysis
- Observed HTTP GET requests
- Example: GET /ncc.txt HTTP/1.1
- Server response: 200 OK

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
