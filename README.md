# KC7 — Blue Team Investigations

A collection of blue-team / SOC analyst investigation walkthroughs from the KC7 platform, covering KQL-based log analysis, phishing and malware triage, decoding/obfuscation challenges, and an insider-threat case.

## Cases

### CASE 01 — Investigate: Solvi System
An industrial-control software company becomes the target of phishing and reconnaissance activity.

- [Scenario overview](<CASE 01 - Investigate - Solvi System/main_scenario.md>)
- [Section 01 - KQL 101](<CASE 01 - Investigate - Solvi System/Section 01/Section 01 - KQL 101.md>)
- [Section 02 - Someone's Knocking](<CASE 01 - Investigate - Solvi System/Section 02/Section 02 - Someone's Knocking.md>)
- [Section 03 - Snail Mail](<CASE 01 - Investigate - Solvi System/Section 03/Section 03 - Snail Mail.md>)
- [Section 04 - EcoShock](<CASE 01 - Investigate - Solvi System/Section 04/Section 04 - EcoShock.md>)
- [Section 05 - Shocking Ending](<CASE 01 - Investigate - Solvi System/Section 05/Section 05 - Shocking Ending.md>)
- [Final investigation report](<CASE 01 - Investigate - Solvi System/investigation_report.md>)

### CASE 02 — Decoding 101
A primer on recognizing and decoding obfuscated attacker data: binary, hex, encodings, and CTF-style ciphers.

- [About this case](<CASE 02 - Decoding 101/case-about.md>)
- [Section 01](<CASE 02 - Decoding 101/Section 01/analysis.md>)
- [Section 02](<CASE 02 - Decoding 101/Section 02/analysis.md>)
- [Section 03](<CASE 02 - Decoding 101/Section 03/analysis.md>)
- [Section 04 (bonus — CTF ciphers)](<CASE 02 - Decoding 101/Section 04/analysis.md>)

### CASE 03 — Valdoria Votes: A Political Mystery
A claim of hacked voting machines is investigated through social-engineering and account-compromise evidence.

- [Scenario overview](<CASE 03 - Valdoria Votes - A Political Mystery/main_scenario.md>)
- [Section 01 - KQL 101](<CASE 03 - Valdoria Votes - A Political Mystery/Section 01 - KQL 101/analysis.md>)
- [Section 02 - A vote of no confidence](<CASE 03 - Valdoria Votes - A Political Mystery/Section 02 - A vote of no confidence/analysis.md>)
- [Section 03 - Snooping Around](<CASE 03 - Valdoria Votes - A Political Mystery/Section 03 - Snooping Around/analysis.md>)
- [Final case report](<CASE 03 - Valdoria Votes - A Political Mystery/case-report.md>)

### CASE 04 — Inside Encryptodera: An Insider Threat Scenario
A disgruntled-employee data collection incident overlaps with a ransomware attack and a separate data-exfiltration operation.

- [Scenario overview](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/main-scenario.md>)
- [Section 01](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/Section 01/analysis.md>)
- [Section 02 - Crypto Konquest](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/Section 02 - Crypto Konquest/analysis.md>)
- [Section 03](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/Section 03/analysis.md>)
- [Section 04](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/Section 04/analysis.md>)
- [Final report](<CASE 04 - Inside Encryptodera ~ An Insider Threat Scenario/final-report.md>)

## Structure

Each case folder contains:
- A scenario/overview file introducing the case and its learning objectives.
- One folder per section, each with its own `analysis.md` (or similarly named) walkthrough and supporting screenshots.
- A final report summarizing what happened and how the investigation was conducted.
