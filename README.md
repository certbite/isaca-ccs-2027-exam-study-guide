# ISACA CCS Exam (2027) — Domain Weights, Pacing Sheet & 10 Practice Questions

> **Free 10-question diagnostic quiz (score per domain):** https://certbite.pages.dev/isaca-ccs/?src=github
> **Full practice exams on Udemy:** https://www.udemy.com/course/isaca-ccs-cybersecurity-specialist-6-practice-exams/?couponCode=ISACACCS97
> $12.99 launch price with the coupon link, valid until 13 Jan 2027

ISACA launched the Certified Cybersecurity Specialist (CCS) on 1 December 2026, an early-career, vendor-neutral certification. Exam registration opens on 5 January 2027. This sheet condenses ISACA's published exam content outline and candidate guide into a plan you can use: format, pacing, domain weights and the habits that win scenario questions.

## Exam format

| | |
|---|---|
| **Questions** | 120 multiple choice, four options, one best answer |
| **Time** | 3.5 hours (210 minutes) |
| **Scoring** | Scaled 200 to 800; 450 or higher passes; no penalty for wrong answers |
| **Delivery** | Computer-based at a PSI test center or remotely proctored; English |
| **Registration** | Opens 5 January 2027 (isaca.org/credentialing/ccs) |

## Domain weights

| # | Domain | Weight | ~Items | Know cold |
|---|---|---|---|---|
| 1 | Cybersecurity Principles and Techniques | 24% | 29 | CIA triad, Zero Trust, resilience, frameworks, governance, risk, compliance and privacy basics; threat actors, insider threats, attack vectors, exfiltration, threat intelligence |
| 2 | Secure by Design | 42% | 50 | OS, endpoint, network, application and SDLC, virtualization and containers, cloud security, secure integrations (APIs, MCP); the information lifecycle from classification to disposal, including responsible AI |
| 3 | Security Operations | 34% | 41 | Secure configuration and hardening, IAM (MFA, RBAC, non-human identities), SIEM, EDR and UEBA, vulnerability management, penetration testing; incident response, evidence handling, recovery |

> Secure by Design is the biggest domain at 42% (about 50 of 120 questions). Together with Security Operations (34%) it makes up 76% of the exam. Item counts are the weights applied to 120, rounded.

## Pacing tips

- About 105 seconds per question (120 questions in 210 minutes).
- Checkpoints: question 30 at 0:52, question 60 at 1:45, question 90 at 2:37, question 120 at 3:30.
- No penalty for wrong answers: never leave a question blank.
- Watch for qualifiers such as BEST, MOST likely and FIRST; they decide between two plausible options.
- Mark long scenarios, answer the easy ones first and use spare time at the end.

## Study habits that win scenario questions

- Pick the control that fits the risk in the scenario, not the most impressive tool. Be ready to justify it in one sentence.
- Secure by design and by default beats bolting security on later: defaults should be the safe option.
- Active incident: isolate and contain first (EDR network isolation keeps the host powered on to preserve volatile evidence), then investigate, eradicate and recover.
- Least privilege, MFA and RBAC are the default answer for access questions; non-human identities need owners and rotation too.
- Obscurity is not security: a hidden URL still needs authentication.
- Highest impact wins when you classify a system by confidentiality, integrity and availability (FIPS 199 high-water mark).
- Penetration testers stay inside the authorised scope, and pause and notify the client at once if they find signs of a real attacker.
- AI is in the outline: know how to evaluate AI outputs for validity and reliability, and when a privacy impact assessment (DPIA) applies.

## Framework one-liners

- CIA triad: confidentiality, integrity, availability.
- NIST CSF 2.0: Govern, Identify, Protect, Detect, Respond, Recover.
- MITRE ATT&CK: a catalogue of adversary tactics and techniques used to describe attacker behaviour.
- OWASP Top 10: the most common web application security risks.
- CIS Controls: prioritised, practical safeguards for hardening and monitoring.

## Practice questions (10)

Original questions written from the official outline. They are not real exam questions. Expand each one to see the answer and explanation.

### Question 1 (Cybersecurity Principles and Techniques)

In a zero trust deployment, a user's laptop passes all checks at login. An hour later, its EDR agent stops reporting and disk encryption is turned off. What should happen to the user's active sessions?

- **A.** Upgrade the user to admin rights to fix the laptop
- **B.** Wait until the next day's login to check again
- **C.** Nothing, because the user already logged in successfully
- **D.** Re-evaluate access and restrict or end it

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

NIST SP 800-207 describes dynamic, continuous evaluation of access. Signals such as device health can change a decision during a session.

- **A:** Incorrect. This increases risk.
- **B:** Incorrect. Waiting leaves a risky device connected.
- **C:** Incorrect. Zero trust does not rely on a one-time check.
- **D:** Correct. Access decisions are dynamic and consider changing device posture.

Source: https://csrc.nist.gov/pubs/sp/800/207/final

</details>

### Question 2 (Cybersecurity Principles and Techniques)

DLP is set to alert on any single outbound transfer larger than 100 MB. An attacker exfiltrates a 20 GB database by sending it in 50 MB pieces every few minutes over several days. Which technique is the attacker using to evade detection?

- **A.** Limiting the size of each data transfer
- **B.** Phishing for information
- **C.** Encrypting data for impact
- **D.** Exfiltration over a physical medium

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Attackers often split stolen data to stay below thresholds. Detection should also look at total volume over time per host or user, not only single transfers.

- **A:** Correct. Splitting data into small chunks keeps each transfer under alert thresholds.
- **B:** Incorrect. Phishing is used to trick people into revealing data, not to move stolen data.
- **C:** Incorrect. That technique encrypts data on the victim's systems to disrupt them.
- **D:** Incorrect. The data left over the network.

Source: https://attack.mitre.org/techniques/T1030/

</details>

### Question 3 (Secure by Design)

A system stores data with these impact levels: confidentiality moderate, integrity high, and availability low. Using the FIPS 199 "high water mark" approach, what is the overall security category of the system?

- **A.** High
- **B.** Low
- **C.** It cannot be determined without a penetration test.
- **D.** Moderate

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

With the high water mark, the system's overall impact level is the highest of its confidentiality, integrity, and availability ratings. This drives the baseline of controls that must be applied.

- **A:** Correct. The overall category equals the highest impact level among the three objectives.
- **B:** Incorrect. The lowest value is not used as the overall category.
- **C:** Incorrect. The category is based on impact analysis, not testing.
- **D:** Incorrect. Moderate is the average value, but FIPS 199 uses the highest value.

Source: https://csrc.nist.gov/pubs/fips/199/final

</details>

### Question 4 (Security Operations)

The EDR console shows that a workstation is running a known ransomware binary and is starting to encrypt files on a network share. What is the best immediate action?

- **A.** Pull the power cable at once so the encryption stops and nothing more is lost.
- **B.** Isolate the host with the EDR, keeping it powered on.
- **C.** Email the user and ask them to stop working.
- **D.** Wait for the encryption to finish so the full scope is known.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Quick containment limits damage. EDR network isolation cuts the host off from other systems while keeping it available for investigation.

- **A:** Incorrect. Shutting down may stop encryption but destroys volatile evidence in memory, such as keys and process data.
- **B:** Correct. Network isolation stops the spread and keeps memory evidence intact.
- **C:** Incorrect. This is too slow and unreliable for active ransomware.
- **D:** Incorrect. Waiting allows more damage and possible spread to other systems.

Source: https://csrc.nist.gov/pubs/sp/800/61/r3/final

</details>

### Question 5 (Security Operations)

A laptop seized in an insider investigation may be used in court. How should the analyst examine the disk?

- **A.** Let the employee's manager look through it first
- **B.** Boot the laptop normally and browse the files
- **C.** Image it via a write blocker; analyze the copy
- **D.** Copy files by drag-and-drop to a USB stick

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Forensic best practice is to preserve the original media, use write blockers, create verified images, document the chain of custody, and follow the organization's evidence policy.

- **A:** Incorrect. Untrained handling can alter evidence.
- **B:** Incorrect. Booting changes data and timestamps.
- **C:** Correct. This preserves the original and allows integrity checks.
- **D:** Incorrect. This changes metadata and is not a forensic copy.

Source: https://csrc.nist.gov/pubs/sp/800/86/final

</details>

### Question 6 (Secure by Design)

Many recent phishing links point to domains registered in the last few days. Which web control can reduce clicks on such links?

- **A.** A stronger Wi-Fi password
- **B.** Increasing mailbox size
- **C.** Filtering newly registered and risky domains
- **D.** Turning off browser updates

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

The CIS Controls include DNS filtering and URL filtering. Blocking newly seen or low-reputation domains reduces exposure to phishing and malware sites.

- **A:** Incorrect. Wi-Fi passwords do not filter websites.
- **B:** Incorrect. This has no effect on link risk.
- **C:** Correct. Category and reputation filtering stops access to many malicious sites.
- **D:** Incorrect. This weakens security.

Source: https://www.cisecurity.org/controls/email-and-web-browser-protections

</details>

### Question 7 (Cybersecurity Principles and Techniques)

After compromising a help desk workstation, an attacker uses stolen admin credentials to open RDP sessions to three file servers. Which ATT&CK tactic does this activity represent?

- **A.** Reconnaissance
- **B.** Lateral movement inside the network
- **C.** Initial access
- **D.** Exfiltration

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Lateral movement covers techniques that let attackers enter and control remote systems. Segmentation, least privilege, and monitoring of remote logins help limit it.

- **A:** Incorrect. Reconnaissance gathers information before an attack.
- **B:** Correct. The attacker moves from one system to others inside the network.
- **C:** Incorrect. Initial access was the first compromise of the workstation.
- **D:** Incorrect. Exfiltration is about moving data out, which has not happened yet.

Source: https://attack.mitre.org/tactics/TA0008/

</details>

### Question 8 (Secure by Design)

A company offers guest Wi-Fi in its lobby. A visitor on the guest network discovers that she can reach internal file servers. What is the best fix?

- **A.** Require guests to accept the acceptable use policy on a captive portal before connecting.
- **B.** Change the guest Wi-Fi password every week.
- **C.** Hide the guest network name (SSID).
- **D.** Isolate guest Wi-Fi to internet-only access.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Guest wireless networks should be logically separated from corporate networks, with firewall rules that allow only internet access.

- **A:** Incorrect. A captive portal records consent but does not prevent access to internal servers.
- **B:** Incorrect. Guests still receive the password and keep the same reach.
- **C:** Incorrect. Hiding the SSID does not stop traffic from reaching internal systems.
- **D:** Correct. Network separation prevents untrusted devices from reaching internal resources.

Source: https://csrc.nist.gov/pubs/sp/800/153/final

</details>

### Question 9 (Secure by Design)

An EU company wants to store customer personal data with a hosting provider in a country outside the EU that does not have an EU adequacy decision. What must be in place?

- **A.** Transfer safeguards such as standard contractual clauses
- **B.** Nothing, because data in the cloud is not subject to transfer rules
- **C.** Only a faster internet connection to the provider
- **D.** Approval from each customer by phone

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

GDPR Chapter V regulates transfers of personal data to third countries. Without an adequacy decision, safeguards such as standard contractual clauses are needed, together with an assessment of the risks.

- **A:** Correct. A legal transfer mechanism is required for countries without an adequacy decision.
- **B:** Incorrect. Transfers to third countries are regulated.
- **C:** Incorrect. Bandwidth is unrelated.
- **D:** Incorrect. Individual phone approval is not the standard mechanism.

Source: https://eur-lex.europa.eu/eli/reg/2016/679/oj

</details>

### Question 10 (Security Operations)

A SOC manager wants to know which common attacker techniques the current detection rules cover and where the gaps are. What is a good approach?

- **A.** Disable rules that create alerts
- **B.** Map rules to ATT&CK techniques and find gaps
- **C.** Buy more firewalls
- **D.** Count the total number of alerts each month

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

ATT&CK provides a shared framework to measure detection coverage. Teams can prioritize new detections for techniques used by the threats most relevant to them.

- **A:** Incorrect. This reduces coverage.
- **B:** Correct. Mapping reveals which behaviors are detected and which are not.
- **C:** Incorrect. Firewalls are not a coverage analysis method.
- **D:** Incorrect. Alert volume does not show technique coverage.

Source: https://attack.mitre.org/

</details>

## Sources

- [ISACA CCS exam content outline](https://www.isaca.org/credentialing/ccs/ccs-exam-content-outline)
- [ISACA CCS certification page](https://www.isaca.org/credentialing/ccs)
- [ISACA launch press release (1 Dec 2026)](https://www.isaca.org/about-us/newsroom/press-releases/2026/isaca-launches-new-early-career-cybersecurity-certification)

---

> **Free 10-question diagnostic quiz (score per domain):** https://certbite.pages.dev/isaca-ccs/?src=github
> **Full practice exams on Udemy:** https://www.udemy.com/course/isaca-ccs-cybersecurity-specialist-6-practice-exams/?couponCode=ISACACCS97
> $12.99 launch price with the coupon link, valid until 13 Jan 2027

Full guide on the web: https://certbite.pages.dev/isaca-ccs/guide/?src=github

## More free study guides: UK construction and security exams

- [CITB MAP test study guide 2026/27: pass mark, format and key topics](https://certbite.pages.dev/citb-map/?src=github)
- [SIA Door Supervisor exam study guide 2026/27: units, pass marks and key topics](https://certbite.pages.dev/sia-door-supervisor/?src=github)
- [SMSTS exam study guide 2026/27: pass mark, format and key topics](https://certbite.pages.dev/smsts/?src=github)
- [CSCS HS&E test: free diagnostic quiz](https://certbite.pages.dev/cscs/?src=github)

## License and disclaimer

Content licensed under [CC BY 4.0](LICENSE): share and adapt it with attribution to CertBite (Rayan Alami).

Unofficial study material by CertBite (Rayan Alami). Not affiliated with, endorsed by or sponsored by ISACA. ISACA, CCS and Certified Cybersecurity Specialist are trademarks of ISACA. The questions are original and are not real exam questions. Verify current exam details on isaca.org before you register. Partly prepared with AI assistance.
