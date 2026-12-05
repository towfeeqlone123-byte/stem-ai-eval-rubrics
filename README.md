# STEM & AI Evaluation Rubrics

Reference frameworks, verification checklists, and formatting templates for auditing **STEM reasoning**, **Supervised Fine-Tuning (SFT)**, **RLHF ranking**, and **structured data quality** in Large Language Models (LLMs).

> **Note:** All examples and rubrics in this repository are generalized, synthetic, or domain-standard templates—no proprietary, client-confidential, or task-specific benchmark data is included.

---

### Core Evaluation Pillars
1. **Mathematical & Physical Rigor**
   - Verify every intermediate step rather than only the final answer.
   - Check dimensional homogeneity, unit conversions, sign conventions, and boundary/initial conditions.
   - Flag unstated assumptions, domain restrictions (e.g., division by zero, real vs. complex roots, regime validity), and algebraic slips.
2. **Chain-of-Thought (CoT) & Factuality Audits**
   - Ensure explanations follow logically without circular reasoning or unsupported leaps.
   - Separate verified domain principles from plausible-sounding hallucinations.
3. **SFT & RLHF Quality Standards**
   - **Prompts:** Clear, unambiguous problem statements with complete parameters and expected output format.
   - **Responses:** Concise, accurate, step-by-step derivations with clear final results.
   - **Rubrics & Rankings:** Explicit criteria weighting correctness, reasoning clarity, instruction following, and edge-case handling.
4. **Structured Data & Multilingual QA**
   - Validate schema/taxonomy adherence, edge-case coverage, and bilingual terminology consistency (including English and Urdu technical phrasing).

---

### Sample STEM & Engineering Verification Checklist
- [ ] All given parameters, constants, and units are explicitly recorded before calculations begin.
- [ ] Units are converted to a consistent system and verified on the final result.
- [ ] Governing equations and physical/mathematical assumptions match the problem regime.
- [ ] Edge cases, limits, or alternative solution paths are checked where applicable.
- [ ] Final answer directly addresses every part of the prompt with no contradictions in earlier steps.

---

### Planned Repository Structure
- `rubrics/` — Scoring criteria for math, physics/engineering, and multi-turn reasoning evaluations.
- `templates/` — Clean Markdown/JSON templates for SFT prompt-response pairs and error-tagging logs.
- `checklists/` — Step-by-step QA checklists for reasoning audits and structured annotation.

---

### Author
**Towfeeq Ahmad Lone** — Aerospace Engineer, Data Annotator & AI Evaluator  
[LinkedIn](https://www.linkedin.com/in/towfeeq-ahmad-lone-a8786b204/) | [GitHub Profile](https://github.com/towfeeqlone123-byte)[cite: 1, 3]# stem-ai-eval-rubrics
Structured evaluation checklists, unit-verification standards, and SFT/RLHF authoring templates for STEM and quantitative AI tasks.
