# network-traffic-analysis-wireshark
Packet capture and port scan analysis using Wireshark and Nmap
# network-traffic-analysis-wireshark

Packet capture and port scan analysis using Wireshark and Nmap.

> **Labmentix Cybersecurity Training Program, 15-Day Project**
> **Student:** Sandip Mahale | **Batch:** SCL-2026-01660 | **Trainer:** Ganesh Kuche
> **Domain:** Network Security | **Level:** Beginner

---

## Overview

This project captures live network traffic and analyses it the way a SOC analyst would during a first-level alert review. I built a small practice lab on a Kali Linux VM with three services on non-standard ports, generated normal traffic as a baseline, and then ran an Nmap SYN scan to create suspicious activity to hunt for.

The scan was identified at packet level using TCP flags, Wireshark display filters and statistics. I also recovered cleartext credentials, wrote a simple threshold-based detection, and mapped the activity to MITRE ATT&CK.

## Repository Contents

| File | Description |
|------|-------------|
| [`Network Traffic Analysis Report.pdf`] 
| Full project report with methodology, screenshots, findings and conclusions |
| `lab.pcap` | Evidence capture (2,104 packets, 157 kB) |
| `README.md` | This file |

**Evidence integrity (SHA256 of `lab.pcap`):**
```
db3f72d7fd4f827950d3d8185e6dd936366517f0a76592d0d359a330a98ce68b
```

## Lab Environment

| Tool | Version | Purpose |
|------|---------|---------|
| Kali Linux (VirtualBox) | 6.16.8 | Lab host |
| Wireshark / TShark | 4.6.0 | Packet analysis (GUI and CLI) |
| tcpdump | 4.99.5 | Saving the capture to `lab.pcap` |
| Nmap | 7.95 | SYN scan and service detection |
| Python 3 | 3.13.9 | Lab services and detection script |
| curl / netcat | system default | Generating baseline traffic |

Three mock services run on `127.0.0.1` only (script in Appendix A of the report):

- FTP-style service on port **2121** (always rejects the login)
- Telnet-style service on port **2323** (shows a login banner)
- Web server on port **8080**

Traffic was captured on the loopback interface (`lo`). No real network or third-party system was involved.

## Methodology

1. **Set up** the lab services and confirmed the ports were in LISTEN state.
2. **Captured** traffic with `sudo tcpdump -i lo -w lab.pcap`.
3. **Generated baseline traffic:** plain HTTP, HTTP Basic auth, an FTP login attempt and a telnet-style connection.
4. **Ran the SYN scan:** `sudo nmap -sS -p 1-1024,2121,2323,8080 -T4 127.0.0.1`
5. **Overview:** `capinfos` and Wireshark Statistics → Conversations → TCP.
6. **Spotted the scan** with TCP flag display filters.
7. **Found the open ports** from the SYN,ACK replies.
8. **Looked for cleartext credentials** in HTTP and FTP.
9. **Identified services** with `nmap -sV`.
10. **Wrote a simple detection** (threshold-based) and tested it on the capture.

## Key Findings

| # | Finding | Severity |
|---|---------|----------|
| 1 | TCP SYN port scan: 1,027 SYN packets from source port `54866` in about 5 ms, window size 1024, MSS-only header, TTL 37 to 59, answered with 1,024 RST,ACK | High (reconnaissance) |
| 2 | HTTP Basic credentials sent in clear text (Base64 is encoding, not encryption) | High |
| 3 | FTP `USER` / `PASS` visible in clear text on port 2121 | High |
| 4 | Telnet-style service on port 2323 sends its banner and login prompt unencrypted | Medium |
| 5 | Three open ports on non-standard numbers (2121, 2323, 8080) | Medium |
| 6 | Wireshark did not decode FTP on port 2121 until **Decode As** was set | Info (analyst caution) |

## Useful Wireshark Filters

```text
tcp.flags.syn==1 && tcp.flags.ack==0                      # new connection attempts (SYN only)
tcp.flags.reset==1                                         # reset packets
tcp.flags.syn==1 && tcp.flags.ack==1 && tcp.dstport==54866 # replies from open ports
http.authbasic                                             # HTTP Basic authentication
```

Extract FTP credentials from the command line (port 2121 decoded as FTP):

```bash
tshark -r lab.pcap -d tcp.port==2121,ftp \
  -Y 'ftp.request.command=="USER" || ftp.request.command=="PASS"' \
  -T fields -e ftp.request.command -e ftp.request.arg
```

## Detection Logic

A port scan is one source touching many different destination ports in a short time. The detection groups first-SYN packets by one-second window, source address and source port, and raises an alert when more than **100 distinct ports** are touched. On `lab.pcap` it flagged the scan (source port 54866, 1,027 ports) and none of the four normal connections. The threshold must be tuned on real networks, since vulnerability scanners and monitoring tools can also trigger it. The full command is in Step 10 of the report.

## MITRE ATT&CK Mapping

- **T1046**: Network Service Discovery (the port scan)
- **T1040**: Network Sniffing (risk: cleartext credentials readable by anyone on the path)

## Recommendations

- Close unused ports.
- Replace FTP, telnet and HTTP Basic with SFTP, SSH and HTTPS.
- Alert on many ports per source per second.
- Log and review RST spikes.

## Limitations

- Everything ran on one machine over loopback, so timing is unrealistically fast.
- The services are mock services, not real FTP or telnet servers.
- The detection has not been tested against real production traffic.

## Future Scope

- Two-VM lab (attacker and victim) on a host-only network.
- Compare other scan types (TCP connect, FIN, NULL, Xmas, UDP).
- Capture the same logins over SSH, SFTP and HTTPS to show what encryption changes.
- Port the detection to Suricata or Zeek and send alerts to a SIEM (Splunk or ELK).

## How to Reproduce

```bash
# 1. Start the lab services (script in Appendix A of the report)
python3 lab_services.py &

# 2. Capture on loopback
sudo tcpdump -i lo -w lab.pcap

# 3. Generate baseline traffic, then run the scan
sudo nmap -sS -p 1-1024,2121,2323,8080 -T4 127.0.0.1

# 4. Open the capture
wireshark lab.pcap &
```

> ⚠️ Only scan systems you own or have written permission to test.
> Credentials in this repo (`admin:Passw0rd`, `admin:Passw0rd123`) are dummy values from a local lab.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Book: TCP SYN Scan](https://nmap.org/book/synscan.html)
- [MITRE ATT&CK T1046](https://attack.mitre.org/techniques/T1046/)
- [MITRE ATT&CK T1040](https://attack.mitre.org/techniques/T1040/)
- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 7617: HTTP Basic Authentication](https://www.rfc-editor.org/rfc/rfc7617)

## Author

**Sandip Mahale** ([@M5andip](https://github.com/M5andip))
