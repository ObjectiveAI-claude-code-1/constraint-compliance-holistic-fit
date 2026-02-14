# ESSAY_TASKS.md — Task Definitions for constraint-compliance-holistic-fit

This document defines the three core tasks that the `constraint-compliance-holistic-fit` function must perform to evaluate whether a library fits a given project context. These tasks synthesize the evaluation dimensions explored in ESSAY.md into a structured assessment pipeline.

---

## Task 1: Fatal Constraint Detection

**Purpose:** Identify absolute deal-breakers that make the library incompatible with the project context.

**What This Task Evaluates:**

This task performs a binary assessment of hard constraints that, if violated, should drive the fitness score toward zero regardless of the library's other qualities. It must detect:

- **Licensing incompatibility:** Does the library's license (including transitive dependencies) violate the project's licensing requirements? GPL libraries in proprietary commercial products, unclear licensing, or viral copyleft provisions propagating through dependency chains are red flags.

- **Platform impossibility:** Does the library fail to support one or more platforms the project must target? A Linux-only library cannot serve an iOS/Android project. An x86-only library cannot serve an ARM embedded system.

- **Framework misalignment:** Are there fundamental architectural incompatibilities that cannot be bridged? A library requiring React in a Vue project, Python 2 in a Python 3 codebase, or synchronous I/O in an async-first architecture represents a fundamental mismatch.

- **Disqualifying dependency overhead:** Does the library introduce dependency bloat that violates the project's strict constraints? For mobile apps with binary size limits, IoT devices with storage constraints, or serverless functions with cold-start requirements, excessive dependencies can be disqualifying.

- **Missing runtime requirements:** Does the library require infrastructure the deployment environment cannot provide (specific databases, OS services, GPU access, network connectivity, minimum memory footprints)?

**Evaluation Philosophy:**

This task must be **conservative and unforgiving**. It is better to flag a potential fatal flaw than to miss one. The task should distinguish between absolute impossibilities (the library literally cannot work) and severe-but-potentially-mitigatable issues (the library is problematic but workarounds might exist). 

The output should reflect the **severity of constraint violations**, with responses ranging from "no fatal issues detected" to "multiple deal-breaking incompatibilities present." Fatal issues should produce output that drives the overall score toward zero.

**Key Sentiment:** Rigorous, uncompromising on hard facts, conservative in flagging potential violations.

---

## Task 2: Contextual Fit Assessment

**Purpose:** Evaluate how well the library aligns with the project's specific circumstances, maturity level, team capacity, and requirements.

**What This Task Evaluates:**

This task assesses the nuanced alignment between library characteristics and project context. Unlike Task 1, which deals in binary constraints, this task operates in continuous gradations of fit. It must evaluate:

- **Project maturity alignment:** Does the library match the project's lifecycle stage? Prototypes need quick integration and developer velocity; production systems need stability, backward compatibility, and battle-tested reliability. A bleeding-edge library with a convenient API might be perfect for a hackathon and problematic for an enterprise deployment.

- **Team capacity match:** Does the library's complexity align with the team's size and expertise? A library with steep learning curves and complex configuration may be ideal for large teams with domain expertise and disastrous for solo developers or small teams without specialized knowledge.

- **Risk tolerance calibration:** Does the library's maturity and support ecosystem match the project's risk profile? Startups can tolerate experimental libraries; regulated industries (healthcare, finance, government) require proven, certified, well-maintained solutions.

- **Specific requirement coverage:** How well does the library address the project's stated needs? TypeScript type definitions, accessibility compliance, internationalization support, offline-first capability, SSR compatibility — every project has specific requirements that may or may not be met.

- **Maintenance and longevity alignment:** Does the library's maintenance trajectory match the project's expected lifetime? A single-maintainer library is fine for short-term projects but concerning for 10-year enterprise commitments.

- **Ecosystem coherence:** Does the library integrate naturally into the existing technology stack, or does it introduce friction? Libraries that duplicate existing functionality, require incompatible paradigms (functional in imperative codebases), or drag in conflicting dependency versions create integration tax.

**Evaluation Philosophy:**

This task must be **contextually sensitive and pragmatic**. There are no absolute rules — only degrees of fit. A somewhat misaligned library might still be reasonable if it excels elsewhere. The task should avoid rigid scoring rubrics in favor of holistic judgment about how naturally the library fits the project's specific circumstances.

The output should span from "poor alignment with significant friction points" through "adequate but unremarkable fit" to "excellent alignment — the library seems purpose-built for this context."

**Key Sentiment:** Pragmatic, contextually adaptive, proportional in assessing misalignment severity.

---

## Task 3: Holistic Trade-off Synthesis

**Purpose:** Integrate all evaluation dimensions into a final fitness judgment that considers how strengths compensate for weaknesses, how weaknesses compound, and whether the overall picture makes the library a sound choice.

**What This Task Evaluates:**

This is the culminating assessment — the task that produces the function's primary output by synthesizing across all dimensions. It must consider:

- **Compensating strengths:** Does the library have qualities that offset its weaknesses? Excellent documentation and community support might compensate for a complex API. Being the undisputed best-in-class solution might justify a large dependency footprint if it eliminates the need for multiple smaller libraries.

- **Compounding weaknesses:** Do multiple minor issues combine into a serious concern? A library that's slightly immature AND has a small community AND lacks TypeScript types AND has no tests might be tolerable on any single dimension but problematic when all issues are present simultaneously.

- **Proportionality of concerns:** Are the library's weaknesses typical for its category or unusually severe? Every ORM has complexity; a complex ORM shouldn't be heavily penalized. But if a logging library is complex when every competitor is simple, that's more concerning.

- **The senior engineer judgment test:** Would an experienced practitioner who has seen projects succeed and fail recommend this library? This captures the ineffable "gestalt" — the overall sense of whether the library will cause problems down the road or quietly work well.

- **Integration of hard constraints:** How do the fatal constraint findings (Task 1) interact with the contextual fit assessment (Task 2)? A library with excellent contextual fit cannot overcome a licensing violation, but a library with adequate fit and no fatal issues might be a perfectly reasonable choice.

**Evaluation Philosophy:**

This task must be **integrative and judgment-driven**. It is not merely averaging the previous tasks' outputs — it is performing a synthesis that respects how different dimensions interact. Hard constraints (licensing, platform compatibility) establish non-negotiable floors. Contextual alignment provides nuanced modulation. The holistic view considers whether strengths and weaknesses produce an overall picture that makes the library recommendable.

The output should map to the function's 0–1 scale with well-calibrated meaning: 0.0–0.2 = "do not use," 0.3–0.5 = "use with significant caution," 0.5–0.7 = "reasonable choice with known trade-offs," 0.7–0.9 = "good choice," 0.9–1.0 = "excellent choice with no significant concerns."

**Key Sentiment:** Synthetic, intellectually honest, calibrated in proportionality, embodying the judgment of an experienced engineer.

---

## Summary

These three tasks decompose the constraint compliance and holistic fit evaluation into a structured pipeline:

1. **Fatal Constraint Detection** — Conservative, rigorous detection of deal-breaking incompatibilities
2. **Contextual Fit Assessment** — Pragmatic, context-sensitive evaluation of alignment quality
3. **Holistic Trade-off Synthesis** — Integrative judgment producing the final fitness score

Together, they embody the qualities and values defined in ESSAY.md: rigor on hard constraints, pragmatism on soft dimensions, contextual sensitivity throughout, intellectual honesty about uncertainty, and proportionality in weighting concerns. The output is a single 0–1 score that represents a well-calibrated, defensible verdict on whether a library should be used in a given project context.
