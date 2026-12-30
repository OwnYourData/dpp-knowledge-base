---
title: "Battery passport: what you need by 18 February 2027"
description: From 18 February 2027, every electric-vehicle battery, every battery for light means of transport and every industrial battery above 2 kWh placed on the EU market needs a digital passport. Which batteries are covered, who is responsible, what goes in, who may read what – and what is still undecided.
section: Basics
order: 4
audience: battery manufacturers, importers and distributors, compliance and product teams
last_reviewed: 2026-12-30
image: /assets/img/battery-scope.svg
image_alt: "A passport is required from 18 February 2027 for electric-vehicle batteries, batteries for light means of transport such as e-bikes, e-scooters and e-mopeds, and industrial batteries above 2 kWh including home storage – for every such battery placed on the EU market or put into service, including repurposed or remanufactured ones. No passport for portable batteries, starter batteries and industrial batteries up to 2 kWh. Responsible is the economic operator that places the finished battery on the market."
image_caption: "Which batteries need a passport from 18 February 2027 – and who is responsible for it."
image_width: 960
image_height: 396
cta:
  title: Build the passport on the published standards
  text: The DPP Manager classifies every attribute as public, for readers with a legitimate interest or for authorities – the same groups the Battery Regulation uses – and publishes through a DPP service. Free and open source.
  buttons:
    - label: Get the DPP Manager
      url: "https://github.com/OwnYourData/dpp-manager-public"
    - label: Role-based access explained
      url: "/kb/role-based-access/"
further:
  - title: Regulation (EU) 2023/1542 (batteries)
    url: "https://eur-lex.europa.eu/eli/reg/2023/1542/oj"
    what: Articles 77 and 78, Annex XIII
  - title: Digital Batteries Passport – data points by category
    url: "https://single-market-economy.ec.europa.eu/document/download/cd1e5e6c-4a4a-4b99-995a-49eb6916187e_en?filename=Digital+Batteries+Passport+-+data+point+by+category.pdf"
    what: the Commission's guidance, version 5 of 23 December 2026
  - title: "Draft act: access rights to certain parts of the battery passport"
    url: "https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/16473-Batteries-access-rights-to-certain-parts-of-the-battery-passport_en"
    what: the draft implementing regulation of 19 October 2026 – not adopted
  - title: DPP Registry – technical guidelines
    url: "https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/resources-documentation_en"
    what: user guide v1.04, API Integration Guide v1.1, Self-Hosted Authentication Guide v1.1, Semantic Data Guide v2.0 and the Semantic Data Artifacts 2.0.0
  - title: Batteries – Digital Product Passport
    url: "https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/batteries_en"
    what: the Commission's page on the battery passport
  - title: "Draft acts: minimum performance and durability, recycled content, labelling"
    url: "https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/14460"
    what: the draft of 29 September 2026; the drafts on recycled content (initiative 14858) and labelling (14456) are on the same portal
  - title: Delegated Regulation (EU) 2026/1770
    url: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026R1770"
    what: exemptions from the removability of portable batteries
  - title: Commission notice C/2026/5531
    url: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026XC05531"
    what: guidelines on removability and replaceability
  - title: Implementing Decision (EU) 2026/2048
    url: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026D2048"
    what: EN 18060:2025, the first harmonised standard under the Battery Regulation
  - title: European Parliament, position of 24 November 2026 (Omnibus IV)
    url: "https://www.europarl.europa.eu/doceo/document/TA-10-2026-0385_EN.html"
    what: the amendments to the Battery Regulation, procedure 2025/0134(COD)
  - title: Legislative Observatory, procedure 2025/0134(COD)
    url: "https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0134(COD)"
    what: adopted by the Council on 11 December 2026, signed on 16 December 2026
  - title: Battery Pass content guidance
    url: "https://thebatterypass.eu/assets/images/content-guidance/pdf/2023_Battery_Passport_Content_Guidance.pdf"
    what: industry guidance on every data attribute – not official
related:
  - role-based-access
  - dpp-roadmap
  - laws-and-standards
next_steps: [dpp-linter, getting-started]
---

<div class="tldr" markdown="1">
<p class="label">In short</p>

- From **18 February 2027**, electric-vehicle batteries, batteries for light means of transport and industrial batteries above 2 kWh need a passport when they are placed on the EU market or put into service.
- **Responsible** is the economic operator that places the finished battery on the market. It may have someone else keep the passport, but stays accountable.
- The content is fixed in **Annex XIII** of the Battery Regulation. The Commission's guidance lists **72 data points**; some do not have to be filled yet.
- Annex XIII splits the content into a **public** part, a part for **persons with a legitimate interest**, and a part for **authorities**.
- The **EU registry** now describes how battery passports are registered – per battery, in three subgroups – and how it reads them. Its check of the passport content is not switched on yet.
- Still missing: the rules on **who has a legitimate interest**. A draft was open for feedback until 16 November 2026; the Commission plans to adopt them in the first quarter of 2027. The date of 18 February 2027 stands regardless.
</div>

## Which batteries need a passport

The Battery Regulation, (EU) 2023/1542, is the first EU law that makes a digital product passport mandatory. Article 77 requires a passport for three kinds of batteries:

- **Electric-vehicle batteries** – traction batteries for electric and hybrid road vehicles.
- **Batteries for light means of transport** – e-bikes, e-scooters, e-mopeds.
- **Industrial batteries with a capacity above 2 kWh** – including home storage and other stationary storage.

It applies to every such battery placed on the EU market or put into service from 18 February 2027, wherever it was made. Portable batteries, starter batteries and industrial batteries up to 2 kWh need no passport.

## Who is responsible

The passport belongs to the **economic operator that places the finished battery on the market** – usually the company that assembles the battery pack, or the importer. Suppliers of cells and modules need no passport of their own.

The operator may authorise another operator in writing to keep the passport for it, for example a DPP service provider. It remains responsible for the passport being accurate, complete and up to date.

The passport follows the battery through its life:

- When a battery is **repurposed, reused or remanufactured**, the operator that puts it back on the market takes over and creates a **new passport linked to the original one**.
- When it becomes **waste**, responsibility passes to the producer, its producer responsibility organisation or the waste management operator.
- The passport **ends** once the battery has been recycled.

## What goes into it

Annex XIII lists the content. Some of it describes the **battery model** and is the same for every battery of that model; some is **specific to the individual battery** and changes over its life, such as the state of health.

To help operators prepare, the Commission published a guidance document with **72 data points**; the current version 5 is dated 23 December 2026. For each data point, it gives the legal source and whether it is mandatory, optional or conditional for electric-vehicle, light-transport and industrial batteries. It is guidance, not law: it states that it adds no legal obligations.

Several data points **do not have to be filled as of February 2027**, because the act that defines them is not ready or the obligation starts later:

| Data points | Why not yet, according to the guidance |
|---|---|
| carbon footprint declaration and label | the format is still to be set by an implementing act |
| responsible sourcing | required from 18 August 2028 |
| shares of recovered cobalt, lithium, nickel and lead | apply as Article 8 provides; the delegated act on recycled content is still a draft |
| instructions for use | on hold until the simplification package is adopted |
| material composition, rated capacity in Ah | repeat other data points |

Some data points do not apply to every category: the capacity threshold for exhaustion and the state of certified energy are for electric-vehicle batteries only. Remaining capacity and the other values of the state of health (data points 62 to 66) are mandatory for light-transport batteries with a battery management system and for stationary industrial storage with one. The data recorded during use – charging cycles, negative events, temperature and state of charge (68 to 71) – are mandatory as soon as the battery is in use; for a new battery, these and some other fields may stay without a value.

Version 5 also adds data point 72 for **voluntary data**, public and optional, and says that the raw materials of data point 15 are those defined in Regulation (EU) 2024/1252.

## Who may read what

{% include figure.html src="/assets/img/battery-access.svg" alt="Annex XIII in four points. Point 1, battery model, public: manufacturer, model, chemistry, capacity, hazardous substances, carbon footprint, declaration of conformity – anyone who scans the QR code; DPP Service class public. Point 2, battery model, restricted: detailed composition, part numbers, dismantling information, safety measures – persons with a legitimate interest, and notified bodies, market surveillance authorities and the Commission; class legitimate interest. Point 3, compliance: test reports – notified bodies, market surveillance authorities and the Commission; class authority. Point 4, individual battery over time: state of health, status, charge cycles, negative events – persons with a legitimate interest; class legitimate interest." caption="The four parts of Annex XIII, who may read each – and the matching access class in the DPP Service." width="960" height="435" %}

The passport is not all public. Repairers, second-life operators and recyclers get more than a consumer; authorities get the test reports. Article 77(2) also gives notified bodies, market surveillance authorities and the Commission access to point 2 – in the DPP Service the classes are ordered, so readers of the authority class see everything the legitimate-interest class sees. Building a passport therefore means deciding, attribute by attribute, who may see it – and keeping that decision adjustable, because the group with a legitimate interest is not defined yet. How that works is explained in [Role-based access to passport data]({{ '/role-based-access/' | relative_url }}).

**The draft rules – not adopted.** In a draft implementing regulation published for feedback on 19 October 2026, the Commission proposes that repairers, remanufacturers, repurposers, waste treatment operators, recyclers and training centres for these trades get the restricted model information, and that the purchaser of a battery, or a third party acting for it, gets the data of the individual battery. They could use and download the data only to assess, repair, repurpose, remanufacture or recycle the battery, and pass it on only to named recipients such as emergency services, customs or market surveillance, or with the consent of the operator. Readers of the information on safety measures could use and share it without restriction. The text may still change before it is adopted.

## How the passport is found

- **QR code.** From 18 February 2027, batteries carry a QR code. For batteries with a passport, it leads to the passport.
- **Unique identifier.** Each passport has a unique identifier following ISO/IEC 15459 or an equivalent standard – for example a GS1 Digital Link with the serial number of the battery. A draft delegated act of 29 September 2026 would require the QR code to follow EN 18220:2026 and the identifier EN 18219:2026, or their equivalent; it has not been adopted.
- **EU registry.** The identifier is recorded in the EU DPP registry set up under the Ecodesign Regulation, live since 20 July 2026. The registry records where the passport is; it does not hold its content. How a battery passport gets there is described in the next section.
- **Technical rules.** Article 78 asks for passports that are interoperable with the other EU product passports, built on open standards, machine-readable and searchable, free to access within each reader's rights, and available even after the operator has ceased to exist. The [published European standards]({{ '/laws-and-standards/' | relative_url }}) describe how such a system is built.

## How the registry reads a battery passport

In December 2026 the Commission published new versions of the registry's documents: the user guide for economic operators v1.04 of 17 December 2026, the API Integration Guide v1.1, the Self-Hosted Authentication Guide v1.1, the Semantic Data Guide v2.0 and release 2.0.0 of the **Semantic Data Artifacts** of 17 December 2026, under CC BY 4.0. The earlier note that battery passports could not yet be registered is no longer in the user guide.

- **One registration per battery.** Batteries have three subgroups – electric-vehicle, light-transport and industrial batteries – and are registered at item level only. The product identifier is an `https` address of at most 2,000 characters.
- **The registry fetches the passport.** It requests the product identifier without credentials, follows at most three redirects, all over HTTPS, and expects the passport as JSON in the compressed representation of EN 18223 – the one an EN 18222 service returns without a parameter. It then calls the same address with an access token of its own and expects the public and the restricted part in one document. A passport larger than 5 MB is not validated.
- **Fixed field names.** The artefacts describe the passport as one flat JSON object with fixed field names, and check it in four views: public, two restricted views for the model data – one for persons with a legitimate interest and authorities, one for notified bodies, market surveillance and the Commission – and one for the data of the individual battery. Coded values are given as codes, for example `"dppStatus": "validStatus"`. A text in several languages is a language map such as `{ "en-IE": "…" }` – the Semantic Data Guide calls this the one departure from the examples of EN 18223.
- **Named specifications.** In `contentSpecificationIds`, a passport lists the releases it follows: the core, batteries and its subgroup. The registry picks the schemas by them.
- **Mandatory public fields.** Besides the six fields of the header, the public view of release 2.0.0 requires 23 fields for every battery, plus 7 for electric-vehicle, 6 for light-transport and 1 for industrial batteries.
- **Not checked yet.** In the version available for testing, the user guide says, "verification of the DPP payload has not yet been implemented".

## What to do now

1. **Check which of your batteries are in scope** – category, capacity, and whether you are the one placing the finished battery on the market.
2. **Enrol your organisation in the EU registry.** This is possible now. It needs an EU Login and a qualified electronic seal – for a sole trader, a qualified electronic signature – with the key on a qualified device or at a qualified remote signing service.
3. **Collect the data** with your suppliers, using the Commission's list of 72 data points per category.
4. **Decide on identifiers and data carriers**: a unique identifier per battery and a QR code that leads to the passport.
5. **Make the passport readable for the registry**: at the product identifier, within three redirects, in the compressed representation without a parameter, with `contentSpecificationIds` for core, batteries and subgroup. From 30 December 2026, the DPP Service of OwnYourData serves a passport that names these releases in that form – language maps and `dppStatus` codes without a parameter, EN 18223 with `representation=full` – and the DPP Manager from version 0.1.17 has a product type for batteries of light means of transport that names them.
6. **Choose where the passports are kept** – yourself or a DPP service provider – and make sure they stay available if either of you stops operating.
7. **Classify each attribute** as public, for persons with a legitimate interest or for authorities, along Annex XIII, and keep the legitimate-interest group configurable.
8. **Plan the updates** for the data that changes over the battery's life, such as state of health.

## Before 18 February 2027: settled and open on 30 December 2026

Some things are settled and can be done now; others depend on acts or functions that do not exist yet.

| Settled – do it now | Open – may stay open for now |
|---|---|
| which batteries are covered, and who is responsible | who has a legitimate interest: build the restricted part, keep its readers configurable |
| the content of Annex XIII and the 72 data points of the guidance | data points the guidance marks as not to be filled as of February 2027 – carbon footprint, responsible sourcing, recycled content, instructions for use – may stay empty |
| a QR code on the battery and a unique identifier per passport | whether QR code and identifier must follow EN 18220 and EN 18219 – so far only a draft delegated act says so |
| enrolment of your organisation in the EU registry; the current release 2.0.0 of the Semantic Data Artifacts as the format of the passport | the registry's check of the passport content – not yet implemented in the version for testing |

## Other acts under the Battery Regulation

- **Performance and durability.** A draft delegated act of 29 September 2026 would set minimum values for rechargeable industrial batteries above 2 kWh and bind the QR code and the identifier in Article 77(3) to EN 18220:2026 and EN 18219:2026.
- **Recycled content.** A draft delegated act of 12 August 2026 would set how the recycled content of batteries is calculated and verified.
- **Labelling.** The implementing act on the format of the labels under Article 13(10) has not been adopted; its draft dates from 15 December 2025.
- **Removability.** Delegated Regulation (EU) 2026/1770 sets exemptions from the removability and replaceability of portable batteries and has been in force since 11 November 2026; the Commission's guidelines on removability and replaceability of portable and light-transport batteries were published as notice C/2026/5531 on 22 October 2026.
- **Harmonised standards.** Implementing Decision (EU) 2026/2048 cites EN 18060:2025, on the performance and durability of electric-vehicle batteries, as the first harmonised standard under the Battery Regulation. The six passport standards cited by Implementing Decision (EU) 2026/1736 give a presumption of conformity under the Ecodesign Regulation only, not under the Battery Regulation.

## Still open

> - **Persons with a legitimate interest.** The implementing act that defines who they are, and what they may download, share and re-use, was due by 18 August 2026. Its draft was open for feedback from 19 October to 16 November 2026; the Commission now plans adoption for the first quarter of 2027.
> - **Carbon footprint and recycled content.** The acts that set the format of the carbon footprint declaration and the rules for recycled content are not all in place, so those data points stay empty for now.
> - **Registration.** The user guide of 17 December 2026 describes the registration of battery passports, but the registry does not check their content yet; the validation is to follow with later updates.
> - **Simplification.** The digitalisation package (procedure 2025/0134(COD)) was adopted by the European Parliament on 24 November and by the Council on 11 December 2026, and signed on 16 December 2026; on 30 December 2026 it awaited publication in the Official Journal. It amends the Battery Regulation, but not Article 77. Calls from industry to postpone the passport are not a proposal of the Commission. No adopted act moves the passport date.
{: .open}

This article explains the rules; it is not legal advice. It reflects the state of 30 December 2026 – check the Regulation and the Commission's guidance before relying on a detail.
