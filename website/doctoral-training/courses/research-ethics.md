---
id: research-ethics
title: Research ethics and scientific integrity
sidebar_label: Research ethics and integrity
description: Six-hour seminar on research ethics, scientific integrity and professional conduct (25 November 2026), with the notes of lesson 1 and of the course supports on ethics, personal data and information security.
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

## What the course covers

- Ethics, morality, scientific integrity and professional conduct: how they differ, and the founding principles applied to research.
- Frameworks: the Nuremberg Code, the Declaration of Helsinki, the French national charter and the European Code of Conduct for Research Integrity; the role of ethics review bodies.
- Research involving people: the Jardé law (RIPH), data protection, participant information, informed consent and individual rights.
- Responsible management, hosting, confidentiality and security of research data.
- Misconduct (fabrication, falsification, plagiarism, publication fraud), conflicts of interest, probity and the researcher's responsibilities.
- Applying ethical reasoning to a case taken from the doctoral project.

---

## Notes — lesson 1: research ethics and scientific integrity (level 1)

### 1. Introduction

- **Topic.** What ethics means in computer science research.
- **Scope.** Scientific integrity: what a researcher must do, and how it is done in practice (*devenir / savoir en pratique chercheur*).
- **Objectives of the course.**
  1. Understand what is at stake: publication policy, social consequences.
  2. Tell the key notions apart: ethics, integrity, professional conduct.
  3. Understand the ethics bodies (*instances d'éthique*) and why they work differently from one sector to another.

### 2. Ethics: a formal definition

Ethics is a **branch of philosophy**. It asks for a **rational justification**, the reason why something is held to be true, and it bears on the **decisions taken about research**.

#### 2.1 Three words that are often confused

| Term | Applies to | In practice |
| --- | --- | --- |
| **Morality** (*morale*) | Global rules of a society | Collective ↔ individual, settled by discussion |
| **Ethics** (*éthique*) | Personal behaviour, oneself | What I decide to do, and why |
| **Professional conduct** (*déontologie*) | Decisions inside a profession, a team, a tool (an AI tool, for example) | Professional rules that regulate collaborations and development work; decided for the majority, they also protect you (compare the labour code) |

An example from software work: the many attempts (*tentatives*) at writing code are not what counts. What counts is the algorithm or solution that the team has thought through and agreed on.

**Morality and responsibility.** Responsibility lies with whoever decides or acts, engineers included. It means weighing the important risks before acting.

**Three ways of reasoning about a decision.**

| Approach | Question it asks | Notes from the session |
| --- | --- | --- |
| Duty (deontology) | Which rule applies? | Rules decided for the majority; codes of conduct, labour code |
| Virtue ethics | What would an honest, prudent, responsible person do? | Honesty, prudence, responsibility |
| Consequences | What will the action cause? | Consequences are assessed **before** acting: evaluate the technology against its effect on the population, with human dignity and a view of the world in mind |

**Ethics of responsibility.** Two extensions:

- the **precautionary principle**;
- **intergenerational** responsibility, towards those who will live with the consequences.

**The ethics triangle.** Three poles to balance in a decision: **responsibility**, **conviction** and **dignity**.

#### 2.2 Discourse ethics

- Ethics of communication: how we speak together.
- The basis for **collective decisions**, by grouping ideas.
- **Social justification**: the mood and response of the people involved (research carried out freely and with motivation). It sits at the political level, as a point of balance, and requires telling the different layers (individual, team, society) apart.

### 3. Values and ethical stance

- **Cultural schemas** in digital media, such as violence or racism: how to adjust behaviour, and how to limit it by a deliberate act.
- **Positive judgement** (a positive value), with criteria such as people already known to the researchers or the presence of **sensitive data**. Politics and society weigh on the group of researchers.
- **Awareness of risks.** Do not presume that everyone in the team accepts; think within the specific professional context; anticipate and plan solutions that minimise the problems of a system (nuclear power was the example).
- **Technology production and moral law.** Producing technology (AI, data centres) has to be discussed against moral rules. Work performance is built into collective arrangements.
  - Generalising a problem turns it into a **question of conscience**: taking risks or not.
  - An **ethics community** (care for people, review and analysis) handles the complexity, which leads to **laws and regulation** being applied.
- **Ethics by design.** Ethics is bounded by the design of the application and by digital reflection, done by the designer or engineer through a **collective decision**. It also covers elements such as the images on a poster.

### 4. Integrity

Integrity covers:

- **governance rules**;
- how **code and computations** are managed, which follows from the **research methodology**;
- the **reliability of data**;
- the way **co-authors** are added: adding someone who did not contribute is put on the same footing as **data fabrication**;
- the **protection of people's rights**, together with a **reproducible method**;
- how knowledge is **communicated**: apply results, but place them in a frame. **Model and prove** (evaluate the theory), so that the work can directly support, produce and finally propose something.

**Political dimensions of science, for society.**

- The topics chosen, for example in AI (models that are forbidden), affect **trust in research**, and this has to be settled within a thesis.
- Instruments that affect the public (professional organisations) depend on the type of engagement, including the language used.

### 5. Fundamental principles of research ethics

1. **Maximise the benefit**, for the person and for society.
2. **Respect rights and dignity.**
3. **Minimise risks and dangers.**
4. **Responsibilities and obligations.**
5. **Independence**, in particular when the research intervenes on human beings.

Further points from the end of the session:

- Research must be able to **evolve**, against the risks and the precautions they call for.
- Research across domains involving people falls under a **committee for the protection of persons** (CPP, *comité de protection des personnes*), with an obligation to consult it and to be controlled by it. The committee accepts or refuses the protocol.
- **Rule out the dead ends** by writing the protocol in advance (how the work will be done and produced): the obligations that apply, and a methodology that is clear and well thought out. This is the **guarantee of quality**.

### Preparing the case study

The assessment asks for an ethics case study on the doctoral project. Questions to work from, for certified reconfiguration of TSN:

- **Reliability of data.** Are benchmark stream sets, testbed measurements and simulation seeds published so that the bounds can be reproduced?
- **Precaution.** What happens when an admission decision is wrong in a safety-critical network? Which assumptions does the certificate rest on, and are they stated?
- **Authorship.** Who contributed to each result, and how is the use of AI tools for code and writing declared?
- **Responsibility.** Who is responsible for a reconfiguration that the controller accepted but that fails in the field?
- **Data handling.** Which data is open, restricted or confidential (industrial testbed traces, partner configurations)? Where is it stored, encrypted and backed up, and what do the collaboration agreements allow to publish?
- **Ethics review.** The project is outside the Jardé law (*hors RIPH*); if user studies or interviews are added, do they need a CER opinion, a consent form and an information notice?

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

---

## Course supports — lecture slides

Notes from the slides handed out after the seminar (*Éthique de la recherche — intégrité scientifique et déontologie*, B. Arruabarrena, Cnam, laboratoire DICEN). They fill in what the handwritten notes of lesson 1 only sketch.

### Why doctoral students are trained in ethics

The doctorate decree of 25 May 2016 (article 3) requires every doctoral school to train its students in research ethics and scientific integrity. The course aims to make each student able to spot the ethical questions in their own project: the regulatory frame (Jardé law, GDPR), the ethics bodies (CPP, CER, IRB), the protection of participants, the handling of research data, and the prevention of misconduct.

### Ethics, morality and professional conduct

Ethics comes from the Greek *ethos* (customs, way of being). It is the branch of moral philosophy that looks for a **rational justification** of what is right or wrong, and more broadly asks *who do we want to be?*

| | Given by | Question |
| --- | --- | --- |
| **Morality** | Society | What must I do? |
| **Ethics** | Oneself | How should I live? |
| **Professional conduct** | The profession | What does my profession prescribe? |

### Schools of thought

| School | Author | Idea | Example from the slides |
| --- | --- | --- | --- |
| Virtue ethics | Aristotle | The character of the designer: honesty, prudence, responsibility | Ethics training for engineers |
| Deontology | Kant | Universal rules; human dignity is an absolute imperative | GDPR: absolute rights of persons |
| Utilitarianism | Bentham, Mill | Judge actions by their consequences, maximise overall well-being | The trolley dilemma for autonomous cars |
| Ethics of care | Gilligan | Relationships and vulnerability, against abstract algorithms | Content moderation and vulnerable people |
| Ethics of responsibility | Jonas | Protect what is fragile; precaution; responsibility for past and future acts | |
| Discourse ethics | Habermas | A symmetric, honest discussion with everyone concerned gives the best solution | |
| Ethics triangle | Ricœur | Care for oneself, for others and for society; tension between convictions, responsibilities and dignity | |
| Social justice | Rawls | How happiness is distributed matters, not only the total; look after the least advantaged first | |

**An ethical stance** needs three conditions: **awareness** (the act is deliberate), **positive judgement** (it is tied to a positive value) and **justifying conviction** (one can say rationally why it is good).

### Three dimensions of research ethics

1. **Research with human participants**: protecting their rights (and those of the researchers and their employers).
2. **Scientific integrity**: how the researcher behaves towards their results.
3. **Social responsibility** of researchers and universities: the link between science and society.

Science produces knowledge that is honest, demonstrated, reproducible and refutable, but it cannot answer the ethical questions it raises by itself, so it needs a frame.

### Founding texts

| Year | Text | Contribution |
| --- | --- | --- |
| 1947 | Nuremberg Code | First international text on the ethics of medical research |
| 1964 | Declaration of Helsinki | Informed consent and information of participants |
| 1988 | Huriet-Sérusclat law | Committees for the protection of persons in biomedical research |
| 1997 | Oviedo Convention | Human rights against applications of biology and medicine |
| 2015 | National charter for research integrity | Honesty, integrity, responsibility in research careers |
| 2016 | Doctorate decree and Jardé law | Mandatory training; frame for research involving people |

**Fundamental principles**: respect for persons (autonomy), beneficence, justice, integrity, non-maleficence (*primum non nocere*) and responsibility (retrospective and prospective). The six key principles of ethical research: maximise benefits and minimise risks; respect rights and dignity; voluntary and informed participation; integrity and transparency; clear responsibilities and accountability; independence, with unavoidable conflicts of interest declared.

### The Jardé law and ethics bodies

The Jardé law (in force since 2016) covers **research involving the human person** (RIPH) aimed at biological or medical knowledge, in three categories:

| Category | Type of research |
| --- | --- |
| RIPH 1 | Interventional, with risks |
| RIPH 2 | Interventional, minimal risks and constraints |
| RIPH 3 | Non-interventional, no risk or constraint |

Research outside this scope (much of the human and social sciences, and computer science) is *hors RIPH*.

| Body | Role | Opinion |
| --- | --- | --- |
| **CPP** — committee for the protection of persons | Reviews RIPH protocols under the Jardé law | Mandatory |
| **CER** — research ethics committee | Reviews projects outside the Jardé law | Advisory |
| **CEEA** — animal experimentation ethics committees | Reviews research on animals | |
| **IRB** — Institutional Review Board (US) | Validation now required by most international journals; registered with the OHRP | Gives an IRB number |

National bodies: the federation of CERs, the CNCPP (coordination of CPPs), **Ofis** (French office for scientific integrity), the **CCNE** (national consultative ethics committee) and the CNREEA (animal experimentation).

A committee reviews the methodology, the recruitment and selection of participants, their protection, the quality of the consent and information, and confidentiality. Funders and publishers may ask for the approval number; Horizon Europe and ANR projects must assess their ethical risks before applying.

### Personal data and participants' rights

Obligations under the GDPR: informed consent (free, specific, explicit), data minimisation and purpose limitation, privacy through anonymisation or pseudonymisation, transparency (notice or register), security and confidentiality, and the researcher's responsibility to document every processing step.

Participants have the right to refuse and to withdraw at any time without prejudice, to be informed (purpose, risks and benefits, method, costs or payment, who processes their data), to confidentiality, to a contact person, and to the overall results. Their GDPR rights are **access, rectification, erasure, restriction and objection**; article 89 of the GDPR allows research derogations with appropriate safeguards. Ask the DPO and see the CNIL guidance.

**Hosting research data.** Health data goes to certified health hosts; other data to the institution's own infrastructure or the open science services (Huma-Num, OPIDoR for FAIR data management plans, DoRANum, CNRS services).

### Scientific integrity

Since the research programming law of 24 December 2020, integrity is written into the Research Code (art. L. 211-2): research must be **honest and scientifically rigorous**, guaranteeing **impartiality** and **objectivity**, to keep society's trust. Reference texts run from the UNESCO recommendation (1974, revised 2017) through the Singapore Statement (2010), the national charter (2015) and the European Code of Conduct (ALLEA, 2017, revised 2023).

What is at stake: **exemplarity** (research is a public service), **performance** (competitive funding demands guarantees) and **political trust** (rational collective choices rather than conspiracy thinking).

The European Code rests on academic freedom, responsibility and competence, the demand for truth and critical thinking, and fairness in evaluations. Its main breaches are failures of **reliability**, **respect**, **honesty** and **accountability**.

### Publication fraud

The pressure to publish (more researchers, more papers each, bibliometric evaluation, funding, careers) fuels fraud. Retractions keep rising; two thirds to three quarters of them are due to fraud. Cases from the slides: J. Boldt (93 of 102 papers retracted) and Y. Fujii (183 of 200), where many co-authors did not know they were co-signing; and A. Wakefield's 1998 MMR–autism paper in *The Lancet*, built on an undeclared conflict of interest, retracted in 2010 after being cited over 600 times, with lasting damage to vaccination rates.

| Misconduct | Definition |
| --- | --- |
| **Fabrication** | Inventing results and recording them as real |
| **Falsification** | Manipulating materials, equipment or processes, or changing or omitting data without justification |
| **Plagiarism** | Using others' work or ideas without citing the source. Copying is counterfeiting (civil or criminal liability); unacknowledged inspiration is *parasitism* (civil or disciplinary sanctions) |

Questions to ask of a journal: who owns the published paper, how and at what cost it is accessible, how long the journal will last, and how transparent its review process is.

**Conflicts of interest**: prior personal, family, political or professional links must not affect recruitment or the assessment of scientific quality. Declaring them and stepping aside prevents corruption.

### Professional conduct of public servants

The public service charter that applies to researchers sets out ten articles: respect for the law; dignity, impartiality, integrity and probity (with a duty of restraint in public); carrying out assigned tasks; professional secrecy and discretion; preventing conflicts of interest; limits on holding several jobs; limits on gifts and invitations; respect for persons and non-discrimination; secularism; and handling breaches of integrity.

---

## Course supports — personal data in research

Notes from the data protection officer's presentation and the two templates that came with it: a consent form and an information notice for collecting personal data.

### What counts as personal data

Any information that identifies a person **directly or indirectly**: a name, but also a recorded voice, an email or IP address, a photo, or an "anonymous" quotation precise enough to point to one person in a small town. A processing is lawful only if it rests on a **legal basis** and respects the **six principles** below.

### Legal basis

The legal basis must be chosen **before** processing starts and stated in the information given to participants; without one, no data may be collected, used or reused. Article 6 of the GDPR lists six bases (consent, contract, legal obligation, vital interests, public interest mission, legitimate interests). In research, two are used in practice:

| Basis | When | Consequence |
| --- | --- | --- |
| **Consent** | Surveys, interviews, questionnaires | Must be express, free, specific and positive (an unticked box the person ticks), and can be withdrawn at any time; information notice and signed consent at collection |
| **Public interest mission** | Research that falls within the institution's public mission, for example reusing surveys run by others | The processing must stay within that mission |

### The six principles

1. **Lawfulness, fairness and transparency**: the person is told the processing exists.
2. **Purpose limitation**: explicit, legitimate purposes; no incompatible reuse.
3. **Data minimisation**: only what is needed (an age band rather than a birth date; neutral free-text comments).
4. **Accuracy**: inaccurate data is corrected or erased without delay.
5. **Storage limitation**: keep identifying data no longer than needed, typically in three stores — an **active** base during analysis, an **intermediate** restricted base to defend results if challenged, and an **anonymised archive**.
6. **Integrity and confidentiality**: technical and organisational security. A data breach (theft, loss, wrong recipient) must be notified to the CNIL **within 72 hours**.

Breaching them exposes the institution and its head to criminal penalties.

**Sensitive data** (ethnic origin, political, religious or philosophical opinions, union membership, genetic, biometric or health data, sex life or orientation) may not be processed in principle. Research is an exception with reinforced safeguards: a **privacy impact assessment** (PIA) prepared by the project lead together with the CISO and the DPO.

### What a consent form contains

- The scientific coordinators and the DPO as contacts, and the aim of the study.
- The categories of data collected, the controller, the recipients and the retention period (in the template, two years after the last publication, then five years pseudonymised; anonymised as soon as identification is no longer needed).
- The participant's GDPR rights and the right to complain to the CNIL.
- The participant's declarations: free participation, time to think, withdrawal at any time without justification, informed of aims, benefits and drawbacks, possible audio or photo recording, pseudonymised or anonymised use in publications, restricted access to the data, and being told of any new information during the study.
- Signatures of the participant (*lu, compris et approuvé*) and of the researcher.

### What an information notice contains

| Section | Content |
| --- | --- |
| Controller | Who runs the project; direct or indirect collection, and its source |
| Purposes | Main aim; the type of collection (interview, recorded or not; questionnaire; logbook; GPS or connected device that can be switched off) |
| Data collected | Only the categories ticked, sensitive ones included where they apply |
| Legal basis | Public service mission or consent |
| Free participation | Voluntary, withdrawal without consequence |
| Confidentiality | Anonymisation, or pseudonymisation with a correspondence table held only by the project lead |
| Recipients and transfers | Who receives the data; kept in France, in the EU, or outside the EU with a stated safeguard |
| Retention | End of the active base, then archiving (in full if of scientific value, otherwise anonymised) |
| Security | Who can access the data, contractual safeguards for providers, physical and logical measures |
| Dissemination | Results published anonymously |
| Rights | Access, rectification, erasure, restriction, objection, withdrawal of consent; contacts; complaint to the CNIL |
| References | GDPR (Regulation (EU) 2016/679) and the French data protection act of 6 January 1978 |

---

## Course supports — information security for researchers

Notes from the CISO's slides on good practice and basic security hygiene. The slides are marked for restricted internal use, so only the general practice is kept here; internal figures, services and contacts are left out.

### Principles and threats

- **Confidentiality, integrity, availability**, plus **traceability** (who did what, when and why).
- Current threats: **ransomware** (files encrypted for ransom, often leaked or sold anyway) and **infostealers** (malware from pirated software, attachments or fake updates that exfiltrate passwords, API keys and session cookies). Usual motives range from fraud to espionage, which targets research specifically.
- Attacks exploit people (**social engineering**) and bugs. With AI, vulnerabilities are found faster and exploits follow patches within hours; attackers move laterally, escalate privileges and go through suppliers (**supply chain**).
- Most successful attacks start with **phishing**.

### Research data

- The researcher is the **custodian**, not the owner, of the data they produce: it belongs to the institution, which governs it. The researcher owns the knowledge published from it. Collaboration and funding agreements take precedence; read them before sharing anything.
- Before publication nothing is public, so everything is protected. Data does not leave with you and does not go on a personal cloud. Beware informal collaborations, plagiarism and data corruption.
- Classify data as **open**, **restricted** or **confidential** (personal or medical data, trade secrets, upcoming patents, third-party rights), and know where it is and who can access it.
- Use institutional or partner tools for research, not personal drives. Free online tools (PDF converters, file scanners, generative AI) mean sending data to a third party: *if it's free, you are the product*.
- Open data and FAIR: who holds the rights, who decides on access and retention, and what must be kept to reproduce the results.
- The classic disaster: a doctoral student's unencrypted, unbacked-up laptop is stolen six months before the defence with three years of measurements.

### Authentication

- Factors: something you know, have or are; prefer **multi-factor authentication**.
- Strength is the number of combinations to try: six lowercase letters fall in minutes. Use **at least 12 random characters** mixing cases, digits and symbols; change them when in doubt rather than on a fixed schedule.
- **One password per account**, kept in a **password manager** (KeePassXC, audited by ANSSI), with a strong master password and a separate vault for personal accounts; never in the browser, in scripts or in an email.

### Phishing

Suspect requests to log in or give personal data, promises of gains or refunds, urgency and threats. Check the real sender address, confirm surprising messages through another channel, type URLs yourself, and distrust short links, QR codes, look-alike domains (a Cyrillic letter in place of a Latin one) and links whose text differs from their target. A URL can carry encoded personal data; when in doubt, ask the CISO before sending it anywhere.

### Storage, backups and sharing

- **Encrypt** laptops and removable drives (VeraCrypt, Cryptomator, PeaZip); disk encryption only protects data at rest. Losing the key loses the data.
- Keep data on **three media in different places**; a backup keeps old versions, it is not a copy.
- Never plug in an unknown USB device; encrypt data in transit (HTTPS, VPN, SSH).
- Never send secrets in clear text; share them through a one-time link.
- Emptying the trash does not erase files; wipe or destroy media before disposal (overwriting does not work on flash storage).

### Daily practice

Up-to-date antivirus and patches, a firewall, trusted Wi-Fi (eduroam) and the VPN, Bluetooth off when unused, a non-administrator daily account, automatic screen lock, least privilege, only trusted and needed software, personal and professional uses kept apart, and devices never left unattended. *Security is not a product you buy but procedures you follow*, and *research is public, its means, tools and data are not*.
