# phishing-email-investigation
SOC investigation of a Microsoft-themed phishing attack on a healthcare network: header and authentication analysis, threat intelligence and Splunk log correlation, through to containment. Uses MXToolbox, VirusTotal, AbuseIPDB and Splunk.

**Project Overview**

On 16 August 2023, staff at MediSure Health Network received an email posing as a Microsoft "unusual sign-in activity" alert. It urged recipients to "secure your account" through a link that led to a credential-harvesting page.

Acting as a Security Operations Centre (SOC) analyst, I investigated the email end to end: I analysed its headers and authentication, checked every link and IP address against threat intelligence, searched 324 proxy, firewall and authentication log events in Splunk to find who was exposed, and contained the threat.

| Headline result | Detail |
|---|---|
| Confirmed phishing | SPF, DKIM and DMARC all failed; lookalike domain sent from a blacklisted server in Poland |
| Three staff exposed | Alice and Bob visited the phishing pages; Carol's workstation contacted the attacker's server |
| Follow-on attack | A failed sign-in to Bob's account from Russia suggests his password was captured |
| No breach | No account takeover and no evidence of patient data loss |
| Risk: **High → contained** | Credentials reset, indicators blocked, affected workstations isolated |

**Introduction**
Introduction
The investigation followed seven phases, and evidence was handled safely throughout: the phishing link was never opened from a MediSure device and no malware was executed.
Phase-Activity-Output
1. Email review	-Examine subject, sender and body for urgency, impersonation and URLs-	(Initial indicators)
2. Domain validation-	Analyse headers, test SPF/DKIM/DMARC, trace the relay path	(Authenticity verdict)
3. Link and content analysis-	Review the HTML body; check URLs, domains and IPs	(Malicious indicators)
4. Network traffic analysis	-Search 324 log events in Splunk for the indicators-	(Exposed users and hosts)
5. Incident response-Block indicators, reset credentials, isolate endpoints	(Threat contained)
6. Continuous monitoring-	Create SIEM alerts for these and similar indicators-	(Early warning)
7. Reporting-	Report, stakeholder briefing and staff awareness material-	(Documentation)

**Problem**

MediSure relies heavily on electronic health records, patient portals and digital communication. Its systems hold personally identifiable information (PII), protected health information (PHI) and financial records, which makes it an attractive target.

The technology is well secured, but people remain vulnerable to deception. Phishing emails aimed at employees are a persistent problem, driven by:

Operational pressure: busy clinical staff act quickly on urgent-looking messages
High-value data: patient records are worth a lot to attackers
Awareness gaps: training is infrequent
Evolving attacks: lures keep changing to look more convincing

A single stolen login could expose thousands of patient records, disrupt clinical services and lead to regulatory penalties.
- **Operational pressure:** busy clinical staff act quickly on urgent-looking messages
- **High-value data:** patient records are worth a lot to attackers
- **Awareness gaps:** training is infrequent
- **Evolving attacks:** lures keep changing to look more convincing

A single stolen login could expose thousands of patient records, disrupt clinical services and lead to regulatory penalties.

**Tools Used**


| Tool | Category | Used for |
|---|---|---|
| **MXToolbox** | Email and DNS analysis | Header analysis, relay tracing, blacklist checks, SPF/DKIM/DMARC validation |
| **Splunk Enterprise** | SIEM | Correlating proxy, firewall and authentication logs against the indicators |
| **VirusTotal** | Threat intelligence | Security-vendor verdicts on domains and URLs |
| **AbuseIPDB** | Threat intelligence | Abuse history, owner and location of each IP address |
| **Manual HTML review** | Content analysis | Finding the phishing link, hidden tracking pixel and social-engineering cues |


**Project Rationale**

Phishing is the most common entry point for cyberattacks, and it is a business problem as much as a technical one. This project had two aims: resolve the immediate threat, and build repeatable SOC workflows that make MediSure more resilient to the next attack.

| Driver | Goal |
|---|---|
| Regulatory compliance | Protect PHI in line with HIPAA and other data-protection obligations |
| Operational continuity | Avoid cyber-induced downtime in clinical services |
| Reputation | Show patients and partners that MediSure protects their data |
| Cost avoidance | Prevent fines, lawsuits and breach-response costs |
| Future-proofing | Build a framework that adapts to threats beyond phishing |

**Objectives**

1. **Identify phishing indicators:** examine headers, sender details and links for spoofing and domain manipulation.
2. **Validate sender authenticity:** run SPF, DKIM and DMARC checks to confirm or reject the email's origin.
3. **Analyse links and attachments:** check for payloads or credential harvesting using threat intelligence.
4. **Correlate network logs:** search the SIEM for connections to malicious IPs or domains.
5. **Respond and mitigate:** block indicators, reset credentials, isolate endpoints and update email filters.
6. **Educate employees:** turn the findings into awareness material so staff can spot similar attacks.

| Phase | Activity | Output |
|---|---|---|
| 1. Email review | Examine subject, sender and body for urgency, impersonation and URLs | Initial indicators |
| 2. Domain validation | Analyse headers, test SPF/DKIM/DMARC, trace the relay path | Authenticity verdict |
| 3. Link and content analysis | Review the HTML body; check URLs, domains and IPs | Malicious indicators |
| 4. Network traffic analysis | Search 324 log events in Splunk for the indicators | Exposed users and hosts |
| 5. Incident response | Block indicators, reset credentials, isolate endpoints | Threat contained |
| 6. Continuous monitoring | Create SIEM alerts for these and similar indicators | Early warning |
| 7. Reporting | Report, stakeholder briefing and staff awareness material | Documentation |
   
**Attack Overview**
How the attack works: frighten the user with a "your account was accessed" warning, then catch them while they rush to fix it. The email even says "If this was you, you can safely ignore this email" to feel authentic.

Red flags:

 Display name says Microsoft, but the domain is a lookalike: access-accsecurity[.]com
 Replies go to a free Gmail account
The button links to hxxps://sign[.]in/, not Microsoft
A hidden 1×1 tracking pixel from thebandalisty[.]com tells the attacker when the email is opened

**Key Findings**
Email header analysis
Every authentication check failed, proving the sender was not Microsoft:
•	SPF: fail. 89.144.44.41 is not an authorised sender for the domain.
•	DKIM: none. The message carries no signature.
•	DMARC: no record (permerror) for access-accsecurity.com.
•	Relay path: the first hop was a throwaway host, atujpdfghher.co.uk [89.144.44.41], which is blacklisted. The message was held for about an hour there before passing through legitimate Microsoft relays (not indicators).
•	Reply-To mismatch: replies go to a free Gmail address, and Microsoft itself marked the sender “Anonymous”


**Attack Overview**

| Field | Value |
|---|---|
| **From** | "Microsoft account team" `<no-reply@access-accsecurity[.]com>` |
| **Reply-To** | `solutionteamrecognizd03@gmail[.]com` |
| **To** | `employee@medisurehealthnetwork.com` |
| **Subject** | Microsoft account unusual sign in activity |
| **Sent** | Wednesday 16 August 2023, 00:15 (UTC+01:00) |
| **Lure** | Claims a sign-in from Russia (IP 103.225.77.255) on Windows/Chrome; asks the user to click "secure your account" |

**How the attack works:** frighten the user with a "your account was accessed" warning, then catch them while they rush to fix it. The email even says "If this was you, you can safely ignore this email" to feel authentic.


**Email Logs and Header Analysis**

Every authentication check failed, proving that the sender was not Microsoft:

| Check | Result |
|---|---|
| **SPF** |  Fail: 89.144.44.41 is not an authorised sender for the domain |
| **DKIM** |  None: no signature |
| **DMARC** |  No record (permerror) |
| **Address alignment** |  From, Return-Path and Reply-To all non-Microsoft; Microsoft marked the sender "Anonymous" |
| **Relay path** | First hop `atujpdfghher.co.uk [89.144.44.41]` is blacklisted; message held there ~1 hour (3,840 s) |
| **SpamAssassin** |  Score 6.60 (above the default 5.0 spam threshold) |

> Note: 40.92.22.48 and 52.101.12.5 in the relay path are legitimate Microsoft relays, **not** indicators of compromise.


##  Business Impact

### Delays and Operational Impact
- **Users locked out** while passwords were reset and MFA re-enrolled
- **Three workstations out of service** while isolated for forensic imaging and malware scans
- **SOC and IT time diverted** to investigation, containment and 30 days of enhanced monitoring
- **No clinical-service downtime** was recorded

### Compliance Risks
- **HIPAA:** any access to PHI through a compromised account could trigger penalties and breach notification
- **NIS reporting:** a successful compromise of a healthcare provider may need to be reported to regulators
- **Audit obligations:** affected accounts must be checked for PHI access during the exposure window
- **Patient trust:** a breach would damage MediSure's reputation with patients and partners

### Risk Register

| Risk | Impact | Severity |
|---|---|---|
| Bob's credentials compromised | Account takeover and access to PHI | Critical |
| Alice's credentials; Carol's workstation | Further compromise; possible network foothold | High |
| Patient data exposure | HIPAA penalties, possible NIS reporting, loss of trust | High |
| Spoofed email delivered; phishing sites not blocked | The same campaign could succeed again | High |
| Staff likely to click fake alerts | Repeat incidents |  High |
| Tracking pixel; gaps in log visibility | Attacker reconnaissance; victims missed | Medium |
| Response downtime | Lockouts, isolated workstations, diverted staff time | Medium |

##  Containment Actions Taken

Following the NIST SP 800-61 incident-handling lifecycle:

**Containment**
- Removed all copies of the phishing email from mailboxes using Exchange transport rules
- Blocked `access-accsecurity.com`, `sign.in`, `thebandalisty.com`, `89.144.44.41` and `103.225.77.255` at the email gateway, web proxy, firewall and DNS filter
- Forced password resets and revoked active sessions and tokens for Bob and Alice
- Isolated workstations 10.1.5.23, 10.1.5.45 and 10.1.5.89 for forensic imaging
- Briefed affected users and their managers; preserved evidence in a Splunk notable event

**Eradication**
- Scanned all three workstations: no malware found, confirming the goal was credential theft
- Audited mailboxes for rogue inbox rules, forwarding and OAuth consents
- Confirmed no further sign-ins from attacker IPs or unexpected countries

**Recovery**
- Re-enabled accounts only after password resets, MFA re-enrolment and clean host checks
- Restored workstation connectivity after forensic validation
- Started 30 days of enhanced monitoring with Splunk alerts on suspicious sign-ins and IOC traffic

**Recommendations**

| Area | Recommendation |
|---|---|
| **Email security** | Enforce DMARC (moving to `p=reject`) with aligned SPF and DKIM; flag external senders using trusted brand names |
| **Web filtering** | Block newly registered and uncategorised domains at the proxy |
| **Identity** | Require MFA for all staff; alert on or block sign-ins from unexpected countries |
| **Detection** | Splunk alerts for these indicators and lookalike domains; map firewall IPs to usernames |
| **Monitoring** | Alert on impossible-travel sign-ins, mass URL-deny events and new inbox rules or OAuth consents |
| **Awareness** | Regular phishing simulations, the SLAM check and one-click reporting |
| **Process** | A phishing playbook with clear escalation and compliance-reporting steps for PHI incidents |

**The SLAM check for staff**

| | Ask yourself |
|---|---|
| **S**ender | Does the address match who it claims to be? |
| **L**inks | Hover before you click. Does the destination match? |
| **A**ttachments | Were you expecting it? |
| **M**essage | Is it pushing fear or urgency? |

> **If you clicked:** tell IT straight away and change your password.

**Reflection and Lessons Learned**

1. **Read the headers, not the display name.** The proof the email was fake (failed SPF, DKIM and DMARC) was there before anyone clicked.
2. **Default settings let attacks through.** The gateway delivered a clearly spoofed email, and the proxy allowed every phishing site.
3. **Logs without context hide victims.** Firewall logs had no usernames, so Carol's workstation almost went unnoticed. Correlating across log sources was essential.
4. **A clean reputation score is not proof of safety.** The sender domain had 0/92 detections on VirusTotal, yet it was clearly malicious.
5. **Speed beats damage.** Fast password resets turned a stolen password into a failed login.
6. **People are the perimeter.** Technical controls failed first; trained, alert staff are the last line of defence.

**Personal reflection:** this project showed me that a SOC investigation is about connecting evidence across tools. MXToolbox proved the email was spoofed, VirusTotal and AbuseIPDB confirmed the attacker's infrastructure, and Splunk showed exactly who was exposed. No single tool told the whole story. It also showed me that the most valuable outcome is not just closing the incident, but closing the gaps that let it happen.

---

## Repository Structure

```
phishing-email-investigation/
├── README.md
├── images/          # Investigation screenshots
├── iocs/
│   └── iocs.csv     # Indicators of compromise (defanged)
├── report/
│   ├── Phishing-Investigation-Report.pdf
│   └── Phishing-Investigation-Report.docx
└── splunk/
    └── queries.spl  # SPL queries used in the investigation
```

**References**

1. OWASP Foundation, "Phishing Awareness Project," 2024. https://owasp.org/www-project-phishing-awareness/
2. NIST, "Computer Security Incident Handling Guide," SP 800-61 Rev. 2, 2012. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf
3. CISA, "Phishing Awareness Resources," 2025. https://www.cisa.gov/topics/cybersecurity-awareness/phishing

---

*This investigation was carried out in a simulated environment as part of an Amdari project. Indicators are defanged (`[.]`, `hxxps`) to prevent accidental clicks.*
