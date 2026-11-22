# Module 3: Standalone `.html` Export & Deployment

*Source: Owner's Nov 2026 YouTube dossier (Educraft, logged as `Hgvmh9i3d50`, Nov 18, 2026; single-source, unverified, not live-retrieved) & cross-skill deployment standards.*

---

## 3.1 Exporting the Standalone `.html` Artifact
1. Open the generated interactive Study Page inside Gemini Notebook.
2. Click the **three-dot menu (`⋮`)** in the top-right corner of the Study Page pane (per the source walkthrough; UI menu labels may vary by account/rollout).
3. Select **`Download`** to save the generated study page as a **reported single-file `.html` export** (per the source walkthrough; verify zero external requests below before calling it self-contained or offline-safe).

## 3.2 Pre-Publish Human Verification Gate
Before uploading or sharing any downloaded Study Page:
1. **Fact-Check Against Sources:** Open the `.html` locally in a browser and verify every factual statement, date, chart number, and quiz answer against the original notebook sources (never publish unverified AI summaries).
2. **Test Interactive Controls & Accessibility:** Verify the progress bar, flip cards, zoom controls, clickable tables, and 5-question quiz work cleanly on mobile/desktop without broken assets, and test keyboard navigation, focus order, ARIA labels, and contrast (route contrast fixes to [`kirby-accessible-contrast`](../../kirby-accessible-contrast/SKILL.md)).
3. **Inspect Inline Scripts & External Calls:** Review any inline `<script>` blocks and external network requests in the downloaded `.html` before hosting on an owned, classroom, or client domain, and apply CSP/sandboxing as needed (confirm zero external requests before treating the file as offline-safe).
4. **Verify Source Rights & Original Value (Before Commercial/SEO Hosting):** When notebook inputs include third-party textbooks, articles, or YouTube transcripts, confirm reuse/licensing rights and ensure the published page delivers substantive original synthesis and utility rather than republished third-party copy.

## 3.3 Deployment & Cross-Skill Routing
- **Classroom / Internal Training Portals:** Host directly as a static `.html` route on any classroom website, LMS, or internal knowledge portal.
- **Interactive Link-Magnet & Educational Microsites:**
  - For SEO/PR deployment on an owned domain, add canonical metadata, `<title>`/`<h1>` entity alignment, and (house guidance for static educational pages) ensure key explanatory text is present in the static HTML rather than JS-injected; pair with [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 for page-level SEO/SSOT and [`kirby-off-page-seo`](../../kirby-off-page-seo/SKILL.md) Module 28 ([`module_28_proprietary_data_pr_and_interactive_calculators_ep_1207.md`](../../kirby-off-page-seo/references/module_28_proprietary_data_pr_and_interactive_calculators_ep_1207.md) — noting §28.2 recommends client-side JS specifically for interactive calculator widgets while keeping surrounding canonical/explanatory text crawlable).
  - For commercial conversion hooks, add non-pushy above-the-fold CTA framing and transparent offers via [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) ([`00_dispatcher.md`](../../kirby-text-first-cro/references/00_dispatcher.md)) without burying the interactive tool beneath narrative bloat.
  - For deploying a standalone multi-page microsite fleet, hand off to [`kirby-linkable-microsite-factory`](../../kirby-linkable-microsite-factory/SKILL.md).
