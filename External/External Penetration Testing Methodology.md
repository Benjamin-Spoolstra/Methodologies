## Introduction

This methodology runs as ten phases. It starts from a signed rules-of-engagement (RoE) document and an agreed scope and works them into thorough testing that keeps full coverage even on networks with thousands of hosts. Before any packet leaves, settle the RoE: confirm written authorization, the exact in-scope domains and CIDRs, excluded assets, the source IPs you will test from, the account-lockout threshold (it governs Phase 8), the test window, and emergency contacts. Then load the scope into `scope_domains.txt` and `scope_ips.txt`. Every command reads from and writes to plain-text files, so each phase hands its output to the next.

## Input and output files

Work from one directory per engagement. Standard file names used throughout:

```
scope_domains.txt   # in-scope root domains, one per line
scope_ips.txt       # in-scope IPs / CIDRs, one per line
hosts.txt           # all resolved hostnames (Phase 1)
live_ips.txt        # responsive IPs (Phase 2)
open_ports.txt      # host:port pairs (Phase 2)
urls_only.txt       # live web URLs (Phase 4)
users.txt           # harvested usernames/emails (Phase 7)
```

Every tool below takes `-l` / `-iL` / `-list` / `-f <file>` or reads stdin, so phases hand off to each other by file.

## Phase 1: Attack Surface Discovery

The goal here is to find every external-facing asset in scope. `bbot` pulls subdomains, certificate-transparency logs, cloud assets and ASN-derived netblocks in one pass; it runs on defaults, but API keys widen the coverage considerably:

```bash
bbot -t scope_domains.txt -p subdomain-enum cloud-enum -rf passive,safe -o ./recon -y
```

Pull resolved names into the working file, then confirm ownership before anything gets scanned:

```bash
grep -rhoE '[a-zA-Z0-9._-]+\.[a-z]{2,}' ./recon/*/subdomains.txt | sort -u > hosts.txt
# merge any ASN/netblock ranges bbot surfaced into scope_ips.txt, then validate ownership
```

Drop CDN-fronted or third-party-owned hosts before Phase 2.

### OSINT & passive discovery

The following passive OSINT runs alongside the bbot pass; because it touches no target infrastructure, run it early and merge every new asset back into the Phase 1 files so it flows downstream.

Dork across Bing, DuckDuckGo and Yahoo with SiteDorks to surface exposed files, directory listings and login portals, sidestepping Google's captcha and blocking:

```bash
# build and run dork queries across Google, Bing, DuckDuckGo, Yahoo or Yandex, per in-scope domain
sitedorks -engine bing -file scope_domains.txt -query 'intitle:"index of"'
# -echo prints the query URLs instead of opening a browser, for piping or review
sitedorks -engine duckduckgo -file scope_domains.txt -query 'ext:bak OR ext:sql' -echo
```

Pull archived endpoints and parameters passively with `gau`; this feeds Phase 9 parameter testing and the JS review:

```bash
cat scope_domains.txt | gau --subs | sort -u > wayback_urls.txt
grep -iE '\.js(\?|$)' wayback_urls.txt | sort -u > js_urls.txt
```

Recover historical A records that expose the real IP behind a CDN or WAF, a direct bypass, then append confirmed origins to the scan scope:

```bash
# resolve via your provider (SecurityTrails, etc.) into origin_ips.txt, then:
cat origin_ips.txt >> scope_ips.txt && sort -u -o scope_ips.txt scope_ips.txt
```

Query Shodan, Censys, FOFA and ZoomEye in one `uncover` pass, by org name and favicon hash, to catch shadow IT outside known ranges:

```bash
# one query across Shodan/Censys/FOFA/ZoomEye (API keys in ~/.config/uncover/provider-config.yaml)
echo 'ssl:"Target Org"' | uncover -e shodan,censys,fofa,zoomeye -f host -silent | anew hosts.txt
# favicon-hash pivot to every host running the same app
echo 'http.favicon.hash:116323821' | uncover -e shodan -f ip -silent | anew hosts.txt
```

Harvest public documents across Google, Bing and Baidu with MetaFinder, then extract their metadata (usernames, email format, software versions, internal paths):

```bash
# find public docs via Google, Bing and Baidu, then extract metadata
metafinder -d target.tld -l 50 -o metafinder_out -go -bi -ba
# Author/Creator fields in the results reveal usernames + email format -> users.txt
```

Build and validate the Phase 8 user list with theHarvester:

```bash
theHarvester -d target.tld -b all -f harvest.html | grep @ | sort -u | anew users.txt
```

Files handed downstream from this phase: new hosts merged into `hosts.txt` (Phases 2 and 4); origin IPs appended to `scope_ips.txt` (Phase 2); `wayback_urls.txt` and `js_urls.txt` to Phase 9; emails into `users.txt` (Phase 8).

## Phase 2: Fast Port Sweep

Next, sweep the full TCP range for open ports. `naabu` is far faster than `nmap` at this volume and reads the scope IP list directly; throttle it to stay under IPS thresholds:

```bash
naabu -list scope_ips.txt -p - -rate 1500 -c 50 -o open_ports.txt
cut -d: -f1 open_ports.txt | sort -u > live_ips.txt
```

Add a quick UDP pass, since DNS, SNMP, and IKE often hide there:

```bash
naabu -list live_ips.txt -p 53,123,161,500,1900 -udp -o open_udp.txt
```

## Phase 3: Service Enumeration

With the open ports known, identify the services behind them. Pointing `nmap`'s version and default-script scans at only those ports skips the host and port discovery naabu already did:

```bash
ports=$(cut -d: -f2 open_ports.txt | sort -un | paste -sd,)
nmap -sV -sC --open -Pn -iL live_ips.txt -p $ports -oA nmap_services
```

Targeted UDP service detection:

```bash
nmap -sU -sV --top-ports 50 -Pn -iL live_ips.txt -oA nmap_udp
```

## Phase 4: Web Triage

Now fingerprint and photograph the web servers on those hosts. `httpx` finds the live ones and their technology, and `gowitness` screenshots them for fast visual triage, shot at 1440x900 to match the 1.6:1 aspect ratio eyeballer expects in Phase 5:

```bash
httpx -l hosts.txt -p 80,443,8080,8443,8000,8888,9443 -silent -o urls_only.txt
gowitness scan file -f urls_only.txt --screenshot-path ./shots --chrome-window-x 1440 --chrome-window-y 900
```

Add `-title -tech-detect -json` to the httpx run when you want fingerprints alongside the URL list.
### ML triage with eyeballer

Classify the Phase 4 screenshots with Bishop Fox's eyeballer, a CNN that flags the shots worth a human look. It scales far better than paging a screenshot gallery by hand.

```bash
# classify the gowitness captures
python3 eyeballer.py --weights bishop-fox-pretrained-v3.h5 predict ./shots/
```

It writes `results.html` (browsable) and `results.csv`, labelling each shot as Login Pages, Webapp, Old-Looking Sites, Custom 404, or Parked Domains. Work the Login Pages and Old-Looking Sites rows first; they are the shortlist to feed Phases 6 and 9. Capture at a native 1.6:1 aspect ratio (for example 1440x900) so the predictions stay accurate.
## Phase 5: Configuration and Exposure Checks

Screenshots won't show misconfigurations, so check for them directly. `nuclei`'s exposure templates cover subdomain takeover, exposed files and panels, and TLS and DNS oversights:

```bash
nuclei -l hosts.txt -tags takeover,exposure,misconfig,ssl,dns -severity info,low,medium,high,critical -o nuclei_exposure.txt
```

Run the takeover templates across the full `hosts.txt`, not just the web-responsive hosts, since dangling DNS records are common at scale.

## Phase 6: Vulnerability Scan

Then scan for known vulnerabilities. Filtering `nuclei`'s CVE, default-login and exposed-panel templates to medium and above cuts the noise:

```bash
nuclei -l urls_only.txt -tags cve,default-login,exposed-panels -severity medium,high,critical -o nuclei_vulns.txt
```

Give edge appliances special attention: Citrix, Ivanti/Pulse, Fortinet, GlobalProtect, RDWeb. Fingerprint their versions from Phases 3 and 4 and match them to current CVEs, since these are the usual source of external criticals.

## Phase 7: OSINT and Credential Prep

Phase 8 needs credentials, so gather them now. Pull breach credentials for the in-scope domains with dehashed:

```bash
while read d; do
  curl -s -u $DEHASHED_EMAIL:$DEHASHED_KEY --get 'https://api.dehashed.com/search' --data-urlencode query=domain:$d >> dehashed_raw.json
done < scope_domains.txt
```

Hunt for leaked secrets in the org's public code:

```bash
trufflehog github --org=<org> --only-verified --json > tru_findings.json
```

Build `users.txt` from the breach data plus the known email format for Phase 8.

## Phase 8: Access Attempts

With findings and credentials in hand, attempt access. Start by matching the confirmed services and versions from Phase 3 to public exploits with `searchsploit`:

```bash
searchsploit --nmap nmap_services.xml
```

Validate users, then spray low-and-slow inside the lockout policy, one password per window:

```bash
o365spray --validate --domain <domain>
o365spray --spray -U users.txt -p 'Winter2026!' --count 1 --lockout 60 --domain <domain>
```

Never exceed the lockout threshold agreed in the RoE, and track attempts per account.

## Phase 9: Manual Probing and Validation

Prove the high-impact leads from Phases 4 through 8 by hand: authentication flows, access control, injection, and business logic, all proxied through Burp. Re-confirm every automated finding before it reaches the report, to kill false positives:

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://<target>/<path>
```

### Content discovery (ffuf)

Run these per host, aimed only at the targets Phase 4 triage flagged (unique apps, portals, custom stacks), not the whole scope. Set `TARGET` and adjust the wordlist paths; `-ac` filters the soft-404s and does the heavy lifting.

```bash
# 1. Directory discovery with soft-404 autocalibration
ffuf -u https://TARGET/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -ac -t 40 -rate 100 -c -o ffuf_dirs.json

# 2. File discovery with tech-driven extensions
ffuf -u https://TARGET/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt -e .php,.aspx,.jsp,.txt,.bak,.old,.zip,.config -ac -mc 200,204,301,302,307,401,403 -t 40 -rate 100 -c

# 3. Recursive discovery, depth-limited
ffuf -u https://TARGET/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-small-directories.txt -recursion -recursion-depth 2 -ac -t 40 -rate 100 -c

# 4. Virtual host discovery on the same IP (filter default-size response)
ffuf -u https://TARGET/ -H "Host: FUZZ.target.tld" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -ac -fs 0 -t 40 -rate 100 -c

# 5. GET parameter name discovery
ffuf -u "https://TARGET/endpoint?FUZZ=test" -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -ac -t 40 -rate 100 -c

# 6. POST body parameter discovery
ffuf -u https://TARGET/endpoint -X POST -d "FUZZ=test" -H "Content-Type: application/x-www-form-urlencoded" -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -ac -t 40 -c

# 7. Numeric value fuzzing for IDOR (filter the miss response)
ffuf -u "https://TARGET/api/user?id=FUZZ" -w <(seq 1 10000) -mc 200 -fr "not found" -t 40 -rate 100 -c

# 8. Authenticated discovery (reuse a captured session)
ffuf -u https://TARGET/FUZZ -H "Cookie: session=REPLACE" -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -ac -t 40 -rate 100 -c
```

For #4 through #7, tune `-fs`/`-fw`/`-fr` once off a baseline response when status codes alone don't separate hits from misses. Feed the discovered paths, plus `js_paths.txt`, into the manual checks below.

### Manual web checklist

Human-judgment checks that scanners and fuzzing can't do: logic, authorization, and context. This leaves out anything Phases 5 and 6 and the ffuf pass already cover.

**Authentication & account logic**

- Account lockout / login rate-limiting (confirms what is safe for the Phase 8 spray)
- Username enumeration via differential responses or timing on login, registration, and reset
- Password reset: token predictability, reset without old password, Host-header poisoning of the link
- MFA logic: step-skipping, 'remember device' handling, backup-code reuse
- JWT: alg:none, unsigned or weak-secret acceptance, kid injection, signature not verified

**Authorization & access control**

- IDOR/BOLA across two accounts of the same role (horizontal)
- Vertical escalation to admin functions or endpoints
- Missing function-level access control, by replaying privileged calls as a lower role
- Mass assignment / parameter tampering (role=admin, isVerified=true)
- Multi-tenant isolation, i.e. whether account A can reach account B's data

**Business logic**

- Workflow bypass: skip, reorder, or replay steps
- Value manipulation: negative quantities, price/currency, coupon reuse
- Race conditions on sensitive actions
- Rate-limiting on OTP, reset, and purchase endpoints

**Server-side injection & request handling**

- SSRF via URL params, webhooks, import-from-URL, and renderers (high external impact)
- SQLi/NoSQLi, SSTI, and OS command injection on functional endpoints
- XXE in XML, SOAP, or upload parsers
- Open redirect in auth/SSO returnUrl or next params
- Host-header injection; CORS with reflected origin plus credentials
- HTTP request smuggling behind a proxy or load balancer

**File handling & upload**

- Upload filter bypass (extension, content-type, magic bytes) and whether the stored file is reachable or executable
- Path traversal in download or export params

**API surface**

- GraphQL introspection, query batching, deep-query DoS
- REST method tampering (GET vs PUT/DELETE), method-override headers
- Walk Swagger/OpenAPI for undocumented or privileged endpoints
- Older API versions still live (/v1 beside /v2); excessive data in responses

**SSO / federation**

- OAuth: redirect\_uri validation, missing or weak state, token leakage via referer
- SAML: unsigned assertions, signature-wrapping

**Client-side & info leakage**

- JS bundles and source maps for hidden endpoints, keys, and feature flags (use the script below)
- Debug params (?debug=true) and stack-trace disclosure
- CSP bypassability, not just presence; clickjacking on state-changing actions

Run the access-control and auth-logic checks first, with two accounts side by side. They are the highest-impact and the hardest to retrofit once session state is lost.

Parse the JavaScript discovered in Phase 1 (`js_urls.txt`) and Phase 4 for endpoints, then review them by hand and seed targeted ffuf runs:

```bash
#!/usr/bin/env bash
# jspaths.sh — extract candidate paths/endpoints from JS files
# usage: ./jspaths.sh js_urls.txt
while read -r url; do
  curl -sk $url | grep -aoE '(https?:)?/[a-zA-Z0-9_./?=&%-]{3,}'
done < $1 | sort -u > js_paths.txt
```

## Phase 10: Coverage, Diff and Reporting

Finally, confirm nothing was missed and track what changed. Record every scoped asset with `anew` as a baseline, then diff against the last run to catch surface drift:

```bash
cat hosts.txt | anew known_hosts.txt
comm -23 <(sort scope_ips.txt) <(sort live_ips.txt) > unscanned_ips.txt
```

Report with an executive summary, risk-rated findings, remediation guidance, and timestamped / source-IP evidence.

## Conclusion

Followed end to end, these ten phases take a scope and an RoE and turn them into a coverage-complete picture of the external attack surface: discovered and validated assets, enumerated services, triaged web applications, confirmed exposures and vulnerabilities, and manually proven findings. What makes it hold at thousands of hosts is the file-driven hand-off, where every phase reads the previous phase's output and writes the next phase's input, together with the triage steps (perception-hash clustering, eyeballer, scoped fuzzing) that keep attention on the assets that matter. Re-run the passive and discovery phases periodically, because the external surface drifts and the Phase 10 diff is what catches the change.
