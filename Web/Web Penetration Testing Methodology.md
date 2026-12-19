# Web Application Penetration Testing Methodology

## Introduction

This is a web application testing workflow ordered the way a real engagement runs, from first look to final report. Each step says what you are trying to achieve, then gives commands that get you there. Treat the commands as a starting point you adapt to the target, not a script to run blind.

Think of it as a running order rather than a formula. The underlying question at every step is the same, what could an attacker do here that the application did not intend, and the commands below are the fastest way to start answering it. Keep a catalogue of individual test cases, such as the OWASP Web Security Testing Guide, open alongside this as your checklist of what to look for in each area.

The flow:

1. Scope and set up
2. Map the attack surface
3. Probe infrastructure and configuration
4. Attack authentication and sessions
5. Break access control
6. Hunt injection and input flaws
7. Exercise the client side
8. Abuse business logic
9. Test the APIs
10. Report and retest

The early steps feed the later ones. Recon decides what you fuzz, the roles you find shape the access-control tests, and a finding in one area often unlocks another. After recon the steps overlap in practice, so run them in parallel where the target allows and keep the order for structure and for the report.

Replace `target.com` in the commands with the scoped host, and route everything through an intercepting proxy so each request is logged and repeatable.

## 1. Scope and Set Up

Pin down what you are allowed to touch and get your tooling ready before you send a single request.

- Confirm written authorization that names the in-scope domains, IP ranges, and APIs, along with the exclusions.
- Agree the test window, the allowed intensity, whether the target is production or staging, and who to call if something breaks or you find a live compromise.
- Get credentials and at least two accounts for every role, so you can test access control later without stopping to re-provision.
- Start your intercepting proxy and route traffic through it.

With Burp Suite or Caido running as the proxy, confirm the scoped host is reachable and see what it returns:

```bash
curl -sk -o /dev/null -w "%{http_code} %{url_effective}\n" https://target.com
```

Keep a running log of every host, credential, and finding from here on. The report is only as good as the notes you take while testing.

## 2. Map the Attack Surface

Find every host, technology, endpoint, and input the target exposes. What you miss here, you will not test later.

Enumerate subdomains and resolve the ones that are live:

```bash
subfinder -d target.com -all -silent -o subs.txt
amass enum -passive -d target.com >> subs.txt
sort -u subs.txt | httpx -silent -sc -title -td -o live.txt
```

Fingerprint the stack and pull the metafiles that leak structure:

```bash
whatweb https://target.com
curl -s https://target.com/robots.txt https://target.com/sitemap.xml https://target.com/.well-known/security.txt
```

Crawl the app, brute-force content, and mine JavaScript for hidden endpoints and secrets:

```bash
katana -u https://target.com -jc -o urls.txt
gau target.com >> urls.txt
ffuf -u https://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,204,301,302,307,401,403
```

Run a first automated pass for known vulnerabilities and exposures:

```bash
nuclei -l live.txt -tags exposure,misconfig,cve -o nuclei.txt
```

Out of this comes the target list that drives every later step: the live hosts, their technologies and versions, the parameters and entry points, and any API definitions such as Swagger, OpenAPI, or a GraphQL endpoint.

## 3. Probe Infrastructure and Configuration

Look for weaknesses in how the app is deployed, served, and encrypted.

Check the TLS configuration and the response headers in one pass:

```bash
testssl.sh target.com
curl -skI https://target.com
```

See which HTTP methods the server accepts, including the dangerous ones:

```bash
curl -sk -X OPTIONS -i https://target.com
```

Look for exposed version control, environment files, and backups, then pull a `.git` directory if you find one:

```bash
curl -sk https://target.com/.git/HEAD https://target.com/.env
nuclei -l live.txt -tags exposure,backup
git-dumper https://target.com/.git/ ./loot/git
```

Check the dangling subdomains from recon for takeover, and look for open cloud storage tied to the target:

```bash
subzy run --targets subs.txt
cloud_enum -k target
```

Flag anything that leaks versions, internal paths, or credentials. Weak TLS and missing security headers such as Content-Security-Policy and HSTS belong in the report even when nothing chains off them yet.

## 4. Attack Authentication and Sessions

Get in, stay in, or become someone else. Test how the app proves identity and how it tracks a logged-in user.

Check registration and login by hand for account enumeration and default credentials, then test whether lockout and rate limiting actually fire:

```bash
# Spray a short list at one account and watch for a lockout response
ffuf -u https://target.com/login -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=FUZZ" \
  -w passwords.txt -fc 401 -rate 10
```

If the app uses JWTs, test the classic signing flaws:

```bash
jwt_tool <token> -T        # tamper with and inspect the claims
jwt_tool <token> -X a      # algorithm confusion, RS256 downgraded to HS256
jwt_tool <token> -X n      # none algorithm, strip the signature
```

Work the flows that need request-by-request judgment in Burp:

- Password reset, looking for predictable or reusable tokens and for host-header poisoning of the reset link.
- OAuth, OIDC, and SSO, checking redirect\_uri handling, the state parameter, and where tokens come to rest.
- MFA, trying response tampering, reused or brute-forceable one-time codes, and backup-code abuse.

For sessions, read the cookie flags and confirm the session dies on the server at logout, not just in the browser:

```bash
curl -skI https://target.com | grep -i set-cookie
```

The token should be unpredictable, invalidated by logout and timeout on the server side, impossible to fix before login, and useless once logged out.

## 5. Break Access Control

Reach data and actions that belong to another user or another role. This is manual work, it needs the two accounts per role from step 1, and it finds the bugs scanners cannot.

Capture the app as a high-privilege user, then replay each request as a low-privilege one and watch for anything that still succeeds. Burp’s Autorize extension runs this comparison for you as you browse.

Test object references directly by swapping identifiers and checking whether you receive data that is not yours:

```bash
ffuf -u https://target.com/api/orders/FUZZ \
  -H "Authorization: Bearer <low-priv-token>" \
  -w ids.txt -mc 200
```

Test path traversal wherever the app reads a file by name:

```bash
curl -sk "https://target.com/download?file=../../../../etc/passwd"
```

Try to set fields the server should own, such as `role` or `is_admin`, by adding them to request bodies the app did not offer. Any case where a lower role reads or changes what it should not is a finding, and usually a serious one.

## 6. Hunt Injection and Input Flaws

Send hostile input into every parameter, header, and body the app trusts. Find the inputs first, then attack them.

Uncover hidden parameters the UI never shows:

```bash
arjun -u https://target.com/api/search
```

Test for SQL injection, starting shallow and going deeper only where the rules of engagement allow:

```bash
sqlmap -u "https://target.com/item?id=1" --batch --level 3 --risk 2
```

Scan reflected inputs for cross-site scripting:

```bash
dalfox url "https://target.com/search?q=FUZZ"
```

For server-side request forgery and other blind injection, run an out-of-band listener and watch for callbacks:

```bash
interactsh-client
# inject the generated .oast domain into URL, Host, and webhook parameters
```

By hand, probe for template injection with payloads such as `${7*7}` and `{{7*7}}` and watch for `49` in the response, and test file-upload fields with unexpected extensions and content types. The injection classes worth the most time in 2027 are SSRF that reaches cloud metadata endpoints, template injection that runs code, and request smuggling against proxy and CDN chains.

## 7. Exercise the Client Side

Attack the code and data that run in the browser, which carry more of the application’s logic every year.

Hunt DOM-based XSS by tracing user-controlled values into dangerous sinks. Burp’s DOM Invader does this live as you browse, flagging the source and sink for each candidate.

Check whether the API trusts an origin it should not, which opens cross-origin data theft:

```bash
curl -skI -H "Origin: https://evil.com" https://target.com/api/data | grep -i access-control
```

Check whether the app can be framed, which allows clickjacking:

```bash
curl -skI https://target.com | grep -iE "x-frame-options|content-security-policy"
```

By hand, test postMessage handlers for missing origin checks, read what the app keeps in localStorage and sessionStorage, and look for prototype pollution in its JavaScript. Where the app loads third-party scripts, check whether Subresource Integrity is enforced so a compromised dependency cannot inject code.

## 8. Abuse Business Logic

Use the application as intended, then push it past what the designers expected. No scanner finds these, so they rest on how well you understood the app in step 2.

- Skip steps in multi-stage flows such as checkout or approval, and see whether the app honors the end state anyway.
- Replay and forge requests to repeat actions meant to happen once, such as applying a coupon or redeeming a balance.
- Tamper with the prices, quantities, and totals the client sends.

Test for race conditions where two requests hit the same resource at once, which breaks payment and balance logic. Burp’s Turbo Intruder fires them in parallel:

```python
# Turbo Intruder: send the same request many times with almost no gap
engine = RequestEngine(endpoint=target, concurrentConnections=30)
for i in range(30):
    engine.queue(request)
engine.openGate()
```

Anything that lets a user get goods, credit, or access they did not pay for or earn is a finding, however clean the input validation looks.

## 9. Test the APIs

Treat the API as a first-class target, not an add-on to the web UI. Most modern risk sits here.

If there is a GraphQL endpoint, check whether introspection is open and dump the schema:

```bash
curl -sk -X POST https://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{__schema{types{name}}}"}'
```

For REST and other APIs, the highest-value tests are authorization at the object and function level. Replay a request for one user’s object as a different user, and call admin-only functions as a standard user. Then check for:

- Endpoints that return more data than the UI shows and rely on the client to hide the rest.
- Missing or weak rate limiting on sensitive or expensive actions.
- Mass assignment, where the client can set fields it should not control.
- Old or undocumented versions still live, such as `/v1` after `/v2` shipped.

Drive all of this from the API definitions found in recon. A Swagger or Postman collection imported into Burp gives you every endpoint to work through in order.

## 10. Report and Retest

The report is the deliverable. Turn each finding into something the client can act on.

- Rate every finding on real exploitability and business impact, with CVSS as a baseline rather than the last word.
- Give clear reproduction steps, the affected endpoints, and evidence for each one.
- Write remediation that names the specific fix, not generic advice.
- Call out chains, where two low-severity issues combine into a serious one.
- Split an executive summary for leadership from the technical detail for the engineers who will fix it.
- Agree a retest window, then confirm each fix before you close the engagement.
