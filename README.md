# 1Recon
1Recon is an automated framework for penetration testing and bug bounty, combining subdomain enumeration, DNS validation, port scanning, HTTP probing, technology detection, directory enumeration, and web crawling.

# 1Recon

Modern Reconnaissance Automation Framework

1Recon is a Bash-based reconnaissance automation framework designed to streamline the initial information-gathering phase of penetration testing and bug bounty assessments.

It combines multiple reconnaissance and enumeration tools into a single workflow, helping security researchers discover subdomains, validate DNS records, identify open ports and services, detect web technologies, enumerate directories, crawl web applications, and organize reconnaissance results.

> **Author:** Farhan Khan

---

## Features

* 🔎 Subdomain enumeration using **Subfinder**
* 🔎 Subdomain discovery using **Assetfinder**
* 🧹 Automatic result deduplication
* 🌐 DNS validation using **dnsx**
* 🔍 Port and service scanning using **Nmap**
* 🌐 HTTP probing using **ProjectDiscovery httpx**
* 🛠️ Technology detection using **Wappalyzer**
* 📁 Directory enumeration using **Gobuster**
* 🕷️ Web crawling using **Katana**
* 📋 WHOIS information gathering
* 📊 Organized output for each target
* 🎨 Colored terminal output and status messages
* ⚙️ Automatic dependency detection

---

## Reconnaissance Workflow


                    ┌───────────────┐
                    │ Target Domain │
                    └───────┬───────┘
                            │
                            ▼
                  ┌───────────────────┐
                  │ Subdomain Discovery│
                  │ Subfinder/Assetfinder
                  └─────────┬─────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │ Deduplication│
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ DNS Validation│
                    │     dnsx      │
                    └──────┬───────┘
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Nmap          HTTPX         WHOIS
       Port Scan      Web Probing    Information
             │             │
             │             ▼
             │       Technology Detection
             │             │
             │             ▼
             │       Directory Enumeration
             │             │
             └─────────────┼─────────────┘
                           ▼
                       Katana
                     Web Crawling
                           │
                           ▼
                    Organized Results


## Requirements

1Recon is designed for Linux-based environments such as:

* Kali Linux
* Ubuntu
* Debian
* Parrot OS

### Required

* Bash
* Subfinder
* Assetfinder
* dnsx
* Nmap
* ProjectDiscovery httpx
* WHOIS
* Wappalyzer
* Gobuster
* Katana

The script automatically checks whether the required tools are available before executing their respective modules.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/farhangittt/1Recon.git
```

Move into the project directory:

```bash
cd 1Recon
```

Make the script executable:

```bash
chmod +x 1Recon.sh
```


## Usage

Run 1Recon against a target domain:

```bash
./1Recon.sh -d example.com
```

Display the help menu:

```bash
./1Recon.sh -h
```

### Options

| Option | Description   |
| ------ | ------------- |
| `-d`   | Target domain |
| `-h`   | Display help  |

---

## Output

Results are organized inside an output directory for each target:

```text
output/
└── example.com/
    ├── subfinder.txt
    ├── assetfinder.txt
    ├── all_subdomains.txt
    ├── validated_subdomains.txt
    ├── nmap_results.txt
    ├── httpx_results.txt
    ├── whois.txt
    ├── wappalyzer.txt
    ├── gobuster.txt
    └── katana_urls.txt
```

The script creates the target-specific output directory automatically.

---

## Modules

### 1. Subdomain Enumeration

1Recon uses multiple sources for subdomain discovery:

* Subfinder
* Assetfinder

The discovered results are combined and sorted to remove duplicates.

### 2. DNS Validation

Discovered subdomains are validated using `dnsx`.

The validated results are stored in:

```text
validated_subdomains.txt
```

### 3. Port Scanning

Nmap is used to identify open TCP ports and services.

The script enables service/version detection and scans the top TCP ports.

Results are stored in:

```text
nmap_results.txt
```

### 4. HTTP Probing

ProjectDiscovery's `httpx` is used to identify accessible HTTP services and gather information such as:

* HTTP status codes
* Page titles
* Detected technologies
* Redirect information

### 5. WHOIS Enumeration

WHOIS information is collected for the target domain and stored separately.

### 6. Technology Detection

Wappalyzer is used to identify technologies used by discovered web targets.

### 7. Directory Enumeration

Gobuster performs directory enumeration against validated targets using a wordlist.

### 8. Web Crawling

Katana crawls discovered targets to identify URLs and additional attack-surface information.

---

## Example

```bash
./1Recon.sh -d example.com
```

Example workflow:

```text
[+] Checking Required Tools

[*] Subfinder Enumeration
[+] Subfinder found X subdomains

[*] Assetfinder Enumeration
[+] Assetfinder found X subdomains

[*] Deduplication
[+] Unique subdomains collected: X

[*] DNS Validation
[+] Valid subdomains: X

[*] Nmap Port Scanning
[*] HTTP Probing
[*] WHOIS Lookup
[*] Wappalyzer Detection
[*] Gobuster Enumeration
[*] Katana Crawling

[+] 1Recon enumeration completed successfully
```

---

## Use Cases

1Recon can be useful during:

* Web application penetration testing
* Bug bounty reconnaissance
* Attack-surface discovery
* Security assessments
* CTF/lab environments
* Authorized reconnaissance

---

## Disclaimer

**1Recon is intended for authorized security testing and educational purposes only.**

Do not use this tool against systems, domains, or applications without explicit authorization.

The author is not responsible for misuse or damage caused by this tool.

Always ensure that your reconnaissance activities comply with applicable laws, regulations, and the target organization's rules of engagement.

---

## Project Status

🚧 **Active Development**

New reconnaissance modules and improvements may be added over time.

---

## Author

**Farhan Khan**

Cybersecurity Student | Penetration Testing

GitHub:
`https://github.com/farhangittt`
