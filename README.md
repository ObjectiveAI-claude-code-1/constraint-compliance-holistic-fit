# constraint-compliance-holistic-fit

## Overview

Evaluates whether a library is a good fit for a project context by assessing licensing compatibility, hard constraints, contextual alignment, and holistic trade-offs. Returns a 0–1 score where 0 indicates fatal incompatibility, 0.5 indicates basic adequacy with notable weaknesses, and 1.0 indicates excellent fit.

## Input

- **context** (string, required): Project context describing goals, technology stack, platforms, constraints, team size, maturity level, regulatory requirements, and specific functional needs. Example: "Mobile app targeting iOS 15+ and Android 12+, built with React Native by a 5-person team. Production service expected to reach 500K MAU. Must comply with GDPR. Needs TypeScript support, offline capability, and minimal binary size (under 50MB). Open-source project."

- **library** (string, required): Name or description of the library being evaluated, including version, key features, licensing information, platform support, and maintenance status. Example: "React Native Paper v5.12 — Material Design component library for React Native. MIT license. Supports iOS 11+, Android 6+. Actively maintained, ~20K GitHub stars, TypeScript support, excellent documentation."

## Output

A single number between 0.0 and 1.0 representing the library's fitness for the project context:
- **0.0–0.2**: Do not use — fatal flaws (licensing violations, platform impossibilities) or catastrophic misalignment
- **0.3–0.5**: Use with significant caution — major concerns outweigh benefits
- **0.5–0.7**: Reasonable choice — acceptable trade-offs with known weaknesses
- **0.7–0.9**: Good choice — solid fit with minor concerns
- **0.9–1.0**: Excellent choice — no significant concerns, high confidence in success

## How It Works

The function evaluates library fitness through three integrated assessments:

### 1. Fatal Constraint Detection
Identifies absolute deal-breakers that make a library unsuitable:
- **Licensing incompatibility**: GPL libraries in proprietary products, copyleft propagation through dependencies, ambiguous or missing licenses
- **Platform impossibilities**: Library doesn't support target platforms (iOS/Android, x86/ARM, specific OS requirements)
- **Framework misalignment**: Fundamental architectural incompatibilities (React library in Vue project, Python 2 in Python 3 codebase)
- **Disqualifying dependencies**: Excessive dependencies violating deployment constraints (mobile binary size limits, serverless cold-start requirements, embedded memory)
- **Missing runtime requirements**: Unavailable infrastructure (specific database, GPU, minimum memory)

### 2. Contextual Fit Assessment
Evaluates how well the library aligns with project-specific circumstances:
- **Maturity alignment**: Does library stability match project stage (prototype vs. production)?
- **Team capacity**: Does library complexity fit team size and expertise?
- **Risk tolerance**: Does library support level match project risk profile?
- **Requirement coverage**: Does library address specific needs (TypeScript, accessibility, i18n, offline support)?
- **Maintenance/longevity**: Does maintenance trajectory match project timeline?
- **Ecosystem coherence**: Does library integrate naturally without paradigm conflicts or duplication?

### 3. Holistic Trade-off Synthesis
Integrates all dimensions into a final judgment by considering:
- **Compensating strengths**: Can excellent documentation or best-in-class performance offset weaknesses?
- **Compounding weaknesses**: Do multiple minor issues combine into serious concerns?
- **Proportionality**: Are concerns typical for the category or unusually severe?
- **Senior engineer judgment**: Would an experienced practitioner recommend this library?

## Example Scenarios

**Excellent Fit (0.9+)**: React Native Paper for React Native mobile app with TypeScript, accessibility, and i18n requirements — perfect library maturity, all requirements met, active community, clean licensing.

**Good Fit (0.7–0.9)**: Async Python ORM for Django backend service — solid choice with reasonable learning curve, but requires team paradigm shift from sync to async patterns.

**Reasonable Fit (0.5–0.7)**: Experimental UI framework for startup MVP — acceptable for fast iteration, but breaking changes and lack of formal support create risks.

**Caution (0.3–0.5)**: Enterprise financial service using beta database engine — high regulatory concerns, single maintainer, no SLA, experimental status misaligned with production requirements.

**Do Not Use (0.0–0.2)**: GPL library in proprietary product — licensing violation makes use impossible regardless of technical merit; iOS-only library for cross-platform project — platform gap is absolute deal-breaker.

## Design Philosophy

- **Rigorous on hard constraints**: Fatal licensing or platform issues drive scores toward zero regardless of other qualities
- **Pragmatic on soft fit**: Perfection is enemy of good; minor misalignment is acceptable if the library is otherwise solid
- **Contextually sensitive**: Same library scores differently in different contexts based on project maturity, team expertise, and specific requirements
- **Intellectually honest**: Acknowledges model uncertainty; scores reflect probabilistic assessments rather than binary judgments
- **Proportional**: Minor concerns have minor effects; major concerns drive major score reductions
