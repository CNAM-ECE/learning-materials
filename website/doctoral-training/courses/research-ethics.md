---
id: research-ethics
title: Research ethics and scientific integrity
sidebar_label: Research ethics and integrity
description: Six-hour seminar on research ethics, scientific integrity and professional conduct (25 November 2026), summarised from the handwritten notes and the course supports.
---

# Research ethics and scientific integrity

A six-hour, French-language seminar on research ethics, scientific integrity and professional conduct (*Éthique de la recherche, intégrité scientifique et déontologie*). Programme on [ADUM](https://adum.fr/phd/formation/catalogue.pl?mod=3783710&parent=moduleaccept).

| Detail | Information |
| --- | --- |
| Date | 25 November 2026, 09:00–12:00 and 14:00–17:00 |
| Duration | 6 hours |
| Language | French |
| Venue | Cnam, Amphi Fourastié, Paris |
| Status | Attended; mandatory |
| Assessment | Attendance (50%) and an ethics case study applied to the doctoral project (50%) |

**Sources**, kept in the [doctoral-training repository](https://github.com/CNAM-ECE/doctoral-training/tree/main/courses/research-ethics): the handwritten notes; the [lecture slides](https://github.com/CNAM-ECE/doctoral-training/blob/main/courses/research-ethics/research-ethics-slides.pdf) (B. Arruabarrena, Cnam), sections 1–4 and 6; the [data protection presentation and templates](https://github.com/CNAM-ECE/doctoral-training/blob/main/courses/research-ethics/personal-data-consent-and-notice.docx), section 5; the [information security slides](https://github.com/CNAM-ECE/doctoral-training/blob/main/courses/research-ethics/information-security-slides.pdf), section 7.

:::note[Why the course exists]

The doctorate decree of 25 May 2016 (art. 3) makes this training mandatory. The goal: spot the ethical questions in one's own project.

:::

## 1. Ethics, morality and professional conduct

Ethics asks for a **rational justification** of right and wrong: *who do we want to be?*

| Term | Given by | Question |
| --- | --- | --- |
| **Morality** | Society | What must I do? |
| **Ethics** | Oneself | How should I live, and why? |
| **Professional conduct** (*déontologie*) | The profession | What does my profession prescribe? Its rules also protect you |

Responsibility lies with whoever decides or acts, engineers included: weigh the risks **before** acting.

## 2. Ways of reasoning

| School | Author | Idea |
| --- | --- | --- |
| Virtue ethics | Aristotle | What would an honest, prudent person do? |
| Deontology | Kant | Apply a universal rule; dignity is absolute (e.g. GDPR rights) |
| Utilitarianism | Bentham, Mill | Judge by consequences (e.g. trolley dilemma for autonomous cars) |
| Ethics of care | Gilligan | Relationships and vulnerability over abstract rules |
| Responsibility | Jonas | **Precautionary principle**, duty to future generations |
| Discourse ethics | Habermas | Honest, symmetric discussion with all concerned |
| Ethics triangle | Ricœur | Balance convictions, responsibilities and dignity |
| Social justice | Rawls | The least advantaged first |

An **ethical stance** is deliberate, tied to a positive value, and justifiable. Do not assume the team shares your values. **Ethics by design**: build ethics into the system by collective decision.

## 3. Research ethics: principles and founding texts

Science cannot answer its own ethical questions. The frame has three dimensions: **protecting participants**, **scientific integrity**, **social responsibility**.

Founding texts: Nuremberg Code (1947), Declaration of Helsinki (1964, informed consent), Huriet-Sérusclat law (1988), Oviedo Convention (1997), national integrity charter (2015), doctorate decree and Jardé law (2016).

**Principles**: maximise benefits, minimise risks; respect dignity; voluntary, informed participation; transparency; accountability; declared conflicts of interest. Underneath: autonomy, beneficence, non-maleficence, justice.

## 4. Regulation and ethics bodies

The **Jardé law** covers research involving the human person (**RIPH** 1, 2, 3, by decreasing risk) aimed at medical knowledge. Most computer-science research is *hors RIPH*.

| Body | Scope | Opinion |
| --- | --- | --- |
| **CPP** | RIPH protocols | Mandatory |
| **CER** | Research outside the Jardé law | Advisory |
| **CEEA** | Animal experimentation | Mandatory |
| **IRB** (US) | Asked by most international journals | Approval number |

National bodies include **Ofis** (integrity) and **CCNE**. Funders (Horizon Europe, ANR) and publishers may ask for an approval number. **Write the protocol in advance.**

## 5. Personal data

**Personal data** identifies someone directly or indirectly: name, voice, email, IP address, photo, a revealing quotation.

- **Legal basis**, chosen before processing: **consent** (free, specific, withdrawable) for surveys and interviews, or **public interest mission**.
- **Six principles**: lawfulness and transparency; purpose limitation; minimisation (an age band, not a birth date); accuracy; limited storage; integrity and confidentiality (breach reported to the CNIL within **72 hours**).
- **Sensitive data** (health, opinions, religion, biometrics…) is forbidden in principle; research needs a **privacy impact assessment** with the CISO and DPO.
- **Participants' rights**: refuse or withdraw freely; be informed of aims, risks and results; access, rectification, erasure, objection (with research derogations, GDPR art. 89). Prefer pseudonymisation; host data on institutional services (Huma-Num, OPIDoR).
- **Templates**: a **consent form** (aim, data, controller, retention, rights, participant's declarations, signatures) and an **information notice** (controller, purposes, legal basis, recipients, retention, security, rights).

## 6. Scientific integrity and misconduct

Since 2020 the Research Code (art. L. 211-2) requires research to be **honest and rigorous**. Reference: the European Code of Conduct (ALLEA, revised 2023). In practice: **reliable data**, a **reproducible method**, managed code, honest **authorship** (adding a non-contributor is as serious as fabricating data), results stated within their frame.

| Misconduct | Definition |
| --- | --- |
| **Fabrication** | Inventing results |
| **Falsification** | Altering processes or data without justification |
| **Plagiarism** | Using others' work without citation |
| **Conflict of interest** | Undeclared links affecting an assessment |

Publish-or-perish pressure fuels fraud (Boldt, Fujii, Wakefield). Check journals too: ownership, cost, review transparency. Public-service duties: probity, impartiality, restraint, professional secrecy.

## 7. Information security for research

- **Threats**: ransomware, infostealers, phishing (where most attacks start), supply-chain attacks, research espionage.
- **Research data** belongs to the institution: nothing public before publication, no personal cloud; classify as open, restricted or confidential. Free online tools and generative AI hand data to a third party.
- **Accounts**: multi-factor; 12+ random characters; one password per account in a manager (KeePassXC).
- **Phishing**: check the real sender, confirm by another channel, distrust short links and QR codes.
- **Storage**: encrypt devices, keep three copies, no unknown USB keys, wipe media before disposal.

:::tip[Key idea]

Research is public; its means, tools and data are not.

:::

## Preparing the case study

Questions for certified reconfiguration of TSN:

- **Data**: are stream sets, testbed measurements and seeds published so the bounds can be reproduced?
- **Precaution**: what if an admission decision is wrong in a safety-critical network? Are the certificate's assumptions stated?
- **Authorship**: who contributed what, and how is AI use declared?
- **Responsibility**: who answers for an accepted reconfiguration that fails in the field?
- **Data handling**: which testbed traces and partner configurations are confidential, and what do the agreements allow to publish?
- **Ethics review**: *hors RIPH*; user studies would need a CER opinion, consent form and information notice.

<details>
<summary>Original handwritten pages (9 pages, French)</summary>

![Page 1: lesson title, introduction and objectives](/img/doctoral-training/research-ethics/page-01.jpg)
![Page 2: formal definition and terminology](/img/doctoral-training/research-ethics/page-02.jpg)
![Page 3: morality, responsibility and virtue ethics](/img/doctoral-training/research-ethics/page-03.jpg)
![Page 4: ethics of responsibility, ethics triangle and discourse ethics](/img/doctoral-training/research-ethics/page-04.jpg)
![Page 5: values and ethical stance](/img/doctoral-training/research-ethics/page-05.jpg)
![Page 6: technology production, ethics community and ethics by design](/img/doctoral-training/research-ethics/page-06.jpg)
![Page 7: integrity](/img/doctoral-training/research-ethics/page-07.jpg)
![Page 8: political dimensions and fundamental principles](/img/doctoral-training/research-ethics/page-08.jpg)
![Page 9: protection committee and research protocol](/img/doctoral-training/research-ethics/page-09.jpg)

</details>
