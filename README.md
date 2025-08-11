# Network Traffic Analysis Report

**Date:** August 11, 2025
**Analyst:** [mohd uzair],
**Tool:** Wireshark

## 1. Objective

The objective of this task was to capture live network traffic using Wireshark, identify at least three different network protocols, and document the findings to understand the fundamental communication flow during a typical web Browse session.

## 2. Methodology

1.  **Capture Setup:** Wireshark was initiated on the primary network interface (`Wi-Fi: en0`).
2.  **Traffic Generation:** To generate realistic network traffic, the following actions were performed:
    * A web browser was used to navigate to `http://example.com`.
    * The command `ping google.com` was executed in a terminal.
3.  **Capture Duration:** The capture was run for approximately 60 seconds to gather sufficient data and then stopped.
4.  **Analysis:** The captured data was filtered within Wireshark to isolate and analyze specific protocols. The capture file was saved as `task5_capture.pcapng`.

## 3. Analysis of Identified Protocols

The capture successfully identified numerous protocols. The following four were selected for detailed analysis.

*(Note: Packet details below are a simplified representation of the Wireshark interface.)*

---

### ### Protocol 1: DNS (Domain Name System)

* **Wireshark Filter:** `dns`
* **Description:** The DNS protocol was observed resolving the domain names `google.com` (for the ping command) and `example.com` into their respective IP addresses before any connection could be made. This is always one of the first steps in network communication.

* **Example Packets:**
    ```
    No.  Time      Source            Destination       Protocol  Info
    ---  --------  ----------------  ----------------  --------  ----------------------------------
    12   1.015...  192.168.31.208    192.168.31.1      DNS       Standard query 0xabcd A example.com
    14   1.048...  192.168.31.1      192.168.31.208    DNS       Standard query response 0xabcd A 93.184.216.34
    ```

---

### ### Protocol 2: TCP (Transmission Control Protocol)

* **Wireshark Filter:** `tcp.port == 80`
* **Description:** After DNS resolved `example.com`, a TCP "three-way handshake" was initiated to establish a reliable connection with the web server on port 80 (the standard port for HTTP).

* **Example Packets (Three-Way Handshake):**
    ```
    No.  Time      Source            Destination       Protocol  Info
    ---  --------  ----------------  ----------------  --------  ----------------------------------
    15   1.051...  192.168.31.208    93.184.216.34     TCP       51234 -> 80 [SYN]
    16   1.135...  93.184.216.34     192.168.31.208    TCP       80 -> 51234 [SYN, ACK]
    17   1.135...  192.168.31.208    93.184.216.34     TCP       51234 -> 80 [ACK]
    ```

---

### ### Protocol 3: HTTP (Hypertext Transfer Protocol)

* **Wireshark Filter:** `http`
* **Description:** Once the TCP connection was established, an HTTP `GET` request was sent from the client (our PC) to the server to ask for the contents of the webpage. The server responded with an `HTTP 200 OK` status, followed by the actual HTML data of the website.

* **Example Packets:**
    ```
    No.  Time      Source            Destination       Protocol  Info
    ---  --------  ----------------  ----------------  --------  ----------------------------------
    18   1.136...  192.168.31.208    93.184.216.34     HTTP      GET / HTTP/1.1
    20   1.221...  93.184.216.34     192.168.31.208    HTTP      HTTP/1.1 200 OK (text/html)
    ```

---

### ### Protocol 4: ICMP (Internet Control Message Protocol)

* **Wireshark Filter:** `icmp`
* **Description:** The `ping google.com` command used the ICMP protocol to send "Echo request" packets to the Google server. The server then sent back "Echo reply" packets, which allowed the `ping` utility to measure the round-trip time.

* **Example Packets:**
    ```
    No.  Time      Source            Destination       Protocol  Info
    ---  --------  ----------------  ----------------  --------  ----------------------------------
    5    0.512...  192.168.31.208    142.250.196.110   ICMP      Echo (ping) request id=0x01, seq=1/256
    7    0.540...  142.250.196.110   192.168.31.208    ICMP      Echo (ping) reply   id=0x01, seq=1/256
    ```

## 4. Conclusion

The packet capture was successful in identifying the fundamental protocols involved in everyday internet use. The analysis demonstrates the logical flow of network communication: **DNS** to find the server, **TCP** to establish a connection, **HTTP** to transfer the website data, and **ICMP** for network diagnostics. This exercise highlights Wireshark's utility as a powerful tool for network visibility and troubleshooting.
