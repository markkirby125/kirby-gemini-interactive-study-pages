# Module 1: Hidden Study Page Generator Workflow

*Source: Educraft — "Gemini Notebook Can Now Build Interactive Study Pages (New Feature)" (`Hgvmh9i3d50`, Nov 18, 2026). Single-source walkthrough.*

---

## 1.1 Why Standard Notebook Buttons Miss This Capability
Standard Gemini Notebook artifact buttons surface static **Study Guides**, **Flashcards**, **Briefing Docs**, and **Infographics** — the interactive **Study Page** web generator is **not surfaced as a visible button**. It is uncovered only when Gemini Notebook detects a structured prompt to build an interactive visual study page (such as an interactive comparison chart or interactive map with zoom controls, checkboxes, and visual progress indicators).

## 1.2 Step-by-Step Discovery & Execution Sequence
1. **Open or Create Notebook:** Open any existing or new Gemini Notebook (works on **both free and paid plans**) containing your grounded source material (PDFs, articles, YouTube transcripts, textbooks, technical notes).
2. **Inject the 6-Parameter Customization Prompt:** Configure and paste the bracketed customization prompt from Module 2 (`./module_2_six_parameter_prompt_engineering.md`) specifying topic, audience level, subtopics, styling, language, and interactive UI elements.
3. **Wait for Multi-Block Compilation:** Allow a few minutes for Gemini Notebook to synthesize the source materials into structured interactive visual blocks (rather than plain markdown prose).
4. **Verify & Export:** Open the generated Study Page preview, verify interactive controls (zoom, click-to-reveal, clickable tables, 5-question quiz) and factual fidelity against your source files, then export via Module 3 (`./module_3_standalone_html_export_and_deployment.md`).
