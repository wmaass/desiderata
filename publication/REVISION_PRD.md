# PAPER REVISION PRD
## Desiderata Alignment Method — Revision Roadmap for MISQ / ISR Submission

**Target Venue:** MIS Quarterly (MISQ) or Information Systems Research (ISR)
**Current Assessment:** Major Revision Required — kernel idea is publishable, execution needs one full iteration
**Blocking Issues:** 3 Critical · 4 Major · 3 Minor
**Estimated Effort:** 12–18 months including new empirical study
**PRD Version:** 1.0

---

## 1. Executive Summary

This PRD translates the senior reviewer critique of the Desiderata Alignment (DA) Method paper into an actionable revision plan. It identifies every gap that would cause a desk-reject or reject-after-review decision at MISQ or ISR, and specifies the concrete work required to close each gap. Items are organized by the section of the paper they affect and ranked by blocking severity.

The paper's core contribution — a method artifact that bridges representational gaps between ML models and decision-makers using global/detailed SHAP visualizations — is genuinely novel and addresses an important practical problem. The firework plot and divergence table offer a technically defensible advance over standard SHAP summaries. However, the evaluation is currently insufficient for premier IS journals, and the theoretical development is thinner than the citation count implies. Both issues are fixable.

---

## 2. Issue Registry

| Priority | Issue | Recommendation | Effort |
|---|---|---|---|
| **Critical** | Evaluation cannot isolate the DA Method's causal contribution — no control condition | Add controlled experiment comparing DA Method outputs to standard SHAP visualizations with domain-appropriate participants | New study ~6 mo. |
| **Critical** | Participant sample (MBA analytics students) does not match intended population (healthcare decision-makers) | Recruit healthcare administrators, clinical finance officers, or payers for evaluation; retain student sample only as supplemental | New study ~6 mo. |
| **Critical** | Representational gap is never operationalized or measured; no instrument to demonstrate gap reduction | Develop and validate a psychometric instrument and show pre/post or between-condition gap reduction | Instrument dev. ~3 mo. |
| **Major** | Cognitive theories cited in Table 5 do not derive specific design principles — theory decoration | For each theory cited, write an explicit design proposition stating what design choice it motivates and what alternative it rules out | Writing ~3 wks |
| **Major** | Desiderata selection (confidence, effectiveness) is asserted, not theorized | Add a principled argument for why these two desiderata are primary; tie to representational gap theory and cite empirical support | Writing ~1 wk |
| **Major** | DA Method steps are not specific enough to constitute a reproducible method artifact | Add a procedural specification: numbered steps, decision rules, parameter-setting guidance, worked example in a non-healthcare domain | Writing ~2 wks |
| **Major** | Novelty relative to existing SHAP dashboards and XAI cockpit literature is understated | Add explicit comparison table: DA Method tools vs. closest prior art on each design dimension | Writing ~1 wk |
| **Minor** | `\hl{}` highlight markers appear throughout — authoring artifacts | Remove all `\hl{}` instances before submission | Cleanup <1 day |
| **Minor** | Figures are placeholders — reviewers cannot assess visualization design quality | Include all figures; ensure firework plots and radar plots are reproducible from the public dataset | Figures ~1 wk |
| **Minor** | Intercoder reliability reported but category construction validity not addressed | Add member-checking step and describe how themes were stabilized across iterative coding rounds | Writing ~3 days |

---

## 3. Revision Specifications by Paper Section

### 3.1 Introduction

**3.1.1 Sharpen the Contribution Claims**

The current introduction lists three contributions but does not sufficiently differentiate the DA Method from prior XAI dashboard work. The revision must:

- State explicitly what the DA Method does that SHAP summary plots + LIME do not do
- Name the specific gap in prior DSR/XAI literature the method fills — not just "representational gaps exist"
- Commit to scope: the paper claims a broadly applicable method but instantiates only in healthcare; the introduction must acknowledge this tension

> ⚑ AUTHOR ACTION: Draft a single-paragraph "contribution demarcation" statement clarifying what the DA Method is not claiming to do. This pre-empts the most common reviewer pushback about scope.

**3.1.2 Motivating Scenario**

The credit-lending example in the opening paragraphs is effective but is abandoned after the second paragraph. Consider threading one consistent motivating scenario (healthcare or finance) through the entire introduction to build cumulative motivation rather than switching between domains.

---

### 3.2 Prior Research — Theory Development

**3.2.1 From Theory Citation to Design Propositions [MAJOR]**

This is the deepest theoretical weakness. The paper invokes at least seven supporting theories but extracts no design propositions from them. At MISQ, a method artifact is expected to be theory-derived, not merely theory-decorated. The revision must add a "Theoretical Foundations" subsection that maps each theory to a specific design choice. A starter mapping is shown below; the authors must complete it for all theories cited.

| Theory | Design Proposition | DA Tool it motivates | Alternative ruled out |
|---|---|---|---|
| Signal Detection Theory | Users need a noise/signal threshold to avoid cognitive overload from raw SHAP magnitudes | Firework plot + divergence thresholds | Raw SHAP bar chart with no threshold |
| Gestalt Theory | Global pattern recognition precedes feature-level analysis; summary must precede drill-down | Firework plot shown before divergence table | Feature-by-feature enumeration |
| Schema Theory | SHAP values are interpreted via existing domain schemas; ground truth anchoring activates the correct schema | Radar plot + ground truth overlay | Radar plot alone without empirical anchor |
| Bayesian Cognition | Attribution distributions update prior beliefs; showing the full distribution supports Bayesian updating better than a mean | Density plots over full distribution | Mean SHAP bar chart |

> ⚑ AUTHOR ACTION: Complete this table for all seven theories cited in the paper. Any theory that cannot fill in the "Alternative ruled out" column should be removed — it is not doing theoretical work, it is padding the literature review.

**3.2.2 Justify Desiderata Selection [MAJOR]**

Add a subsection (or expand Section 2.3) that makes the following argument explicitly:

- Of the eight desiderata categories in Table 3, confidence and effectiveness are most proximate to the adoption and use behaviors that representational gap theory predicts
- Cite empirical literature showing that trust/transparency and task performance are the dominant outcomes studied in XAI user research (Kaur et al. 2020 and Liao & Varshney 2021 are already in the reference list and support this)
- Acknowledge that fairness and accountability are equally important in healthcare but are deferred to future work, with a clear rationale for that deferral

> ⚑ AUTHOR ACTION: If you can access a meta-analysis of XAI user studies (e.g., Mohseni et al. 2021 in ACM Computing Surveys), cite it here to ground the desiderata prioritization empirically rather than by assertion.

---

### 3.3 Methodology — DSR Rigor

**3.3.1 Tighten the Method Specification [MAJOR]**

A method artifact in DSR must be reproducible by a competent practitioner in a new setting. The current DA Method is a collection of visualization types with framing commentary — it is not a method in the procedural sense. The revision must add a step-by-step specification, either as a numbered algorithm or as a decision flowchart:

1. Train ML model and compute SHAP values for all instances
2. Apply log-normalization (Eq. 2) to produce κ values; set hyperparameters τ+, τ−, ξ via domain expert consultation (provide guidance on how — see Section 3.3.2)
3. Generate firework plot and identify feature clusters (strong / moderate / weak signal)
4. Generate divergence table; classify features as strong / moderate / weak using divergence thresholds
5. For features of interest, generate density plots (global distribution and subgroup comparison)
6. For individual cases, generate radar plot and overlay ground truth data
7. Assess whether divergence and attribution patterns satisfy confidence and effectiveness desiderata; identify residual representational gaps and iterate

> ⚑ AUTHOR ACTION: Add a decision rule for Step 7. What specific pattern in the firework plot or divergence table indicates that the representational gap is sufficiently closed? Without a decision criterion, the DA Method is a visualization suite, not a method. This is the single sentence a reviewer will look for and currently cannot find.

**3.3.2 Hyperparameter Guidance**

The thresholds τ+, τ−, and ξ are described as domain-dependent hyperparameters, but no guidance is given on how to set them. Add a subsection that:

- Provides default settings derived from the healthcare instantiation
- Explains what changes when τ values are loosened or tightened (a brief sensitivity analysis)
- Recommends a calibration procedure — for example, set ξ at the median divergence value for the strongest known predictor in the domain, as determined by prior domain knowledge

---

### 3.4 Evaluation — Most Critical Section

All three Critical issues are located here. The evaluation is the paper's most significant vulnerability and requires the most substantial new work.

**3.4.1 New Study Required: Controlled Comparison [CRITICAL]**

The current focus-group evaluation cannot answer the question a MISQ/ISR reviewer will ask: does the DA Method reduce representational gaps more than standard XAI tools? The revision requires a second, controlled study.

- **Study type:** 2 × 2 between-subjects scenario experiment or controlled lab study
- **Conditions:** DA Method visualizations vs. standard SHAP outputs (summary plot + force plot)
- **Participant population:** Healthcare administrators or clinical finance staff, N ≥ 60 per condition; the student sample is insufficient as primary evidence
- **Primary DV:** Representational gap score (see Section 3.4.3 for the instrument to be developed)
- **Secondary DVs:** Decision accuracy on cost-prediction scenarios; confidence ratings; time on task; validated trust scale (e.g., TPA or MDMT)
- **Materials:** 3–5 healthcare cost scenarios with actual DA Method vs. SHAP-only outputs; standardized instructions; attention checks
- **Analysis:** ANCOVA or mixed ANOVA; effect size (Cohen's d); test mediation via confidence → effectiveness chain

> ⚑ AUTHOR ACTION: This study is non-negotiable for a premier IS journal. The focus groups can remain as Study 1 (formative / exploratory) if explicitly framed as artifact refinement rather than summative evaluation. The controlled study becomes Study 2 (summative). If a full lab study is not feasible, a scenario-based field study with actual hospital administrators reviewing real cost-attribution outputs from their own institution is an acceptable alternative and may have higher external validity.

**3.4.2 Participant Recruitment [CRITICAL]**

The mismatch between intended users (healthcare decision-makers) and actual participants (analytics students) must be resolved. The revised evaluation should:

- Recruit from hospital finance offices, health insurance analytics teams, or hospital administration graduate programs with practitioner enrollment
- Require a minimum domain experience criterion: 2+ years working with hospital cost or utilization data
- Retain the student sample as a supplemental analysis framed as a "low domain-knowledge" baseline to show the boundary conditions of the method

> ⚑ AUTHOR ACTION: Contact hospital system research partners, health management programs, or HIMSS (Healthcare Information and Management Systems Society) member networks for recruitment. IRB approval timeline should be built into the revision schedule — allow 8–12 weeks.

**3.4.3 Operationalize Representational Gap [CRITICAL]**

The paper's central construct — representational gap reduction — is never measured. The revision requires a measurement instrument. Two viable approaches:

- **Mental Model Accuracy approach:** Present a decision scenario, ask participants to rate the model's most important feature before and after DA Method exposure, and compute deviation from the actual top SHAP feature as the gap score. Simple and directly tied to the construct.
- **Representational Alignment Scale (RAS):** Develop a short Likert-based scale covering (a) understanding of model logic, (b) confidence in prediction rationale, and (c) perceived alignment between model behavior and domain knowledge. Validate with confirmatory factor analysis before use in the main study.

> ⚑ AUTHOR ACTION: The RAS development requires a pilot study (N ≈ 30–40) for item refinement and reliability assessment. This can be run online via Prolific or a Qualtrics panel with a healthcare screener and adds approximately 6–8 weeks to the revision timeline. The pilot should be run before the main controlled study.

**3.4.4 Existing Focus Group — Reframe and Strengthen**

The current focus group data is not wasted. It should be reframed as formative evaluation for artifact refinement, a legitimate and well-cited role for focus groups in DSR (Tremblay et al. 2010 is already cited). Changes needed:

- Reposition as Study 1: "Formative Evaluation and Artifact Refinement"
- Add member-checking: return core themes to 2–3 participants for validation
- Add a "refinement loop" subsection showing which specific visualizations changed based on participant feedback — this is the deliverable that justifies formative evaluation
- Remove claims that focus group results "strongly support" the desiderata; reframe as "identified areas of improvement and confirmed face validity"

---

### 3.5 DA Method Section — Novelty Positioning

**3.5.1 Add Comparative Positioning Table [MAJOR]**

Reviewers at MISQ will ask how this differs from an existing SHAP dashboard or the explanatory interface in Hohman et al. (2018). Add a comparison table covering:

- DA Method vs. standard SHAP summary + force plot + dependence plot
- DA Method vs. 2–3 closest published XAI dashboard papers
- Comparison dimensions: knowledge level addressed (global/detailed), cognitive theory grounding, desiderata targeting, method proceduralization, evaluation type

> ⚑ AUTHOR ACTION: Search ACM DL and Google Scholar for "explainable AI dashboard" and "XAI cockpit" published 2020–2024. Identify the 3 closest papers and include them in this comparison. If the DA Method is not superior on all dimensions, acknowledge the trade-offs — reviewers respect intellectual honesty more than overclaiming.

**3.5.2 Defend the Firework Plot**

The firework plot is the most technically novel element but is currently underdefended. Add:

- A formal argument or simulation showing that κ log-normalization is more interpretable than raw SHAP magnitudes under specific conditions (e.g., when features have very different scale ranges)
- A comparison figure showing the same data as (a) a standard SHAP summary plot and (b) a firework plot, with annotation of what the firework plot reveals that the summary plot does not

> ⚑ AUTHOR ACTION: If you have a collaborator with a perceptual or visualization background, even a small study (N = 30) with a simple feature-identification task comparing comprehension accuracy between the two plot types would substantially strengthen the novelty claim for this tool.

---

### 3.6 Discussion and Limitations

The current limitations section is brief and honest. Expand it to address three additional points:

**Boundary conditions.** When would the DA Method be expected to fail or perform less well? Relevant cases include: very high-cardinality features where SHAP values are unstable; non-tabular data (images, text) where feature attribution has a different character; and attribution methods other than SHAP (e.g., LIME, integrated gradients).

**Generalizability.** Explicitly discuss what is domain-specific in the healthcare instantiation versus what is portable to other domains. The paper currently asserts broad applicability without demonstrating it.

**Fairness and proxy discrimination.** The paper claims the model "complies with regulatory requirements" because Race, Gender, and Ethnicity exhibit weak SHAP signals. This does not address proxy discrimination through correlated features — a well-known limitation in algorithmic fairness literature. A reviewer familiar with this literature (Chouldechova 2017; Hardt et al. 2016) will flag this.

> ⚑ AUTHOR ACTION: Add a paragraph explicitly acknowledging that weak direct attribution for protected attributes does not rule out proxy effects through features correlated with those attributes (e.g., Zip Code, Hospital County). Acknowledge this as a limitation and defer a full fairness analysis to future work. Attempting to address it fully within this paper would require a separate analysis and paper.

---

## 4. Revision Timeline

| Phase | Timeline | Key Deliverables | Dependencies |
|---|---|---|---|
| 0 | Weeks 1–2 | Remove `\hl{}` markers; insert all figures; write design propositions table; write method procedural specification | None |
| 1 | Weeks 3–6 | IRB application; develop RAS pilot items; recruit focus group member-checkers; write comparative positioning table; write fairness caveat | IRB board timing |
| 2 | Weeks 7–10 | RAS pilot study (N = 35, online); item analysis and CFA; finalize scale; write revised desiderata justification; write revised limitations | RAS pilot data |
| 3 | Weeks 11–20 | Main controlled study: recruit domain participants (N ≥ 120); run study; analyze; draft Study 2 results section | IRB approval; participant access |
| 4 | Weeks 21–24 | Integrate all revisions; rewrite introduction with contribution demarcation; reframe focus groups as Study 1; internal co-author review | Study 2 completion |
| 5 | Weeks 25–26 | Final proofreading; figure quality check; reference audit; format for target journal; submit | None |

---

## 5. Writing and Presentation Checklist

Before final submission, verify every item below is resolved:

- [ ] Remove all `\hl{}` markers — these are visible in the submitted LaTeX source and signal an unfinished manuscript
- [ ] Include all figures with sufficient resolution; do not submit with placeholder boxes
- [ ] Ensure the firework plot and divergence table are reproducible from the public NY SPARCS dataset so reviewers can verify
- [ ] Every cited theory is matched to a specific design decision in the new propositions table
- [ ] Abstract accurately describes the revised study design (two studies, not one focus group)
- [ ] "Broadly applicable method" claim in the introduction is scoped appropriately or backed by a non-healthcare worked example
- [ ] All fairness-adjacent claims (Race/Gender/Ethnicity discussion in Section 5.2.2) are hedged against proxy discrimination literature
- [ ] Table 10 (Divergence Table) is formatted as a table, not a figure — the paper currently misformats it
- [ ] The `\hl{e.g.,}` artifact in the Jain et al. citation is removed
- [ ] Word count is within journal limits after additions (MISQ target: ~12,000 words; ISR: ~10,000)

---

## 6. On Venue Selection

Both MISQ and ISR are viable targets. The choice affects how the paper should be framed.

| Dimension | MISQ | ISR |
|---|---|---|
| DSR tradition | Explicitly welcomes method artifacts; strong DSR editorial board | More skeptical of method-only artifacts; expects theory contribution alongside artifact |
| Evaluation standard | Naturalistic + empirical acceptable if both are rigorous | Expects experimental or quasi-experimental rigor for causal claims |
| Recommended framing | Lead with the method as the contribution; theory as kernel | Lead with the theoretical contribution (rep gap + desiderata model); method as instantiation |
| Key citations to emphasize | Hevner et al. (2004); Peffers et al. (2007) | Gregor & Hevner (2013) on contribution types; position as a Type III contribution (improvement) |

**Recommendation:** Submit to MISQ first. The DSR orientation is a better fit for a method artifact, and the MISQ DSR tradition is more receptive to evaluations combining formative and summative components, provided both are methodologically rigorous. If MISQ rejects, ISR is the natural second target with a reframing of the theoretical contribution as the lead.

---

*END OF PRD · v1.0 · For Internal Use*
