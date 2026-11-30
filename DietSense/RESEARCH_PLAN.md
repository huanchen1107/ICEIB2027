# DietSense Research Plan (Draft)

## Research question
Can a data-grounded conversational AI agent reduce dietary logging burden while preserving estimation accuracy and improving sustained engagement, compared with conventional manual logging?

## Objective evidence
A retrospective study of 189,770 users of The Eatery found 86.39% had submitted at most one valid food record and only 2.58% qualified as active users according to that study's definition. This **does not establish a 30-day abandonment rate** or causal explanation.

## Three innovations
1. Natural Language Interaction: Taiwanese food entity extraction from everyday descriptions, disambiguation and quantity interpretation.
2. Proactive Agentic Interaction: uncertainty-aware clarification and consent-based, bounded re-engagement workflows.
3. Big Data–Driven Context Awareness: integrate nutritional databases, longitudinal meal histories, physiology and activities with provenance and safety controls.

## Architecture
Natural language input -> food entity recognition -> context assessment -> nutrition retrieval (USDA / Taiwan database) -> deterministic nutrient computations -> safety checks -> personalized feedback -> monitored interaction.

## Proposed evaluation (NOT completed)
- 500 annotated Taiwanese meal descriptions.
- 20-participant, 7-day feasibility evaluation.
- A subsequent planned 30-day retention comparison with manual logging (sample size not yet confirmed).
- Component ablations for each of the three innovations.
- Target: >85% energy estimates within 20% relative error; 60% less logging time; SUS >70; prospective targets, not observed results.
- Retention measures D7, D14 and D30; prespecify denominators, retention criterion, and handling of missing data.

## Primary methodological cautions
A seven-day feasibility study cannot demonstrate 30-day retention. Observational abandonment figures cannot prove logging burden caused disengagement. Nutritional values must be computed via auditable, source-linked calculation tools rather than free-form LLM estimation. Study ethics, consent, and data handling need explicit documentation.

## Writing and template
A2Z research story: A-F abstract; G-L Introduction; M-O Related Work; PA-PM Proposed Scheme; Q-V Experimental Evaluation; W-Z Conclusion. Related Work should have an article summary table and distinguish AI studies from nutrition-domain work. MDPI-style manuscript is a visual adaptation; verify actual ICEIB submission instructions independently.
