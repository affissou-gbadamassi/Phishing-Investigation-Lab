# Project 3 — Phishing Incident Response Playbook

**Exercise:** IR-001  
**Author:** Affissou Gbadamassi  
**Validation:** Simulated tabletop walkthrough

## What did I build?

I wrote a response playbook that takes a reported phishing email from intake through containment, recovery, and closure. It assigns decision owners and describes how the response changes when a user receives the email, clicks a link, or submits work credentials.

## Why did I build it?

[PHISH-001](../README.md) demonstrated email investigation and an evidence-based verdict. IR-001 uses that case as a starting point to practice coordination across SOC, email, identity, and help desk teams. The credential exposure scenario is fictional. Recipient activity in PHISH-001 remained unverified.

## Project files

- [Phishing incident response playbook](playbook.md)
- [Tabletop scenario and decision log](tabletop.md)
- [After-action report](after-action.md)

The walkthrough identified two improvements: ask about each kind of user interaction at intake, and assign an owner to confirm that account containment completed. The playbook incorporates both changes. The exercise evaluated decisions on paper. It did not validate production tools, permissions, timelines, or containment outcomes.

[Reference — NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
