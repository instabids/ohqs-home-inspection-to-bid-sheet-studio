# OHQS Home Inspection Finding-to-Contractor Bid-Sheet Converter Studio

**Live Static Utility:** [instabids.github.io/ohqs-home-inspection-to-bid-sheet-studio](https://instabids.github.io/ohqs-home-inspection-to-bid-sheet-studio/)

Zero-dependency, zero-cookie, zero-fetch client-side **Home Inspection Finding-to-Contractor Bid-Sheet Converter Studio** built on the physical-safety-hardened **Open Home Quote Standard (OHQS `v1.16.0`)** — mapping buyer, seller, and real estate inspection findings directly into **91 published residential trade packs** (`89` live 5-module packs) and **77 published flagship municipal permit overlays across 45 U.S. states + Washington, D.C. (`63` cities)**.

## What It Does

- **Inspection Defect-to-Trade Mapping Across 8 Core Systems + All 91 OHQS Trades:** Convert home inspection callouts across **Roof**, **Electrical**, **HVAC**, **Plumbing**, **Foundation**, **Siding / Windows**, **Drainage / Waterproofing**, and **Insulation / Attic** (or any of all 91 OHQS `v1.16.0` trade packs) into structured physical scope items.
- **Automatic Trade-Grouped Anonymous Three-Bid RFP Packets (`Bidder A`, `Bidder B`, `Bidder C`):** Groups logged findings by trade, merges each trade's bundled OHQS `v1.16.0` baseline scope items, standard exclusions, and physical-safety-hardened photo prompts, and builds ready-to-share blank contractor bid sheets.
- **Local Municipal `.gov` Permit-Rule Callout:** Attaches matched building department rules, verbatim public-record quotes, SHA-256 capture digests, official source links, and verbatim informational disclaimers across all 77 published overlays.
- **Offline Exports:** Print / Save PDF (`@media print`), Download Trade-Grouped RFP Markdown (`.md`), Download Findings & Trade Map CSV (`.csv`), and Download Structured JSON (`.json`).

## Strict Product, Safety & Privacy Boundaries

- **Physical safety first:** Follows OHQS `STANDARD.md §3.5` photo-safety rules — keep electrical panel doors closed, never remove covers, and stay out of standing water near outlets or appliances.
- **Zero invented prices or repair cost estimates:** Generates physical scope sheets and blank three-bid RFP templates only. Contractors provide their own pricing directly in writing.
- **Zero telemetry, zero cookies, zero browser storage, zero runtime fetches:** Runs 100% locally in your browser using bundled OHQS `v1.16.0` data (`site/inspection-data.js`) with DOM-safe `createElement` / `textContent` rendering (zero `innerHTML`).

## Canonical Resources on `instabids.ai`

- [Contractor Bid-Sheet Builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder)
- [Contractor Written Scope & Change-Order Builder](https://instabids.ai/us/tools/contractor-written-scope-and-change-order-builder)
- [U.S. Building Permits Reference Hub](https://instabids.ai/us/building-permits)
- [OHQS Coverage Matrix](https://instabids.ai/us/scope-checklists/coverage)

## Local Refresh & Validation

```bash
python3 scripts/sync_inspection_data.py
python3 tests/validate_inspection_studio.py
```

## License

- Software, HTML, CSS, JavaScript, and tooling: [MIT License](LICENSE) — © InstaBids Labs, Inc.
- Bundled OHQS `v1.16.0` trade scope packs & municipal permit overlays: **CC BY 4.0** — see [DATA-LICENSE.md](DATA-LICENSE.md).
