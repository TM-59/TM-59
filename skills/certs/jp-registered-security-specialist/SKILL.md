---
name: jp-registered-security-specialist
description: Use when preparing for Japan's Registered Information Security Specialist examination (SC) run by IPA — the multiple-choice parts (subjects A-1 / A-2, formerly morning I / morning II) and the descriptive part (subject B, formerly afternoon), exemptions, using IPA's published past papers, and turning hands-on security work into written answers. Also use when writing practice questions on web security, cryptography, network and incident response at this level.
---

# Registered Information Security Specialist examination (SC)

Bottom line: **win subject A by repeating IPA's published past papers, and spend time on subject B practising "reading the situation and writing the basis"**. You may use the title only after registering once you pass (passing the exam and registering are separate).

## Exam structure (check IPA's guide for each year)

| Part | Format | Key points |
|---|---|---|
| Subject A-1 (formerly morning I) | 30 multiple-choice questions, 50 minutes | common knowledge of the Information Technology Engineers Examination. There is an **exemption** for some earlier passes and similar |
| Subject A-2 (formerly morning II) | 25 multiple-choice questions, 40 minutes | specialist knowledge centred on security |
| Subject B (formerly afternoon) | descriptive, 150 minutes, choose 2 of 4 questions | read a case and write causes, countermeasures and settings within word limits |

- Each part has a pass mark (60 % of the full mark), and if an earlier part is below its pass mark, the later parts are not scored.
- The format, schedule and part names keep changing (the move to CBT, the renaming from morning/afternoon to subjects A/B). **Subject B of SC is a single part**, unlike the B-1 / B-2 of other advanced exams.

Primary source: IPA, the Information Technology Engineers Examination and Registered Information Security Specialist Examination https://www.ipa.go.jp/shiken/ (publishes the outline, syllabus, past papers with sample answers and scoring comments).

## How to study

1. **Subject A**: solve the most recent published past papers one year at a time. The same points come up repeatedly, so keep going until you can write in one line "why it is wrong" for each option you got wrong.
2. **Fill the gaps in the basics**: cryptography (symmetric keys, public keys, hashes, signatures, key exchange), TLS, authentication (password storage, multi-factor, OAuth/OpenID Connect, passkeys), web vulnerabilities (each item of the OWASP Top 10), networks (DNS, the mail authentication methods SPF/DKIM/DMARC, firewalls, VPNs), incident response, laws and guidelines.
3. **Subject B**: practise finding the statements that support the answer in the setting of the question (architecture diagrams, logs, configuration files). Make each answer "a sentence with a basis, using the words of the question, within the word limit". Check the viewpoints asked for in the scoring comments.
4. Turn practical experience into the shape of an answer: "what happened → why it happened (the mechanism) → what to change and how (specific settings and steps)".

## When writing your own questions

- Check the basis of the correct answer against the text of primary sources (IPA, NIST, OWASP, IETF RFCs, JPCERT/CC, laws). Use articles and summary sites only as an entry point, never as the basis.
- Even for the same point, rebuild the situation, numbers and options, avoiding stock wrong options.
- For versioned material (the year edition of the OWASP Top 10, the version of a standard), state the version.

## Pitfalls

- Confusing **hashing and encryption**, **signing and encryption**, and **authentication and authorisation**.
- Mixing up the roles of the 3 mail authentication methods (sender IP, signature, policy).
- Writing generalities in subject B. Answers that do not touch the question's own setting (server names, ports, log times) score nothing.
- Going over the word limit, or answering in a different form from the question (answering "the reason" with a countermeasure).
- Planning with outdated information on schedules and formats that change by year.

## Self-check

- Can you solve one year of subject A past papers in real exam time and stay reliably above 60 % in both parts?
- Can you solve one subject B past question in time, compare its viewpoints with IPA's sample answer, and put into words the viewpoints you missed?
- Can you explain the main attacks (XSS, CSRF, SQL injection, SSRF, credential stuffing) from a blank sheet in 3 points: mechanism, countermeasure and detection?
