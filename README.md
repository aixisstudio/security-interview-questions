**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# Security Interview Questions

Questions **with model answers** and, for each, what the interviewer is really testing. Organized by domain and difficulty. Use it to practice answering out loud: the structure matters as much as the facts.

## How to answer

1. Define in one sentence. 2. Give the mechanism. 3. Give a concrete example or attack. 4. State the mitigation and its trade-off. Senior answers always include the trade-off.

## Network security - Easy

### 1. What is the difference between a stateful and a stateless firewall?

**Answer:** A stateless firewall judges each packet alone against rules (IP, port, protocol). A stateful one tracks connections, so a reply is allowed because it belongs to an outbound request, without a separate inbound rule. Stateful is the default today; stateless survives in high-speed ACLs on routers.

**What the interviewer is really testing:** Whether you know why connection tracking matters, and its cost (memory, state-table exhaustion under SYN floods).

### 2. Explain the TCP three-way handshake and one attack that abuses it.

**Answer:** SYN, SYN-ACK, ACK. The server allocates state after the first SYN. A SYN flood sends many SYNs without completing, exhausting the backlog. Mitigations: SYN cookies, rate limits, shorter timeouts.

**What the interviewer is really testing:** Protocol fundamentals plus the reflex to connect a protocol step to an attack surface.

### 3. What happens, at a network level, when you type a URL and press enter?

**Answer:** DNS resolution (cache, resolver, recursive lookup), TCP handshake, TLS handshake (certificate validation, key exchange), HTTP request, response, rendering. Name the trust points: DNS is unauthenticated unless DNSSEC, TLS authenticates the server by CA chain.

**What the interviewer is really testing:** Breadth, and whether you spot where attackers sit at each step (DNS spoofing, MITM, rogue CA).

### 4. What is the difference between IDS and IPS, and where do you place them?

**Answer:** IDS detects and alerts (passive, usually on a tap/span port). IPS sits inline and can block. Inline gives prevention but adds latency and a failure point (fail-open vs fail-closed decision). Place sensors at boundaries and in front of crown jewels.

**What the interviewer is really testing:** Operational thinking: the risk of blocking legitimate traffic versus the risk of missing an attack.

### 5. Why is DNS a security problem?

**Answer:** It is unauthenticated, cacheable and nearly always allowed outbound. Abuse: cache poisoning, DNS tunneling for exfiltration or C2, domain-generation algorithms. Defense: DNSSEC for integrity, resolver logging, anomaly detection on query length and entropy, DNS filtering.

**What the interviewer is really testing:** Whether you see DNS as a data channel, not just name resolution.

## Network security - Medium

### 6. How would you detect data exfiltration from an endpoint?

**Answer:** Combine signals: volume and timing anomalies per process, rare destinations, DNS tunneling patterns, uploads to unusual cloud storage, and context. The strongest context question is whether a human was present: a large upload at 3 a.m. with no user activity is far more suspicious than the same upload during work. Tools: flow data, EDR, per-process network monitoring such as Wiretap.

**What the interviewer is really testing:** Whether you move beyond signatures to behavioral baselines and context. Mentioning presence correlation shows depth.

### 7. Explain how a man-in-the-middle attack works on HTTPS and why it often fails.

**Answer:** The attacker must present a certificate the client trusts for the target name. Modern defenses: CA validation, HSTS, certificate transparency, and pinning. It succeeds when users click through warnings, a rogue root CA is installed, or TLS is stripped on first HTTP contact.

**What the interviewer is really testing:** That you understand the trust model rather than reciting 'encryption protects you'.

### 8. What is lateral movement and how do you detect it?

**Answer:** After initial compromise, the attacker pivots across hosts using stolen credentials, remote services (SMB, RDP, SSH, WMI). Detect via unusual authentication patterns (one account on many hosts), new admin-share connections, process lineage showing remote exec, and east-west flow anomalies.

**What the interviewer is really testing:** East-west visibility thinking. Most candidates only talk about the perimeter.

### 9. How does network segmentation reduce risk?

**Answer:** It limits blast radius: a compromised workstation cannot reach databases directly. VLANs and firewall rules enforce least-privilege paths. Zero-trust extends it with per-request identity and policy instead of network location.

**What the interviewer is really testing:** Whether you reason about containment, not only prevention.

### 10. A server shows many outbound connections to one IP on a high port. Walk me through triage.

**Answer:** Identify the process owning the sockets (`ss -tnp`, `lsof -i`), its parent chain and binary path and hash, when it started, and what changed (new file, cron, service). Check the destination reputation and certificate. Capture a short pcap, preserve volatile evidence before killing, then isolate the host.

**What the interviewer is really testing:** Methodical order and evidence preservation instead of killing the process first.

## Web security - Easy

### 11. What is SQL injection and how do you prevent it?

**Answer:** Untrusted input becomes part of a query so the attacker changes its logic. Prevent with parameterized queries or prepared statements, never string concatenation; add least-privilege database accounts and input validation as defense in depth. Escaping alone is fragile.

**What the interviewer is really testing:** That you name parameterization as the fix and not blacklist filtering.

### 12. Explain XSS: stored, reflected, DOM-based.

**Answer:** Attacker script runs in the victim's browser in the site's origin. Stored: persisted server-side. Reflected: echoed from the request. DOM-based: client-side code writes untrusted data into the DOM. Defend with contextual output encoding, a strict Content-Security-Policy, HttpOnly cookies, and safe frameworks.

**What the interviewer is really testing:** Context-aware encoding (HTML, attribute, JS, URL differ).

### 13. What is CSRF and how is it mitigated?

**Answer:** The victim's browser sends an authenticated request the attacker triggered from another site. Mitigate with SameSite cookies, anti-CSRF tokens, and checking Origin/Referer on state-changing requests.

**What the interviewer is really testing:** That you know SameSite changed the baseline, and that GET must not change state.

### 14. What is the same-origin policy and what does CORS change?

**Answer:** SOP stops a page from reading responses from another origin. CORS lets a server opt in specific origins to read its responses. A wildcard with credentials is invalid; reflecting arbitrary Origin with credentials is a common vulnerability.

**What the interviewer is really testing:** Whether you can explain CORS as relaxation of a restriction, not a security feature.

### 15. How should passwords be stored?

**Answer:** Never plaintext or fast hashes. Use a slow, salted, memory-hard algorithm: argon2id (preferred), scrypt or bcrypt. Per-user salt, tuned cost, optional pepper held outside the database. Add breached-password checks and MFA.

**What the interviewer is really testing:** Awareness of why fast hashes (MD5, SHA-256 alone) fail against GPUs.

## Web security - Medium

### 16. What is SSRF and why is it dangerous in cloud environments?

**Answer:** The server is tricked into making requests to attacker-chosen targets, including internal services and cloud metadata endpoints (169.254.169.254) that return credentials. Mitigate with allowlists, blocking link-local ranges, IMDSv2, and egress filtering.

**What the interviewer is really testing:** Cloud awareness: SSRF to metadata is a classic path to full account compromise.

### 17. Explain insecure deserialization.

**Answer:** Untrusted serialized data is turned back into objects, and gadget chains in the app's libraries execute attacker-controlled behavior, up to remote code execution. Avoid native deserialization of untrusted input; use data-only formats (JSON) with schema validation and signing.

**What the interviewer is really testing:** That you generalize beyond one language.

### 18. How does JWT go wrong?

**Answer:** Accepting alg none, algorithm confusion (RS256 key used as HS256 secret), weak HMAC secrets, no expiry, tokens in localStorage exposed to XSS, no revocation story. Pin the algorithm, validate claims, short lifetimes, rotate keys.

**What the interviewer is really testing:** Real-world failure modes, not just structure.

### 19. What is a race condition vulnerability in a web app?

**Answer:** Two requests interleave and break an invariant: double spend, coupon reuse, bypassed limits. Fix with atomic operations, database constraints, row locking, or idempotency keys.

**What the interviewer is really testing:** Whether you think about concurrency as a security issue.

### 20. How would you secure an API?

**Answer:** AuthN/AuthZ on every request (object-level checks, not just login), rate limiting, input validation against a schema, least-privilege tokens, TLS, no secrets in URLs, logging without sensitive data, and an inventory so no forgotten endpoints exist.

**What the interviewer is really testing:** BOLA/IDOR awareness: the top API risk is missing per-object authorization.

## Cryptography - Easy

### 21. Symmetric versus asymmetric encryption: when each?

**Answer:** Symmetric (AES-GCM, ChaCha20) is fast, same key both sides, used for bulk data. Asymmetric (RSA, ECC) solves key distribution and signatures but is slow. Real systems combine them: asymmetric to agree a key, symmetric for data (TLS).

**What the interviewer is really testing:** The hybrid pattern.

### 22. What is the difference between hashing, encryption and encoding?

**Answer:** Encoding is reversible format change (base64), no secret. Encryption is reversible with a key. Hashing is one-way, used for integrity and password storage. Mixing them up is a security smell.

**What the interviewer is really testing:** Clean mental model.

### 23. What is a digital signature?

**Answer:** A hash of the message signed with the private key; anyone verifies with the public key. Provides integrity, authenticity and non-repudiation, not confidentiality.

**What the interviewer is really testing:** That signatures are not encryption.

### 24. What does a salt do?

**Answer:** A unique random value per password, so identical passwords hash differently and precomputed rainbow tables fail. It is not secret.

**What the interviewer is really testing:** Salt versus pepper distinction.

## Cryptography - Medium

### 25. Why is ECB mode bad?

**Answer:** Identical plaintext blocks encrypt to identical ciphertext blocks, leaking patterns (the famous penguin image). Use authenticated modes such as GCM, which also detect tampering.

**What the interviewer is really testing:** Authenticated encryption awareness.

### 26. Explain forward secrecy.

**Answer:** Session keys come from ephemeral key exchange (ECDHE), so compromising the server's long-term key later does not decrypt recorded traffic. TLS 1.3 mandates it.

**What the interviewer is really testing:** Threat modeling over time (harvest now, decrypt later).

### 27. How does certificate validation work and where can it fail?

**Answer:** The client builds a chain from the server certificate to a trusted root, checks signatures, validity dates, name match and revocation. Failures: rogue or compromised CAs, missing hostname verification, disabled validation in code, expired certs. Certificate Transparency makes misissuance detectable.

**What the interviewer is really testing:** Whether you have seen `verify=False` in real code and know why it is fatal.

### 28. What is a nonce reuse bug?

**Answer:** Reusing a nonce with the same key in stream or GCM modes can reveal plaintext relations or the authentication key. Use unique nonces per message, preferably random 96-bit with key rotation limits, or misuse-resistant constructions.

**What the interviewer is really testing:** Depth on real crypto failure modes.

## Blue team - Medium

### 29. What is the difference between an event, an alert and an incident?

**Answer:** Event: any observable occurrence. Alert: an event or pattern that crossed a detection threshold. Incident: a confirmed security-relevant impact requiring response. Tuning matters: too many alerts cause real incidents to be missed.

**What the interviewer is really testing:** Operational maturity and alert-fatigue awareness.

### 30. Walk me through the incident response lifecycle.

**Answer:** Preparation, identification, containment, eradication, recovery, lessons learned. Short-term containment (isolate), then evidence preservation, root cause, rebuild trusted state, and a blameless review that improves detection.

**What the interviewer is really testing:** That lessons learned is not optional.

### 31. What is MITRE ATT&CK and how do you use it?

**Answer:** A knowledge base of adversary tactics and techniques. Use it to map detections to coverage, find gaps, structure threat hunting hypotheses, and speak a shared language in reports.

**What the interviewer is really testing:** Practical use, not name-dropping.

### 32. How do you write a good detection rule?

**Answer:** Start from a behavior, not an indicator. Specify data source, logic, expected false positives, severity, and a response playbook. Test with real and simulated data, then tune. Prefer behaviors attackers struggle to avoid.

**What the interviewer is really testing:** Quality over volume, and testing.

### 33. What is threat hunting?

**Answer:** Proactive, hypothesis-driven search for threats that evaded detection, such as 'an attacker using living-off-the-land tools would show unusual parent-child process pairs'. Output: findings and new detections.

**What the interviewer is really testing:** Hypothesis-driven versus aimless log browsing.

## Blue team - Hard

### 34. An attacker has domain admin. What now?

**Answer:** Assume full compromise. Contain carefully to avoid tipping them off before you can act, preserve evidence, rotate KRBTGT twice, reset privileged credentials, rebuild domain controllers from trusted media, hunt for persistence (GPOs, scheduled tasks, golden/silver tickets, new trusts), and re-validate backups.

**What the interviewer is really testing:** Whether you understand that cleanup of a domain compromise is a rebuild, not a patch.

### 35. How do you detect living-off-the-land attacks?

**Answer:** Binaries are legitimate, so look at behavior: parent-child lineage (Office spawning PowerShell), unusual arguments, execution from unusual paths, and network activity from tools that normally do not talk out. Process lineage plus network context is the key signal.

**What the interviewer is really testing:** Behavioral thinking when signatures are useless.

### 36. Describe how you would build detection for ransomware before encryption starts.

**Answer:** Early indicators: mass shadow-copy deletion, backup service tampering, rapid file renames with entropy rise, credential dumping, large internal reconnaissance, staged data exfiltration beforehand. Canary files and honeyports give high-signal tripwires.

**What the interviewer is really testing:** Pre-encryption indicators; double-extortion awareness (exfiltration first).

## Red team concepts - Medium

### 37. What is the cyber kill chain, and what is its limit?

**Answer:** Recon, weaponization, delivery, exploitation, installation, C2, actions on objectives. Limit: it is linear and perimeter-focused, while real intrusions loop and move laterally. ATT&CK complements it.

**What the interviewer is really testing:** Critical thinking about frameworks.

### 38. Explain privilege escalation, local versus horizontal versus vertical.

**Answer:** Vertical: gaining higher privileges (user to root). Horizontal: accessing another user's resources at the same level. Typical local paths: misconfigured SUID, writable service binaries, unpatched kernel, credentials in files.

**What the interviewer is really testing:** Concrete examples.

### 39. What is the difference between a pentest and a red team exercise?

**Answer:** A pentest aims for breadth of vulnerabilities in a defined scope, usually announced. A red team simulates a realistic adversary with a goal, tests detection and response, often with few people aware.

**What the interviewer is really testing:** Understanding objectives, not tooling.

### 40. What are common persistence mechanisms?

**Answer:** Run keys, scheduled tasks and cron, launch agents/daemons, systemd units, startup folders, WMI subscriptions, SSH authorized_keys, browser extensions, and modified shell profiles. Detect with baselines of autostart locations and change monitoring.

**What the interviewer is really testing:** Cross-platform knowledge and defensive detection.

## General - Easy

### 41. What is the principle of least privilege?

**Answer:** Grant only the access required for a task, for the time required. Reduces blast radius of mistakes and compromise. Applied to users, services, API tokens and network paths.

**What the interviewer is really testing:** That you apply it beyond user accounts.

### 42. What is defense in depth?

**Answer:** Layered independent controls so one failure is not fatal: network, host, application, identity, data, monitoring. The key word is independent.

**What the interviewer is really testing:** Independence of layers.

### 43. What is the CIA triad?

**Answer:** Confidentiality, integrity, availability. Every control trades among them; ransomware attacks availability, tampering attacks integrity.

**What the interviewer is really testing:** Mapping real incidents to the triad.

### 44. How do you keep up with security news and how do you prioritize a new vulnerability?

**Answer:** Trusted feeds (vendor advisories, CISA KEV, researchers). Prioritize by exploitability (known exploited? public PoC?), exposure of your assets, and impact, not just CVSS score.

**What the interviewer is really testing:** Risk-based thinking, KEV awareness.

## Practice tips

- Say your assumptions out loud before answering scenario questions.
- When you do not know, reason from first principles and say so. Bluffing is worse than a gap.
- Prepare two stories from your own work: one detection you built, one thing you got wrong.
- Hands-on beats reading: run a lab, capture traffic, break a deliberately vulnerable app.

## Related from aiXis Studio

[awesome-network-security](https://github.com/aixisstudio/awesome-network-security) | [free-security-tools](https://github.com/aixisstudio/free-security-tools) | [osint-tools-list](https://github.com/aixisstudio/osint-tools-list) | **[Wiretap](https://github.com/aixisstudio/Wiretap)** - practice detection on your own machine.
