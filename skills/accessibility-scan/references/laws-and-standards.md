# Laws and standards (Brazil, United States, European Union)

Status as of December 2026. Laws change: before citing a date or a legal status in a report, check the accessibility log (see SKILL.md) and, if the point matters, the primary source. Never invent an article number, a clause number or a deadline. If you are not sure, say so.

## The common technical base
- **WCAG 2.2** (W3C, October 2023), levels A, AA and AAA. Almost every law below points to WCAG, directly or through a national standard. Level AA is the practical market and legal baseline.
- **WAI-ARIA 1.2** and the **ARIA Authoring Practices Guide (APG)**: how custom widgets must behave with screen readers and keyboards.

## Brazil
- **Lei Brasileira de Inclusão (Lei 13.146/2015), art. 63:** websites of companies headquartered or with commercial representation in Brazil, and of government bodies, must be accessible to people with disabilities. It is the legal basis; it has no technical detail.
- **ABNT NBR 17225:2025**, "Acessibilidade em conteúdo e aplicações web — Requisitos" (published March 11, 2025). It is based on WCAG 2.2, with levels A, AA and AAA, and separates requirements from recommendations. It is the national technical reference for the web. Free to read on the ABNT website.
  - When citing it, name the WCAG criterion it aligns with. Do not invent NBR clause numbers.
- **ABNT NBR 17060:2022:** accessibility of mobile apps.
- **eMAG 3.1:** mandatory for federal government websites; older than WCAG 2.2.
- **Libras (Brazilian Sign Language):**
  - Lei 10.436/2002 recognizes Libras as a means of communication;
  - Decreto 5.626/2005 regulates it.
  - **VLibras** is the free government tool (vlibras.gov.br) that translates website text into Libras with an avatar. It is not an "overlay" that claims to fix the site.
  - Brazil-only expectation: Brazilian users expect Libras options; captions in Portuguese do not replace them.
- **Consumer and e-commerce:**
  - Código de Defesa do Consumidor;
  - Decreto 7.962/2013 (clear seller information online).
  - Accessible information to the consumer is part of the right to adequate information.

## United States
- **ADA Title III** (places of public accommodation): courts have applied it to websites of businesses. There is no technical regulation for private websites; settlements and courts use **WCAG 2.1 or 2.2 AA** as the benchmark. Lawsuits are frequent.
- **ADA Title II** (state and local governments): the DOJ rule of April 2024 requires **WCAG 2.1 AA** for web content and mobile apps.
  - An interim final rule (Federal Register, April 20, 2026) extended the compliance dates by one year (reported as 2027 for larger entities and 2028 for smaller ones; confirm in the Federal Register).
  - The standard itself did not change.
- **Section 508** of the Rehabilitation Act: federal agencies and what they buy. It incorporates **WCAG 2.0 AA** (2017 refresh). Many procurement contracts ask for a VPAT/ACR (accessibility conformance report).
- **21st Century Communications and Video Accessibility Act (CVAA):** captions and audio description for certain video content.

## European Union
- **European Accessibility Act (Directive (EU) 2019/882):** applies since **June 28, 2025** to many products and services sold to consumers in the EU, including e-commerce, banking, e-books, transport and communication services.
  - Microenterprises providing services (fewer than 10 employees and annual turnover or balance sheet up to €2 million) are exempt from the service requirements.
  - Each member state has its own transposition law and penalties.
- **Web Accessibility Directive (Directive (EU) 2016/2102):** public sector websites and apps. It requires an accessibility statement and a feedback mechanism.
- **EN 301 549** (the harmonised European standard; its chapter 9 maps one-to-one to WCAG: clause 9.1.1.1 = WCAG 1.1.1, and so on):
  - **V3.2.1** is based on WCAG 2.1 A and AA and is the version cited in the Official Journal as of late 2026.
  - **V4.1.1** (published September 2026) moves the baseline to WCAG 2.2 A and AA and adds a mapping to the EAA. It gives legal presumption of conformity only once cited in the Official Journal: check before claiming it.
  - EN 301 549 goes beyond WCAG: documents, software, real-time communication, and the requirement to work with assistive technology.

## How to apply the three cases
1. **The site serves another country:** cite that country's law and standard first. Example: an EU shop must meet the EAA via EN 301 549, even if it is run from Brazil.
2. **The site serves Brazil:** cite LBI art. 63 and NBR 17225, and remember the Brazilian-specific expectations (Libras and VLibras, Portuguese plain language, NBR 17060 for apps), which foreign standards do not ask for.
3. **Always (the most protective rule wins):** laws have gaps, so apply the union of all of them and, for each point, the strictest version.
   - Examples:
     - WCAG 2.2 criteria that WCAG 2.1-based laws do not require yet (2.4.11 Focus Not Obscured, 2.5.7 Dragging, 2.5.8 Target Size, 3.3.7 Redundant Entry, 3.3.8 Accessible Authentication);
     - EN 301 549 requirements beyond WCAG;
     - Brazil's sign language expectations;
     - the accessibility statement and feedback channel required in the EU public sector, which are good practice everywhere.
   - Mark what is **legally required where the site operates** and what is **best practice that closes a gap**.

## Other jurisdictions worth knowing
- **Canada:** Accessible Canada Act (federal); Ontario AODA (WCAG 2.0 AA).
- **United Kingdom:** Equality Act 2010; Public Sector Bodies Accessibility Regulations 2018.
- **Others:** many countries reference WCAG directly. When a user names another country, research its current law before citing it.
