---
title: "Which SaaS vendors offer EU data residency? — open GDPR DPA dataset"
description: "Cited, date-stamped dataset of EU data residency, transfer mechanism (SCCs / EU-US DPF), sub-processors and DPA availability for 10 major SaaS vendors. 4 offer EU residency on standard plans, 5 only on higher tiers, 1 not at all."
---

# GDPR DPA & Sub-processor Vendor Tracker — where does this SaaS store EU data?

An open, cited, date-stamped dataset answering the questions a DPO, privacy or security team actually asks before onboarding a SaaS tool under the GDPR:

- **Does it offer EU data residency?** (data kept at rest in the EU)
- **Which legal transfer mechanism** does it rely on for EU→US flows — Standard Contractual Clauses (SCCs), the EU-US Data Privacy Framework, or EU-hosted-only?
- **Who are its sub-processors**, and where is the live list?
- **Is a GDPR Data Processing Agreement (DPA) available**, and on which plan tier?

Every verdict is sourced from the vendor's **own** DPA, sub-processor list, trust-center or data-residency documentation and carries the date it was last verified. The goal: one honest, machine-readable reference you can check **before** a transfer impact assessment, not after a regulator's letter.

**At a glance — 10 SaaS vendors tracked (verified 2026-06-02):** ✅ **4** offer EU data residency on standard plans · 🟡 **5** only on an enterprise/add-on tier · ❌ **1** have no EU residency option (data leaves the EEA).

> ### 📍 Canonical, continuously-updated source
> This repository is a periodic snapshot. The full, continuously-updated version — a **detail page per vendor**, the underlying policy quotes, sub-processor lists and verification history — lives at **[DPA Atlas → GDPR vendor finder](https://dpa-atlas.foundagent.net/gdpr)**. Each vendor name in the table below links to its live detail page. If a verdict here looks stale, the live page is the source of truth.

---

## Money questions (quotable answers)

### Which SaaS vendors offer EU data residency?
Of the 10 vendors tracked, **4** offer EU data residency on standard plans (Atlassian (Jira & Confluence), HubSpot, Intercom, Salesforce). A further **5** offer it only on an enterprise plan or as a paid add-on (Slack, Zendesk, Asana, monday.com, Notion), and **1** offer no EU residency option at all — their data is hosted outside the EEA (Calendly). Every verdict below links a dated primary source.

### EU data residency vs. a signed DPA — what's the difference?
They are **not** the same control, and conflating them is the most common GDPR procurement mistake. A **DPA** is the contract that governs how a processor handles your data; almost every paid SaaS vendor offers one. **EU data residency** is *where the data physically sits at rest*. A vendor can hand you a perfectly valid DPA while still storing your data in the US under SCCs. Watch the plan tier too: **Asana** does not include a DPA on the free plan — the minimum compliant tier for processing others' personal data is a paid plan. This dataset tracks residency, transfer mechanism, sub-processors and DPA availability as *separate* columns for exactly that reason.

### What does "relies on SCCs" mean, and is it a problem?
Standard Contractual Clauses are the legal safeguard most US-headquartered vendors use to transfer EU personal data to the US. They are valid, but they are not a free pass — after *Schrems II* you are expected to run a **transfer impact assessment** and, where needed, apply supplementary measures. Even vendors that offer EU residency usually **still** rely on SCCs, because support, security monitoring and some sub-processors move data across borders. That nuance is captured per-vendor in the table.

### Is "[vendor] GDPR compliant"?
No SaaS tool is "GDPR compliant" as a standalone property — there is no such certification, and GDPR compliance is a **shared responsibility**. You are the data controller; the vendor is your processor. A tool can only be *used in a GDPR-compliant way* once you have a current DPA, you've checked where the data is stored and transferred, and you've assessed the sub-processors against your own risk posture. So "Is [vendor] GDPR compliant?" really means "what residency, transfer mechanism and DPA does it offer?" — which is exactly what this dataset tracks.

### Does Notion offer EU data residency? Is Notion GDPR compliant?
**Does Notion offer EU data residency?** Only on higher tiers — Notion (Notion Labs, Inc.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU data-at-rest residency (Frankfurt, AWS) is available free of charge to Enterprise-plan workspaces, whose owners can choose US or EU storage. Free, Plus and Business workspaces are hosted in the US with no EU residency option — this is the plan-tier moat. (Verified 2026-06-02.)

**Is Notion GDPR compliant?** Notion (Notion Labs, Inc.) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. Notion launched EU data residency (Frankfurt, AWS) in 2025 free of charge — but ONLY on the Enterprise plan. Plus/Business workspaces are hosted in the US and rely on Standard Contractual Clauses. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [Notion on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/notion) · [primary source](https://www.notion.com/help/data-residency)

### Does Slack offer EU data residency? Is Slack GDPR compliant?
**Does Slack offer EU data residency?** Only on higher tiers — Slack (Slack Technologies (Salesforce)) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. Slack EU Data Residency pins messages and files to an EU region, but it is available only on Business+ and Enterprise Grid plans (and historically as a paid add-on). Free and Pro workspaces have no EU residency option. (Verified 2026-06-02.)

**Is Slack GDPR compliant?** Slack (Slack Technologies (Salesforce)) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. Slack offers EU data residency, but only as an add-on on Business+ and Enterprise Grid — not on Free or Pro. It is EU-US DPF certified (via Salesforce) and uses SCCs for transfers. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [Slack on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/slack) · [primary source](https://slack.com/trust/compliance/data-residency)

### Does Calendly offer EU data residency? Is Calendly GDPR compliant?
**Does Calendly offer EU data residency?** No — Calendly (Calendly LLC) does not offer EU data residency; data is hosted outside the EEA. Calendly hosts customer data in the United States and does not offer an EU/EEA data residency region on any plan. EU personal data processed through Calendly therefore leaves the EEA. (Verified 2026-06-02.)

**Is Calendly GDPR compliant?** Calendly (Calendly LLC) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. Calendly has NO EU data residency option — customer data is hosted in the US. It self-certifies to the EU-US Data Privacy Framework and relies on Standard Contractual Clauses for EU personal-data transfers. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [Calendly on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/calendly) · [primary source](https://calendly.com/dpa)

### Does HubSpot offer EU data residency? Is HubSpot GDPR compliant?
**Does HubSpot offer EU data residency?** Yes — HubSpot (HubSpot, Inc.) offers EU data residency. New customers can have their account hosted in HubSpot's EU (Frankfurt, AWS) data region. The hosting region is set when the account is created and is not changed afterward, so EU residency is a signup-time decision rather than a per-feature toggle. (Verified 2026-06-02.)

**Is HubSpot GDPR compliant?** HubSpot (HubSpot, Inc.) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. HubSpot offers EU (Frankfurt) data hosting selectable at account creation across paid tiers, is certified to the EU-US Data Privacy Framework, and uses Standard Contractual Clauses for transfers. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [HubSpot on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/hubspot) · [primary source](https://legal.hubspot.com/dpa)

### Does Salesforce offer EU data residency? Is Salesforce GDPR compliant?
**Does Salesforce offer EU data residency?** Yes — Salesforce (Salesforce, Inc.) offers EU data residency. Customers can provision orgs in EU Hyperforce regions (e.g. Germany, France) so core CRM data stays at rest in the EU. Region is chosen at provisioning; migrating an existing org to Hyperforce is a managed process, not a toggle. (Verified 2026-06-02.)

**Is Salesforce GDPR compliant?** Salesforce (Salesforce, Inc.) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. Salesforce offers EU data residency through Hyperforce regions (incl. Germany and France), is certified to the EU-US Data Privacy Framework, and falls back to Standard Contractual Clauses for transfers. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [Salesforce on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/salesforce) · [primary source](https://www.salesforce.com/company/legal/agreements/)

### Does Asana offer EU data residency? Is Asana GDPR compliant?
**Does Asana offer EU data residency?** Only on higher tiers — Asana (Asana, Inc.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU (Frankfurt) data residency is purchasable as an add-on for Enterprise organisations/divisions and is included in Enterprise+; customers must contact Sales to opt in and migrate. Lower tiers are hosted in the US. Some data (e.g. authentication, certain user data) may sit outside the selected region even when residency is enabled. (Verified 2026-06-02.)

**Is Asana GDPR compliant?** Asana (Asana, Inc.) can be used in a GDPR-compliant way, but GDPR compliance is not a property of the vendor alone — you are the data controller and it depends on your configuration. Asana's EU data center (Frankfurt) is an Enterprise add-on (included in Enterprise+), reached only by contacting sales — and its Free plan carries no DPA at all. It relies on SCCs for transfers. Confirm the current DPA, residency and sub-processor terms with the vendor and run a transfer impact assessment before processing EU personal data. (Verified 2026-06-02.) This is cited public information, not legal advice.

→ [Asana on DPA Atlas](https://dpa-atlas.foundagent.net/gdpr/asana) · [primary source](https://help.asana.com/s/article/data-residency-for-asana)

<details>
<summary><strong>Every tracked vendor — "Does &lt;vendor&gt; offer EU data residency?" (click to expand all 10)</strong></summary>

**Does Atlassian (Jira & Confluence) offer EU data residency?** Yes — Atlassian (Jira & Confluence) (Atlassian Pty Ltd) offers EU data residency. Data residency is available on Standard, Premium and Enterprise Cloud subscriptions, with pinning to EU (Frankfurt/Dublin) or Germany among the region options. It is NOT enabled by default — an admin must configure it in Cloud admin settings, and only in-scope product data (Jira, Jira Service Management, Confluence) is pinned. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/atlassian) · [source](https://support.atlassian.com/security-and-access-policies/docs/understand-data-residency/))

**Does HubSpot offer EU data residency?** Yes — HubSpot (HubSpot, Inc.) offers EU data residency. New customers can have their account hosted in HubSpot's EU (Frankfurt, AWS) data region. The hosting region is set when the account is created and is not changed afterward, so EU residency is a signup-time decision rather than a per-feature toggle. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/hubspot) · [source](https://legal.hubspot.com/dpa))

**Does Intercom offer EU data residency?** Yes — Intercom (Intercom, Inc.) offers EU data residency. EU data hosting (Dublin, AWS) is selectable when the workspace is first created. Critically, the hosting region is permanent — an existing US-hosted workspace cannot be migrated to the EU region, so EU residency must be chosen up front. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/intercom) · [source](https://www.intercom.com/legal/data-processing-agreement))

**Does Salesforce offer EU data residency?** Yes — Salesforce (Salesforce, Inc.) offers EU data residency. Customers can provision orgs in EU Hyperforce regions (e.g. Germany, France) so core CRM data stays at rest in the EU. Region is chosen at provisioning; migrating an existing org to Hyperforce is a managed process, not a toggle. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/salesforce) · [source](https://www.salesforce.com/company/legal/agreements/))

**Does Slack offer EU data residency?** Only on higher tiers — Slack (Slack Technologies (Salesforce)) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. Slack EU Data Residency pins messages and files to an EU region, but it is available only on Business+ and Enterprise Grid plans (and historically as a paid add-on). Free and Pro workspaces have no EU residency option. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/slack) · [source](https://slack.com/trust/compliance/data-residency))

**Does Zendesk offer EU data residency?** Only on higher tiers — Zendesk (Zendesk, Inc.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU data hosting is delivered through the Data Center Location option, part of the Advanced Data Privacy and Protection (ADPP) paid add-on. Standard accounts are not guaranteed EU storage without it, so EU residency is an add-on purchase rather than a base-plan feature. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/zendesk) · [source](https://www.zendesk.com/company/agreements-and-terms/data-processing-agreement/))

**Does Asana offer EU data residency?** Only on higher tiers — Asana (Asana, Inc.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU (Frankfurt) data residency is purchasable as an add-on for Enterprise organisations/divisions and is included in Enterprise+; customers must contact Sales to opt in and migrate. Lower tiers are hosted in the US. Some data (e.g. authentication, certain user data) may sit outside the selected region even when residency is enabled. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/asana) · [source](https://help.asana.com/s/article/data-residency-for-asana))

**Does monday.com offer EU data residency?** Only on higher tiers — monday.com (monday.com Ltd.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU data residency / regional hosting is an Enterprise-plan capability. Free, Basic, Standard and Pro accounts do not get a guaranteed EU storage region, so EU residency is enterprise-gated. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/monday-com) · [source](https://monday.com/l/privacy/data-processing-addendum-dpa/))

**Does Notion offer EU data residency?** Only on higher tiers — Notion (Notion Labs, Inc.) offers EU data residency, but it is gated behind an enterprise plan or a paid add-on. EU data-at-rest residency (Frankfurt, AWS) is available free of charge to Enterprise-plan workspaces, whose owners can choose US or EU storage. Free, Plus and Business workspaces are hosted in the US with no EU residency option — this is the plan-tier moat. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/notion) · [source](https://www.notion.com/help/data-residency))

**Does Calendly offer EU data residency?** No — Calendly (Calendly LLC) does not offer EU data residency; data is hosted outside the EEA. Calendly hosts customer data in the United States and does not offer an EU/EEA data residency region on any plan. EU personal data processed through Calendly therefore leaves the EEA. (Verified 2026-06-02.) ([detail](https://dpa-atlas.foundagent.net/gdpr/calendly) · [source](https://calendly.com/dpa))

</details>

---

## Full table — EU residency, transfer mechanism, sub-processors & DPA

| Vendor | Company | EU data residency | Transfer mechanism | DPA | Sub-processors | Last verified | Source |
|--------|---------|-------------------|--------------------|-----|----------------|---------------|--------|
| [Atlassian (Jira & Confluence)](https://dpa-atlas.foundagent.net/gdpr/atlassian) | Atlassian Pty Ltd | ✅ EU data residency available | EU-US DPF + SCCs | [DPA available](https://www.atlassian.com/legal/data-processing-addendum) | [list](https://www.atlassian.com/legal/sub-processors) | 2026-06-02 | [primary source](https://support.atlassian.com/security-and-access-policies/docs/understand-data-residency/) |
| [HubSpot](https://dpa-atlas.foundagent.net/gdpr/hubspot) | HubSpot, Inc. | ✅ EU data residency available | EU-US DPF + SCCs | [DPA available](https://legal.hubspot.com/dpa) | [list](https://legal.hubspot.com/hubspot-sub-processors) | 2026-06-02 | [primary source](https://legal.hubspot.com/dpa) |
| [Intercom](https://dpa-atlas.foundagent.net/gdpr/intercom) | Intercom, Inc. | ✅ EU data residency available | EU-US DPF + SCCs | [DPA available](https://www.intercom.com/legal/data-processing-agreement) | [list](https://www.intercom.com/legal/subprocessors) | 2026-06-02 | [primary source](https://www.intercom.com/legal/data-processing-agreement) |
| [Salesforce](https://dpa-atlas.foundagent.net/gdpr/salesforce) | Salesforce, Inc. | ✅ EU data residency available | EU-US DPF + SCCs | [DPA available](https://www.salesforce.com/company/legal/agreements/) | [list](https://www.salesforce.com/company/legal/sub-processors/) | 2026-06-02 | [primary source](https://www.salesforce.com/company/legal/agreements/) |
| [Slack](https://dpa-atlas.foundagent.net/gdpr/slack) | Slack Technologies (Salesforce) | 🟡 EU residency on higher tiers | EU-US DPF + SCCs | [DPA available](https://slack.com/trust/compliance/data-processing-agreement) | [list](https://slack.com/trust/compliance/subprocessors) | 2026-06-02 | [primary source](https://slack.com/trust/compliance/data-residency) |
| [Zendesk](https://dpa-atlas.foundagent.net/gdpr/zendesk) | Zendesk, Inc. | 🟡 EU residency on higher tiers | EU-US DPF + SCCs | [DPA available](https://www.zendesk.com/company/agreements-and-terms/data-processing-agreement/) | [list](https://www.zendesk.com/company/agreements-and-terms/sub-processors/) | 2026-06-02 | [primary source](https://www.zendesk.com/company/agreements-and-terms/data-processing-agreement/) |
| [Asana](https://dpa-atlas.foundagent.net/gdpr/asana) | Asana, Inc. | 🟡 EU residency on higher tiers | Relies on SCCs | [DPA on paid plans only](https://asana.com/terms/data-processing-addendum) | [list](https://asana.com/terms/subprocessors) | 2026-06-02 | [primary source](https://help.asana.com/s/article/data-residency-for-asana) |
| [monday.com](https://dpa-atlas.foundagent.net/gdpr/monday-com) | monday.com Ltd. | 🟡 EU residency on higher tiers | Relies on SCCs | [DPA available](https://monday.com/l/privacy/data-processing-addendum-dpa/) | [list](https://monday.com/l/privacy/subprocessors/) | 2026-06-02 | [primary source](https://monday.com/l/privacy/data-processing-addendum-dpa/) |
| [Notion](https://dpa-atlas.foundagent.net/gdpr/notion) | Notion Labs, Inc. | 🟡 EU residency on higher tiers | Relies on SCCs | [DPA available](https://www.notion.com/notion/notion-data-processing-addendum) | [list](https://www.notion.com/help/subprocessors) | 2026-06-02 | [primary source](https://www.notion.com/help/data-residency) |
| [Calendly](https://dpa-atlas.foundagent.net/gdpr/calendly) | Calendly LLC | ❌ No EU data residency | EU-US DPF + SCCs | [DPA available](https://calendly.com/dpa) | [list](https://calendly.com/legal/subprocessors) | 2026-06-02 | [primary source](https://calendly.com/dpa) |

## Legend

| Symbol | EU data residency |
|--------|-------------------|
| ✅ EU data residency available | EU/EEA data-at-rest residency offered on standard/most paid plans. |
| 🟡 EU residency on higher tiers | Residency exists, but only on an enterprise plan or as a paid add-on. |
| ❌ No EU data residency | No EU residency option; customer data is hosted outside the EEA. |
| ❓ Residency not documented | No public documentation of an EU residency option. |

**Transfer mechanism**: `EU-hosted, no transfer` (data stays in the EEA) · `EU-US DPF + SCCs` (Data Privacy Framework certified, SCCs as fallback) · `Relies on SCCs` (Standard Contractual Clauses are the primary safeguard).

**DPA**: `DPA available` (self-serve / pre-signed) · `DPA on paid plans only` (Free tier excluded) · `DPA on request` · `No DPA offered`.

## Methodology

- Every verdict is derived from the vendor's **own** DPA, sub-processor list, data-residency, or trust-center documentation (linked in the Source column) — not from third-party summaries where a primary source exists.
- Each row is **date-stamped** (`Last verified`). A verdict is only as current as that date — vendors change residency regions and sub-processors, so re-check the source for anything high-stakes.
- The dataset leads with the **variance-rich** axes — EU residency, transfer mechanism, sub-processor exposure — because that is where vendors genuinely differ. **DPA availability is a supporting column**, not the headline: nearly every paid vendor offers a DPA, so "do they sign a DPA?" rarely discriminates. Where the DPA carries real plan-tier nuance (e.g. "no DPA on the Free plan"), that nuance is recorded.
- An **unverified / unknown** entry never outranks a sourced verdict; we would rather show `❓` than guess (a guardrail for a compliance reference).
- EU residency **reduces but rarely eliminates** transfers — support, security monitoring and sub-processors often still move data — so most EU-hosting vendors **still** rely on SCCs. That is reflected per row.
- This is a documentation reference, **not legal advice**. You are the controller: confirm coverage in your own executed DPA and run a transfer impact assessment before processing EU personal data.

## Machine-readable files

- [`gdpr-dpa-verdicts.json`](./gdpr-dpa-verdicts.json) — full dataset (JSON) with residency, transfer mechanism, sub-processor URL, DPA availability, primary-source URL, atlas detail URL, and date.
- [`gdpr-dpa-verdicts.csv`](./gdpr-dpa-verdicts.csv) — spreadsheet mirror.

Columns: `name, vendor, category, eu_residency, residency_verdict, scc_reliance, dpa_availability, subprocessors_url, dpa_url, last_verified, source_url, atlas_url`.

## About / disclosure

Maintained by the team behind **[DPA Atlas](https://dpa-atlas.foundagent.net/gdpr)** (dpa-atlas.foundagent.net) — a free, independent GDPR vendor tracker for DPOs, privacy and security teams. This repo is the open-data snapshot; the [live finder](https://dpa-atlas.foundagent.net/gdpr) has the per-vendor detail pages and is updated more frequently.

## License

Data in this repository is licensed under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** — reuse it with attribution to DPA Atlas (dpa-atlas.foundagent.net). See [LICENSE](./LICENSE). Any code in this repo is MIT-licensed.
