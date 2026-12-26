# Lab 02: Network Traffic Investigation with Wireshark

## Overview

This lab focused on capturing and analyzing network traffic using Wireshark in a Kali Linux virtual machine.

The objective was to develop foundational SOC analyst skills by identifying network protocols, examining DNS traffic, analyzing TCP conversations, and investigating an external IP address.

## Tools Used

- Kali Linux
- Wireshark 4.6.10
- Network interface: eth0

## Investigation 1: Initial Packet Capture

Captured network traffic for approximately 30–60 seconds.

**Findings:**
- Total packets captured: 21
- Protocols identified: TCP, DNS, TLS
- Multiple source and destination IP addresses observed.

**Analysis:**

The capture contained several common network protocols. TCP provides reliable communication, DNS resolves domain names, and TLS encrypts network communications.

## Investigation 2: DNS Traffic Analysis

Applied the Wireshark display filter:

```text
dns
```

**Findings:**
- DNS packets: 6
- Domain names observed: Yes
- Example domain: `splunkcloud.com`
- DNS traffic observed: Responses

**Analysis:**

DNS responses provide information returned by DNS servers, such as IP addresses associated with requested domains. The presence of DNS responses alone does not establish whether the original queries were captured.

## Investigation 3: TCP Traffic Analysis

Applied the display filter:

```text
tcp
```

**Findings:**
- TCP packets: 15
- Port 443 observed
- Example TCP information: `443 → 33106 [RST]`
- Repeated communication between source and destination IP addresses: Yes

**Analysis:**

Port 443 is commonly associated with HTTPS traffic. Port 33106 was likely a temporary client-side port.

The TCP RST flag indicates that a connection was reset. This is not automatically malicious but may warrant investigation depending on the surrounding activity.

## Investigation 4: TCP Conversations

Navigated to:

Statistics → Conversations → TCP

**Findings:**
- TCP conversations: 2
- Highest packet count: 9
- IP address associated with the highest packet count: `23.48.xxx.xxx`
- One conversation significantly larger than the others: No

**Analysis:**

TCP conversations help analysts identify which systems are communicating and how much traffic is exchanged.

No significantly larger conversation was observed in this capture.

## Investigation 5: External IP Investigation

Applied the display filter:

```text
ip.addr == 23.48.xxx.xxx
```

**Findings:**
- IP address: `23.48.xxx.xxx`
- Observed as: Both source and destination
- Protocols: TCP and TLS
- Ports observed: 443 and 33106

**Analysis:**

The communication was consistent with encrypted web traffic. However, TLS encryption and the use of port 443 do not independently establish that the connection is safe.

Additional investigation would be necessary to determine the destination's reputation and the process responsible for initiating the connection.

## SOC Analyst Assessment

An unfamiliar external IP address should be investigated to determine whether it is associated with malicious infrastructure or unexpected network activity.

Additional investigation could include:

- Reviewing endpoint logs to identify the process responsible for the connection.
- Checking security alerts for suspicious activity.
- Reviewing DNS logs to identify associated domains.
- Examining firewall logs for connection history.
- Checking threat intelligence sources for known malicious indicators.

**Final Classification: Undetermined**

The available packet capture did not provide sufficient evidence to classify `23.48.xxx.xxx` as malicious or definitively benign.

## Skills Demonstrated

- Network traffic capture and analysis
- Wireshark display filters
- DNS investigation
- TCP/IP fundamentals
- TLS and HTTPS analysis
- TCP conversation analysis
- External IP investigation
- SOC incident assessment

## Key Takeaway

This lab demonstrated how network traffic can be captured and investigated to understand communication between systems.

One important lesson was that encrypted traffic is not automatically safe. SOC analysts must examine the surrounding evidence before determining whether network activity is legitimate or suspicious.

**Lab Status:** Completed
