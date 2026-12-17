## Introduction

This guide installs and configures every tool the methodology runbook uses, on a fresh Kali Linux 2026.3 machine. Work through it in order. The base system preparation sets up the package sources and the Go and Python toolchains the later sections build on; each group of tools then maps to the runbook phases that use it; and the final two sections cover the API keys several tools need and a verification pass.

Kali already ships a number of these tools (nmap, ffuf, theHarvester, Burp Suite, searchsploit, SecLists, exiftool), so those steps confirm or update the package rather than build from source. Commands that change the system are shown with sudo; the Go and pip installs run as your normal user. Every install command comes from the tool's official source, linked at its first mention.

## Base system preparation

Start from an up-to-date system and the two language toolchains most of these tools build on. Update the package index and installed packages first:

```bash
sudo apt update && sudo apt full-upgrade -y
```

Install the [Go](https://go.dev) toolchain, which the ProjectDiscovery tools, gau, anew and gowitness compile with:

```bash
sudo apt install -y golang-go
```

Put the Go binary directory on your PATH so the compiled tools are runnable, then reload the shell:

```bash
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> ~/.bashrc && source ~/.bashrc
```

Install pipx for the Python tools that are best kept in their own environments, and add its bin directory to PATH:

```bash
sudo apt install -y pipx && pipx ensurepath
```

Install the build and runtime dependencies the tools call for: libpcap-dev for naabu's packet capture, chromium for gowitness's headless screenshots, and git and jq for cloning and JSON handling:

```bash
sudo apt install -y libpcap-dev chromium git jq
```

Install the shared data Kali packages directly: [SecLists](https://www.kali.org/tools/seclists/) (wordlists under /usr/share/seclists) and exiftool (used by MetaFinder and for manual metadata work):

```bash
sudo apt install -y seclists exiftool
```

## Passive discovery and OSINT tools

These cover Phase 1 and Phase 7. Install [bbot](https://github.com/blacklanternsecurity/bbot) with pipx; it needs Linux and Python 3.9 or newer:

```bash
pipx install bbot
```

[SiteDorks](https://github.com/Zarcolio/sitedorks) runs on a default Kali Python 3 install with no extra packages. Clone it and run its installer:

```bash
git clone https://github.com/Zarcolio/sitedorks && cd sitedorks && bash install.sh
```

Install [gau](https://github.com/lc/gau) with Go:

```bash
go install github.com/lc/gau/v2/cmd/gau@latest
```

Install [uncover](https://github.com/projectdiscovery/uncover) with Go; it reads the provider keys set in the API keys section:

```bash
go install -v github.com/projectdiscovery/uncover/cmd/uncover@latest
```

Install [MetaFinder](https://github.com/Josue87/MetaFinder) from PyPI (Python 3.6+):

```bash
pip3 install metafinder
```

[theHarvester](https://github.com/laramies/theHarvester) ships with Kali. Install or update it from the repo:

```bash
sudo apt install -y theharvester
```

Install [trufflehog](https://github.com/trufflesecurity/trufflehog) with the official script, which places the binary in /usr/local/bin:

```bash
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin
```

If you would rather not pipe a script to a shell, build it with Go instead:

```bash
go install github.com/trufflesecurity/trufflehog/v3@latest
```

[dehashed](https://dehashed.com) is used through its HTTP API, so there is nothing to install. It needs a paid API key, set as environment variables in the API keys section; the runbook's query uses curl, which Kali already has.

## Active scanning tools

These cover Phases 2 through 6. The ProjectDiscovery scanners (naabu, httpx, nuclei, and uncover above) can be installed together with their tool manager, [pdtm](https://github.com/projectdiscovery/pdtm), which places the binaries in \~/.pdtm/go/bin and adds that to PATH:

```bash
go install -v github.com/projectdiscovery/pdtm/cmd/pdtm@latest && pdtm -ia
```

The individual installs below are the alternative. Install [naabu](https://github.com/projectdiscovery/naabu) with Go; it uses the libpcap-dev library from the base setup for packet capture:

```bash
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
```

nmap is part of the Kali base install. Confirm or install it:

```bash
sudo apt install -y nmap
```

Install [httpx](https://github.com/projectdiscovery/httpx) with Go:

```bash
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
```

Install [gowitness](https://github.com/sensepost/gowitness) v3 with Go; it drives the headless chromium from the base setup to take screenshots:

```bash
go install github.com/sensepost/gowitness@latest
```

Install [nuclei](https://github.com/projectdiscovery/nuclei) with Go, then pull the community templates; it also auto-updates them on first run:

```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -update-templates
```

## Triage, exploitation and reporting tools

These cover Phases 5, 8, 9 and 10. Clone [eyeballer](https://github.com/BishopFox/eyeballer), install its Python dependencies, then download the pretrained weights (bishop-fox-pretrained-vN.h5) from the repo's Releases page into the project directory:

```bash
git clone https://github.com/BishopFox/eyeballer && cd eyeballer && pip3 install -r requirements.txt
# Download the weights
wget https://github.com/BishopFox/eyeballer/releases/download/3.0/bishop-fox-pretrained-v3.h5
```

[ffuf](https://github.com/ffuf/ffuf) is packaged by Kali:

```bash
sudo apt install -y ffuf
```

searchsploit comes from the [exploitdb](https://www.exploit-db.com/searchsploit) package:

```bash
sudo apt install -y exploitdb
```

The [o365spray](https://github.com/0xZDH/o365spray) README documents the run commands but not the install. Clone it and install its requirements, then run it with python3:

```bash
git clone https://github.com/0xZDH/o365spray && cd o365spray && pip3 install -r requirements.txt
```

[Burp Suite](https://portswigger.net/burp) Community Edition ships with Kali. Confirm or install it:

```bash
sudo apt install -y burpsuite
```

Install [anew](https://github.com/tomnomnom/anew) with Go:

```bash
go install github.com/tomnomnom/anew@latest
```

## API keys and configuration

Several tools do little without API keys, and with keys in place they reach far more sources. Set them once here.

bbot reads keys from its YAML config, created on first run at \~/.config/bbot/bbot.yml. Add each service under modules; the module names are listed by `bbot -l`:

```yaml
modules:
  shodan_dns:
    api_key: YOUR_SHODAN_KEY
  securitytrails:
    api_key: YOUR_SECURITYTRAILS_KEY
```

uncover reads its provider keys from \~/.config/uncover/provider-config.yaml or from environment variables. The variables are the quickest route; Shodan, Censys and FOFA are shown here, and uncover's config file lists the rest (Quake, ZoomEye, Netlas and others):

```bash
export SHODAN_API_KEY=YOUR_SHODAN_KEY
export CENSYS_API_ID=YOUR_ID
export CENSYS_API_SECRET=YOUR_SECRET
export FOFA_EMAIL=YOUR_EMAIL
export FOFA_KEY=YOUR_KEY
```

dehashed's API needs a paid key and the account email. The runbook's curl reads them from two variables:

```bash
export DEHASHED_EMAIL=you@example.com
export DEHASHED_KEY=YOUR_DEHASHED_KEY
```

theHarvester reads keys from \~/.theHarvester/api-keys.yaml. Add a key under each service you use, matching the structure already in the file (securityTrails, shodan, hunter and others):

```yaml
apikeys:
  securityTrails:
    key: YOUR_SECURITYTRAILS_KEY
  shodan:
    key: YOUR_SHODAN_KEY
```

Put the export lines in \~/.bashrc so they survive a new shell. Keep this file out of version control; it holds live credentials.

## Verification

Confirm each tool resolves and reports a version or help banner. A "command not found" points back to a PATH or install step above, usually the Go bin directory or pipx path.

```bash
bbot --version
gau --version
uncover -version
metafinder -v
theHarvester -h | head -n 1
trufflehog --version
naabu -version
nmap --version | head -n 1
httpx -version
gowitness version
nuclei -version
ffuf -V
searchsploit --version | head -n 1
```

The tools you cloned run from their own directories, so smoke-test them where you cloned them:

```bash
python3 eyeballer/eyeballer.py --help
python3 o365spray/o365spray.py --help
sitedorks -h
```

Confirm nuclei pulled its templates:

```bash
nuclei -templates-version
```

Burp Suite is a GUI; launch it from the menu or by running `burpsuite` to confirm it starts. Once these all return cleanly and the API keys are in place, the runbook's commands will run end to end.
