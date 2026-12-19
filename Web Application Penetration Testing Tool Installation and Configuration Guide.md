# Web Application Penetration Testing Tool Installation and Configuration Guide

## Introduction

This guide installs and configures the tools used in the testing methodology, on a Linux host. It assumes Kali or another Debian-based system. Most tools install in one of three ways, a Go install, a Python install through pipx, or a package from the distribution, so the sections below group them that way.

The part that needs real care is the API keys. The passive-recon tools, subfinder and amass, only reach their full coverage once you give them keys for the data sources they query. Section 3 covers that and is the main reason this guide exists.

Set up the prerequisites first:

```bash
# Core build and runtime dependencies
sudo apt update
sudo apt install -y golang-go python3 python3-pip pipx git curl jq
pipx ensurepath

# Put Go-installed binaries on your PATH
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

Everything below installs into your user account, so nothing needs root beyond the package installs.

## Install the Tools

The Go-based tools cover most of recon and scanning:

```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest
go install -v github.com/ffuf/ffuf/v2@latest
go install -v github.com/hahwul/dalfox/v2@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/PentestPad/subzy@latest
```

After installing nuclei, pull its templates:

```bash
nuclei -update-templates
```

The Python tools go in isolated environments through pipx:

```bash
pipx install arjun
pipx install git-dumper
```

The rest come from the distribution or a git clone:

```bash
# From the Kali or Debian repositories
sudo apt install -y amass sqlmap whatweb nmap seclists

# jwt_tool, cloned and set up by hand
git clone https://github.com/ticarpi/jwt_tool ~/tools/jwt_tool
pip3 install -r ~/tools/jwt_tool/requirements.txt

# testssl.sh, a self-contained script
git clone --depth 1 https://github.com/drwetter/testssl.sh ~/tools/testssl.sh

# cloud_enum, for open cloud storage
git clone https://github.com/initstring/cloud_enum ~/tools/cloud_enum
pip3 install -r ~/tools/cloud_enum/requirements.txt
```

The intercepting proxy is a manual download. Install Burp Suite from portswigger.net or Caido from caido.io, and launch it once so it generates the CA certificate that section 4 installs.

## Configure API Keys

Subfinder and amass run without keys, but they find far more once they can query authenticated data sources. These are the only tools in the methodology that need keys, and the sources below are free.

Get a key from each source you want to use. Create a free account on each, then copy the key from its account or API settings page:

- Shodan, at account.shodan.io
- Censys, which issues an API ID and a secret from search.censys.io
- SecurityTrails, from securitytrails.com
- VirusTotal, from virustotal.com
- A GitHub personal access token with no scopes, from your GitHub developer settings, used to search public code and subdomains

Configure subfinder. Run it once against any domain to generate the config file, then add the keys:

```bash
subfinder -d example.com -silent >/dev/null   # first run writes the default config
nano ~/.config/subfinder/provider-config.yaml
```

The file maps each source to one or more keys. Censys takes the ID and secret joined by a colon:

```yaml
shodan:
  - YOUR_SHODAN_KEY
securitytrails:
  - YOUR_SECURITYTRAILS_KEY
virustotal:
  - YOUR_VIRUSTOTAL_KEY
github:
  - YOUR_GITHUB_TOKEN
censys:
  - YOUR_CENSYS_API_ID:YOUR_CENSYS_SECRET
```

Configure amass. Amass reads a datasources file from `~/.config/amass/`, where each source carries its credentials:

```yaml
datasources:
  - name: Shodan
    creds:
      account:
        apikey: YOUR_SHODAN_KEY
  - name: SecurityTrails
    creds:
      account:
        apikey: YOUR_SECURITYTRAILS_KEY

# config.yaml in the same directory points at this file:
# datasources: "/home/youruser/.config/amass/datasources.yaml"
```

The exact path and schema shift between amass versions, so confirm them against the config your installed version ships. Keep every key out of the methodology repo and any shared notes, because these keys are tied to your own accounts and quota.

## Proxy and Traffic Interception

The methodology routes requests through an intercepting proxy so every request is logged and repeatable. Burp and Caido both listen on `127.0.0.1:8080` by default.

Trust the proxy’s CA certificate so TLS does not break when tools go through it. Export the CA from the proxy, in Burp under Proxy settings and the import or export CA certificate option, save it as a `.crt`, then install it:

```bash
# Trust the proxy CA system-wide on Debian or Kali
sudo cp burp-ca.crt /usr/local/share/ca-certificates/burp.crt
sudo update-ca-certificates
```

Send a tool through the proxy to confirm its traffic shows up in the history:

```bash
curl -sk --proxy http://127.0.0.1:8080 https://target.com
nuclei -proxy http://127.0.0.1:8080 -u https://target.com
```

Many tools also honor the `HTTP_PROXY` and `HTTPS_PROXY` environment variables, so exporting these once routes most of your tooling through the proxy for the session:

```bash
export HTTP_PROXY=http://127.0.0.1:8080
export HTTPS_PROXY=http://127.0.0.1:8080
```

## Verify the Setup

Confirm every binary is present and the keys resolve before an engagement.

```bash
# Each tool should be on PATH
for t in subfinder httpx katana nuclei interactsh-client ffuf dalfox gau subzy amass sqlmap whatweb nmap arjun git-dumper; do
  command -v "$t" >/dev/null && echo "ok: $t" || echo "MISSING: $t"
done
```

Check versions on the core scanners:

```bash
subfinder -version
httpx -version
nuclei -version
ffuf -V
```

Confirm the API keys load by running a verbose passive enumeration against a domain you own, and watch for sources skipped over a missing key:

```bash
subfinder -d yourdomain.com -all -v 2>&1 | grep -i "could not"
```

If that command prints nothing and the enumeration returns subdomains from the keyed sources, the configuration is working and the toolkit matches what the methodology assumes.
