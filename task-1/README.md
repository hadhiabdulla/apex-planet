# Task 1 - Foundation & Environment Setup

Window: Days 1-12. Deliverables for this task, per the task sheet:

1. Lab setup report with screenshots.
2. This GitHub repository with notes and a Linux cheat-sheet.
3. A short screen-recording walkthrough of the lab.

## Aim

Cover the fundamentals the task asks for - the CIA triad, common threat types and attack
vectors, Linux basics, networking basics and cryptography basics - and prove them on a
working lab, not just on paper.

## Environment

No laptop was available, so the whole lab runs on an Android phone.

| Layer | What is used |
| --- | --- |
| Terminal | Termux (F-Droid build) |
| Attacker system | Kali Linux userland inside Termux through `proot-distro` (no root needed) |
| Target 1 | The phone itself (loopback), with a throwaway HTTP service started for the scan |
| Target 2 | `scanme.nmap.org`, the host Nmap publishes for testing scanners |
| Crypto / hashing | `openssl`, `sha256sum` (both inside the Kali userland) |
| Scanning | `nmap -sT` (TCP connect scan - a raw SYN scan needs root, which a phone does not give) |
| Network debugging | `netcat` |
| Packet analysis | `tshark` on a capture exported from the phone, plus `curl -v` / `openssl s_client` for TLS |

A VirtualBox Kali VM and Metasploitable2 (as written in the task sheet) need a desktop
machine. On a phone the honest equivalent is a real Kali userland plus an authorised
external target, which is what is used here.

## Setup steps

```bash
# 1. Termux, then a real Kali userland
pkg update && pkg install proot-distro -y
proot-distro install kali
proot-distro login kali

# 2. Tools inside Kali
apt update && apt install -y nmap netcat-traditional openssl dnsutils tshark curl
cat /etc/os-release | head -3
```

Screenshot slot - Kali identity on the phone:

```
screenshots/01-kali-os-release.png
```

## Method and results

### 1. Linux basics: navigation, files, permissions

```bash
cd ~ && mkdir -p lab && cd lab
echo "lab note: CIA triad = confidentiality, integrity, availability" > notes.txt
ls -l notes.txt          # -rw-r--r--  world readable
chmod 600 notes.txt      # owner read/write only
ls -l notes.txt          # -rw-------
```

Screenshot slot:

```
screenshots/02-linux-permissions.png
```

### 2. Integrity: hashing

```bash
sha256sum notes.txt
openssl dgst -sha256 notes.txt
```

Change one character in the file and hash again - the digest changes completely, which is
what makes hashing usable for integrity checking.

### 3. Confidentiality: symmetric encryption with OpenSSL

```bash
openssl enc -aes-256-cbc -pbkdf2 -in notes.txt -out notes.enc -k Lab26
head -c 32 notes.enc | base64          # ciphertext, unreadable
openssl enc -d -aes-256-cbc -pbkdf2 -in notes.enc -out notes.dec -k Lab26
cat notes.dec                          # original text back
```

Screenshot slot:

```
screenshots/03-openssl-roundtrip.png
```

Asymmetric side of the same idea, checked with a real site's certificate chain:

```bash
openssl s_client -connect github.com:443 -servername github.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates
```

### 4. Networking basics: DNS, ports, services

```bash
dig +short github.com
nohup python3 -m http.server 8000 >/dev/null 2>&1 &   # a throwaway local service
nmap -sT -p 22,80,8000 127.0.0.1
```

Result: 22 and 80 closed, `8000/tcp open http-alt` - the service that was just started.

Authorised external target:

```bash
nmap -Pn -sT -p 22,80,443 scanme.nmap.org
```

Screenshot slot:

```
screenshots/04-nmap-scan.png
```

### 5. Network debugging with netcat

```bash
nc -l 4444 &
echo "hello from client" | nc -q 1 127.0.0.1 4444
```

The listener prints `hello from client`: a full TCP exchange, useful for banner grabbing
and for checking whether a service is really listening.

### 6. Packet analysis

A live capture needs root, which a phone does not give, so the capture is taken with
PCAPdroid (VPN-based, no root) and analysed with `tshark`:

```bash
tshark -r capture.pcap -Y "http" -T fields -e ip.src -e ip.dst -e http.host
tshark -r capture.pcap -Y "dns" -T fields -e dns.qry.name | head
```

Screenshot slot:

```
screenshots/05-tshark-analysis.png
```

## Notes

### CIA triad

- **Confidentiality** - only authorised parties read the data. Encryption, access control.
- **Integrity** - data is not altered unnoticed. Hashing, signatures, checksums.
- **Availability** - data and services are there when needed. Redundancy, backups, DDoS defence.

### Threat types and attack vectors

| Threat | What it looks like |
| --- | --- |
| Phishing | Mail or SMS that imitates a trusted sender to steal credentials |
| Malware | Trojans, infostealers, ransomware delivered by attachment or fake installer |
| DDoS | Flooding a service until it stops answering |
| SQL injection | Input that escapes into a query and changes it |
| Brute force | Guessing credentials at scale, usually against a login or SSH |
| Ransomware | Encryption of data with a payment demand, usually after an initial foothold |

Vectors: social engineering (pretexting, urgency, authority), wireless (rogue AP, evil
twin), insider threat (misuse of legitimate access).

### Linux cheat-sheet

```bash
pwd / ls -la / cd /path            # navigation
cp -r / mv / rm -rf                # copy, move, delete
chmod 600 file                     # rw for owner, nothing for group and others
chmod 755 dir                      # rwx owner, r-x others
chown user:group file              # change ownership
ps aux | grep name                 # running processes
ss -ltnp                           # listening sockets
apt update && apt install pkg      # package management
dpkg -l | grep pkg                 # installed packages
ip a / ip r                        # addresses and routes
dig +short domain / nslookup       # DNS lookups
ping -c 4 host                     # reachability
traceroute host                    # path to host
netstat -tulpn                     # ports and owners
```

### Networking basics

- **OSI** - Physical, Data Link, Network, Transport, Session, Presentation, Application.
- **TCP/IP** - Link, Internet (IP), Transport (TCP/UDP), Application (HTTP, DNS, SSH).
- **DNS** - name to address resolution; A/AAAA records, caching, and why DNS is a common
  attack surface (spoofing, tunnelling).
- **HTTP vs HTTPS** - HTTPS is HTTP inside TLS: the certificate proves the server's
  identity and the handshake derives the session keys.
- **IP addressing** - private ranges (10/8, 172.16/12, 192.168/16), subnet masks, NAT,
  and why a phone on mobile data sits behind carrier NAT.

### Cryptography basics

- Symmetric (AES) - one shared key, fast, used for bulk data.
- Asymmetric (RSA/ECC) - public and private key, used for key exchange and signatures.
- Hashing (SHA-256) - one way, fixed length, used for integrity and password storage.
- Certificates and TLS - a CA signs the server's public key, the client verifies the chain
  before any data is sent.

## Tools covered in this task

| Tool | Use here |
| --- | --- |
| nmap | Port and service discovery on the loopback target and on `scanme.nmap.org` |
| netcat | TCP listener and client, banner grabbing, service checks |
| openssl | AES encryption round-trip, hashing, certificate inspection |
| tshark | Reading a capture: HTTP hosts and DNS queries |
| Wireshark / Burp Suite | Desktop tools; not runnable on the phone, replaced as described above |

## Screenshots

Drop the phone screenshots into `screenshots/` with the names used above.
