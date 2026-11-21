# Module 2: 6-Parameter Customization Prompt Engineering

*Source: Educraft (`Hgvmh9i3d50`, Nov 18, 2026).*

---

## 2.1 The 6-Parameter Customization Schema
Before pasting into Gemini Notebook, fill in (or intentionally leave blank where notebook autonomy is desired) these 6 bracketed parameters:

| # | Parameter | Purpose & Valid Inputs | Default / Omit Behavior |
|---|---|---|---|
| 1 | **Thematic Area / Main Topic** | Exact domain or subject focus (e.g., *Alexander the Great*, *Quantum Physics*, *Photosynthesis*, *Commercial HVAC Troubleshooting*) | Required — defines page scope from notebook sources |
| 2 | **Target Student Age / Grade Level** | Reading comprehension & complexity target (e.g., *10th graders*, *undergraduate engineers*, *commercial facilities managers*) | Adapts vocabulary, depth, and quiz difficulty |
| 3 | **Required Subtopics** | Explicit list of sub-sections to cover on the page | Omit / leave blank to let Gemini Notebook autonomously derive sections from sources |
| 4 | **Main Colors / Visual Styling** | Palette hex codes or visual theme instructions | Leave blank to apply Gemini Notebook's default style |
| 5 | **Output Language** | Any target language (scroll down to specify non-English languages) | Defaults to English if omitted |
| 6 | **Interactive UI Components & Assessment** | Explicit list of interactive modules to generate | Recommend requesting all core blocks below |

## 2.2 Required Interactive Component Checklist
Include these component directives in Parameter 6 to maximize visual utility and engagement:
- **Top Progress Bar:** Tracks learner completion down the page.
- **Timeline of Crucial Events:** Chronological or sequential interactive timeline.
- **Click-to-Reveal Flip Cards:** Active recall definition/concept cards.
- **Interactive Comparison Charts / Zoomable Maps:** Visual blocks with zoom controls and layered details.
- **Clickable Tables:** Structured comparison matrices with interactive filtering or row focus.
- **5-Question End-of-Page Assessment Quiz:** Self-grading 5-question check summarizing the core material.

## 2.3 Copy-Ready Prompt Template
*(Note: Keep source-factual accuracy verified; do not paste raw external unverified URLs as study-page truth.)*

```text
Build a comprehensive, interactive visual HTML Study Page using only the sources in this notebook.

- Thematic area / main topic: [Insert Topic]
- Target audience / grade level: [Insert Level, e.g., 10th graders or B2B technical buyers]
- Required subtopics to include: [List subtopics, or leave blank for autonomous selection]
- Main colors / visual styling: [Insert color tokens/style, or leave blank for default]
- Output language: [Insert Language, e.g., English]
- Interactive UI elements to include: top progress bar, interactive timeline of key milestones/events, click-to-reveal flip cards, interactive comparison charts or zoomable diagrams/maps, clickable structured data tables, and a 5-question end-of-page assessment quiz.
```
