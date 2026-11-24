---
title: "Vaiyu Solutions selected as a Twenty partner"
date: 2026-11-26
author: "Vaiyu Solutions"
excerpt: "Twenty, the open-source CRM, has selected Vaiyu Solutions as a Twenty partner. We built a custom CRM on Twenty that runs on a client's own infrastructure, with a person reviewing every AI draft."
tags: [press release, partnerships, open source]
cover: /img/twenty-crm-partner.png
---

**Miami, FL, USA · November 26, 2026** · Vaiyu Solutions has been selected as a Twenty partner integrator. [Twenty](https://twenty.com) is an open-source CRM that organizations can host themselves. We are proud of this selection, and we want to be specific about the work behind it.

Twenty's partner application asks which areas of Twenty you have used in a real project, and what you actually did rather than what you offer. We answered with one project.

That project is an outbound sales CRM for a client whose sales team generates 5 to 25 cold leads a week. We built three custom objects, Lead, Outreach Message and Reply, and four workflows: lead intake, sending each lead to the sales manager, outreach drafting, and reply handling. Sales owners work from pipeline views and get email reminders to follow up.

The Twenty server, its database and our frontend build run on the client's infrastructure, not on Twenty Cloud. Our frontend is a customized fork of Twenty's open-source frontend.

We are proud of the work itself. Our team built it, and a client trusted us with its sales process. We are also proud to be a Twenty partner.

## How this fits our approach

Open source is part of how we work. Our founder created [GaNDLF](https://github.com/mlcommons/GaNDLF). Our team's open-source record includes core roles on [MedPerf](https://github.com/mlcommons/MedPerf) and [OpenFL](https://github.com/securefederatedai/openfl). A client's security team can read the code its CRM runs.

Security starts with where the data lives. Lead records sit in a database the client hosts. Outreach drafting sends a lead's details to a hosted language model, GPT-5.6 Terra, and we say so plainly. If lead details cannot go to a hosted model, the drafting endpoint can be a model the client hosts instead, a one-time configuration choice.

Safety starts with who decides. The workflows do the clerical work, and a person decides who works each lead and what goes out. Every draft is stored with its lead, the model that wrote it, its review status and the rep who reviewed it.

Our team's background is AI in hospitals, where someone has to answer for the result. A sales CRM is a smaller version of that problem. We bring the same discipline to both: a named person answers for each decision, and we claim only what we can show. That is the standard behind our work in regulated industries.

## What this means for clients

If your team sells in a way a standard CRM does not fit, start with a discovery sprint. It takes two to four weeks, maps how your team sells, drafts the data model and costs the build. It ends in a costed plan you keep either way. If a standard CRM fits how you sell, we will say so on the first call. Read more about our [custom CRM work](https://vaiyu.solutions/crm/).

## About Vaiyu Solutions

Vaiyu Solutions takes AI from architecture to production for organizations in industries where it has to be right. Learn more at [vaiyu.solutions](https://vaiyu.solutions/), or write to [support@vaiyu.solutions](mailto:support@vaiyu.solutions).
