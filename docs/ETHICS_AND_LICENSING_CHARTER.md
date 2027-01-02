# RatavIA Ethics, IP Separation, Licensing & Social-Impact Sustainability Charter

## 1. Personal IP Boundary & Controlled Cross-Agent Integration
- **Ownership Separation**: RatavIA (`Acidcow/RatavIA`) is a standalone personal accessibility IP repository. When integrating RatavIA components into external or corporate platforms (built with separate AI/agent subscriptions), **zero proprietary corporate code enters RatavIA**, and RatavIA interacts strictly via versioned public interfaces (`<ratavia-avatar>` Web Component, signed plugin bundles, JSON HTTP endpoints, and `RATAVIA_ALLOWED_ORIGINS`).
- **Contract-First Interface**: External platforms invoke RatavIA capabilities cleanly over isolated APIs without mixing commit history, internal credentials, or corporate IP.

---

## 2. Ethical Review ("Question Diction & Intent for Good")
Every prospective commercial client feature, diction override, sponsored avatar asset, or auto-remediation must pass 4 checks:
1. **Accessibility Benefit**: Does this expand clarity, dignity, independence, or access for Deaf, hard-of-hearing, blind, speech/motility-impaired users, or children?
2. **Diction Integrity Check**: If a client requests custom vocabulary, diction, or sign prioritization that could deceive, manipulate, exclude, or demean vulnerable users, **reject the harmful framing and propose an ethical alternative** (neutral accessibility phrasing + transparent UI).
3. **Child & Vulnerable-User Safety**: Zero predatory tracking, zero coercive monetization/dark patterns, zero unscreened feedback payloads.
4. **Sponsor Guardrails**: Any curated wardrobe/accessories, prioritized accessible resource links, or enterprise themes must be clearly labeled, non-intrusive to assistive clarity (never obstructing hands, face, or Braille output), and age-safe.

---

## 3. Dual-Track Licensing & Expiry Enforcement
Implemented across [`crates/ratavia-core/src/licensing.rs`](../crates/ratavia-core/src/licensing.rs) (native Rust / WASM verification) and [`web/src/license_token.js`](../web/src/license_token.js):
- **Community & Underserved Accessibility Tier (`community_sponsored`)**: Always **$0 / free** (or nominal cost recovery) for individuals with disabilities, families, public schools, and nonprofits — automatically renewing with each upgrade release (`v1.x` upgrades roll forward fresh signed validity windows).
- **Commercial / OEM / Bespoke Enterprise Tiers (`commercial_pro`, `bespoke_enterprise`, `personal_pro`)**:
  - Issued as cryptographically signed build-bound tokens (`version`, `tier`, `build_id`, `issued_at_unix`, `expires_at_unix`, `features[]`, HMAC signature).
  - Hard expiry cutoff (`Expired` -> features gate cleanly) unless renewed/upgraded.
  - **Realistic Enforcement Boundary**: Pure client-side JS can always be inspected in a browser; high-assurance enforcement lives inside **compiled Rust/WASM (`ratavia-core`)**, encrypted commercial asset packs, and authenticated server-side bespoke plugins.

---

## 4. Low-Overhead Commercial Sustainability Model *(For Funding Accessibility R&D)*
To maximize direct funding into assistive devices, sign-language datasets, and free end-user sponsorship with minimal administrative overhead *(disclaimer: validate final entity & tax setup with qualified counsel in your jurisdiction)*:
1. **Open-Core + Enterprise Commercial Dual-License**: Keep individual assistive features free while licensing **Enterprise White-Label Seats, Per-Seat OEM Support, Corporate Meeting Accessibility Packs, & Bespoke Plug-ins** (banks, universities, telehealth, call centers).
2. **Opt-In Ethical Sponsored Avatar Customization**: Optional branded clothing, virtual interpreter backdrops, and curated non-intrusive assistive tool recommendations cleanly separated from essential interpretation.
3. **Lean Merchant-of-Record Distribution**: Use automated Merchant-of-Record platforms (for SaaS/plugin seat keys, VAT/GST sales-tax handling across countries without manual global filings) or direct B2B invoicing + transparent Impact Sponsorship allocation toward open assistive hardware (like DIY ESP32 Braille & free community builds).
