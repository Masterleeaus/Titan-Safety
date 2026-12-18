# Titan Safety — Cleaning Chemical & Surface Safety Reference

**Status:** optional planned product · Suite release 5 · Post-MVP P2 · Cleaning only. No publication of safety content until qualified human review.

A standalone WordPress reference tool for looking up approved cleaning methods, surface compatibility, manufacturer safety data sheets (SDS), precautions and escalation information. The tool supports informed staff decisions; it does not certify chemical safety, worker competency or compliance.


## Titan Zero WordPress plugin suite

**Five independent plugins, one business operating system.** See the [canonical suite specification](https://github.com/Masterleeaus/Titan-Zero/blob/main/docs/WORDPRESS_PLUGIN_SUITE.md) and [suite roadmap #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121).

| Proposed release | Product / repository | Local purpose | Optional hosted workflow |
| --- | --- | --- | --- |
| 1 | [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) | Booking, enquiries, customers, reminders | Enquiry/booking to payment |
| 2 | [Titan Quotes](https://github.com/Masterleeaus/Titan-Quotes) | Cleaning cost calculator, estimate requests | Estimate to three-tier quote |
| 3 | [Titan Checklists](https://github.com/Masterleeaus/Titan-Checklists) | Cleaning checklists, inspections, evidence | Completion to QA/invoice draft |
| 4 | [Titan Money](https://github.com/Masterleeaus/Titan-Money) | Manual invoices and payment tracking | Completion to collected payment |
| 5 | [Titan Safety](https://github.com/Masterleeaus/Titan-Safety) | Reviewed methods, surfaces and SDS reference | Cited knowledge; method planning subject to approval |

All five work independently and permanently locally; no mandatory sibling or Titan account. Optional hosted workflows use one verified site/company binding, bundled versioned connector, native subscription, AI budget, trial ledger and canonical record writers. Scheduling provides direct paid access to native quotes, invoices and payments without installing siblings. Existing Assistant and Team pricing and approval rules remain unchanged. No local trialware, duplicate ledger, AI/RAG/workforce, or sixth required connector. The first plugin and core MVP remain independent release priorities; Safety remains conditional on owner and qualified content approval. See [trial #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113) and [connector #597](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/issues/597).

## Intended local features

- Searchable approved reference entries by product, surface/material, task, method and relevant hazard.
- Manufacturer SDS links and revision, jurisdiction, source, product identity, reviewer, effective date and review/expiry state.
- Reviewed compatibility guidance, required precautions and escalation to a supervisor or current manufacturer guidance when uncertain.
- Printable staff reference cards and explicit unknown, outdated, restricted or withdrawn status.
- Local search and curated updates without requiring AI or a cloud account.

## Optional Titan Zero connection

Scoped access to approved cleaning knowledge and contextual Assistant support, with citations and uncertainty escalation. No independent RAG system, autonomous chemical advice or automatic staff qualification. No additional paid plan is assumed.

## Safety and scope

Never invent SDS documents, chemical combinations, dilutions or surface compatibility; do not infer that an undocumented product is safe. Unreviewed, stale or conflicting content is excluded from operational recommendations. Verify rights and qualified review before publishing. No medical/emergency advice, site-specific clearance, legal compliance certification or non-cleaning content. Safety information and current manufacturer instructions take precedence over convenience.

Roadmap owner: [Titan Zero #1124](https://github.com/Masterleeaus/Titan-Zero/issues/1124). Dependencies: approved Skilled cleaning sources #185/#365 and Titan Zero #631/#1118. Repository setup is authorized; product implementation/publication still depends on explicit scope confirmation, content review, demand and earlier plugin outcomes.

## Platform boundaries

- Free local features work indefinitely without an account, internet connection, licence server, another plugin, AI provider or paid subscription.
- Optional Titan Zero hosted services require explicit informed opt-in and scoped site/company authorization. The shared connector is a bundled GPL-compatible library, not a mandatory sibling plugin. No tracking, automatic installations, remote executable code, public branding links without consent, or local trialware.
- One native Titan Zero identity, subscription, AI budget, trial-run ledger and canonical business record authority. Use internal versioned contracts; public developer API commercialisation is last priority.
- Hosted trials are draft-only and subject to approved funding, run caps, consent and human review. No automatic sending, booking, invoice issuance, payment or autonomy grants. Free local functionality remains unaffected after expiry. Assistant and Team retain their existing commercial and authority rules; single-workflow pricing is not approved.
- Cleaning verticals only; use approved, licensed cleaning knowledge. Do not import unrelated Skilled verticals or duplicate native finance, scheduling, RAG or workforce engines.

## Development and release

This repository is a development project; no installable release or WordPress.org approval is claimed yet. Inspect and reuse compatible existing source with provenance and licence review before building. Use isolated development/test installations, independent review, exact-head CI and a reproducible ZIP. Implement WordPress capability checks, nonces, validation/sanitization, output escaping, prepared SQL, secure media access, accessible UI, privacy export/erasure and explicit uninstall behavior. Test clean/upgrade/uninstall, network-denied standalone use, coexistence and supported WordPress/PHP versions. Document actual compatibility and external service terms before release. GPL-compatible code and dependency assets are required; confirm licence provenance before import.

Directory review is sequential, with the existing bookings/enquiries plugin first. Do not submit incomplete or near-duplicate packages. Review [Plugin Guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) and [Developer FAQ](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/).

Work through GitHub issues and the shared Titan Zero project coordination workflow; preserve existing active claims, use independent PR review and do not publish private workspace links or credentials.

## Related projects

- [Titan Zero](https://github.com/Masterleeaus/Titan-Zero) — native business and intelligence authority
- [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) — first Free plugin
- [Shared plugin suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121)
- [Hosted trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120)
- [Cleaning knowledge #1118](https://github.com/Masterleeaus/Titan-Zero/issues/1118)
- [Skilled](https://github.com/Masterleeaus/Skilled) — approved cleaning knowledge donor

Product site: https://titanzero.io · Connected application: https://titanzero.pro

## Product specification and delivery map

Directory-facing title: Titan Safety — Cleaning Methods & Surface Safety Guide. Proposed tags: cleaning methods, cleaning guide, surface care, cleaning safety, cleaning. Suite release 5 follows Titan Money; planning is authorized, content publication and implementation retain existing qualified-review, demand and owner approval gates.

- S01 source audit: identify exact products/manufacturer/SDS jurisdiction, review and licensing, no unverified chemical or safety advice.
- S02 foundation: local versioned reference records and roles, no cloud dependency or automatic external fetch; draft/review/published/withdrawn lifecycle.
- S03 reference: search by material/surface, product, method, task and hazard; display manufacturer SDS reference, revision, review/expiry and known/unknown status; printable cards; never infer compatibility, invent mixtures/dilutions or present missing evidence as safe.
- S04 governance: approved data-only updates, integrity checking, correction/withdrawal, history, reviewer accountability and review dates; exclude stale/conflicting records from operational guidance.
- S05 hosted connection: explicitly consented native cited cleaning knowledge Assistant, proposed job method-planning draft only after separate approval, with source citations, uncertainty, SDS/supervisor escalation; no clearance, diagnosis or independent RAG.
- S06 release: qualified human safety content signoff, rights, accessible reference, privacy, no-network and coexistence testing.

Native references: [approved knowledge #631](https://github.com/Masterleeaus/Titan-Zero/issues/631), [Service DNA #1118](https://github.com/Masterleeaus/Titan-Zero/issues/1118), [Skilled donor](https://github.com/Masterleeaus/Skilled), [suite #1124](https://github.com/Masterleeaus/Titan-Zero/issues/1124). No actual safety content is approved by this planning document.

## Five-plugin acquisition contract — 19 December 2026

The suite is Scheduling & Enquiries Manager → Titan Quotes → Titan Checklists → Titan Money → Titan Safety (proposed sequential release order). Each plugin is independently useful and permanently free locally. Scheduling remains the primary release; any customer can upgrade there to the full native Titan Zero plan without installing siblings. No fifth subscription, local trialware, mandatory account, tracking, remote licence or public API dependency.

Use the existing Scheduling [pairing contract](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/CENTRAL-COMPANY-PAIRING.md) and [signed entitlements](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/AI-SERVICES-ENTITLEMENT-AND-DOWNGRADE.md) as the SDK baseline. Proposed shared `titanzero_site_connection` metadata, separate protected credentials, versioned namespaced bundled SDK, migration from verified legacy pairing without forced re-pair, explicit plugin-specific consent and scopes, one canonical company/site identity, one subscription and company-wide trial/budget ledger. No duplicate cron, sync or record writers; uninstall one plugin without disconnecting siblings. Local standalone functions continue after expiry, outage or disconnect; never silently duplicate an uncertain remote write. Native Titan Zero owns connected business records, AI and financial effects. Existing Assistant A$79 BYOK/A$99 managed and Team A$199 BYOK/A$249 managed; both funding modes require an owner-configured monthly company AI budget and per-request domain/field limits; managed additionally requires an approved internal cost ceiling. No fixed included provider-cost allowance is approved. Communications are customer-funded. No new workflow pricing authorized.

Trial design: opt-in genuine hosted service, proposed 10 successful usable drafts per approved workflow after funding and review, atomic reservation, bounded retries, actual provider-cost accounting, no quota reset across sites/plugins for same business, human review/export only; no trial send, issue, booking, payment or autonomy. ROI receipts report actual delivered drafts, separately measured/estimated time savings, potential vs accepted vs collected amounts, no invented ROI. Local feature availability never changes. See [suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121), [trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113), [billing #707](https://github.com/Masterleeaus/Titan-Zero/issues/707) and [admission #1089](https://github.com/Masterleeaus/Titan-Zero/issues/1089).

Track source provenance, test evidence and PRs per issue. Use the Universal Workspace project coordination process (do not publish private URLs). Verify local network-denied, coexistence, uninstall, signed authorization, tenant isolation, privacy, accessibility and WordPress Plugin Check. Sequential submission only after earlier release, owner approval and actual review; no approval implied.
