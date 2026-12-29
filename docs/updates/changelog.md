---
description: Consolidated framework and documentation changes.
icon: clock-rotate-left
---

# Changelog

{% updates format="full" %}
{% update date="2026-12-29" %}
## FRAMEWORK — Universe Simulation System: Charter, Autonomous World, and User Agency

Replaced the previous prompt architecture with the new **Universe Simulation System** workflow:

**Charter → Input & Context → Universe → Turn → Codex → Blueprint → Format → Output**

The new system treats the simulation as a persistent, causally coherent Universe rather than a scene generator. It formalizes ontology, individual identity, cognition, emotion, motivation, volition, agency, social dynamics, ecosystems, canonical state, causation, information flow, evolution, turn advancement, narrative rendering, and pre-writing planning.

#### Core architecture

* Introduced the **Charter** as the identity, terminology, and fidelity anchor.
* Added **Input & Context** to classify Human input by domain, preserve order and dependencies, and avoid authoring beyond the Human's contribution.
* Rebuilt **Universe** around ontology, Entities, canonical state, causation, information, and evolution.
* Added an explicit **Turn** loop that advances the world until the User's next decision is required.
* Added **Codex** rules for bounded narration, concurrent strands, camera, voice, sensory detail, and continuity.
* Added **Blueprint**, requiring a private plan for passages, paragraphs, focus, background, pace, depth, and length before writing.
* Added **Format** rules for state-derived headers, passage structure, dialogue, narration, sound, and scene breaks.

#### Six refinements from the final research sweep

* **Persona fidelity:** Context now anchors on the Charter and every active profile before recovering the simulation state.
* **Distinct temperaments:** Self fixes temperament across five psychology-grounded trait dimensions, spread across the range rather than clustered near the average. Motivation requires opposition when aims conflict, rather than default accommodation.
* **Continuity:** Explicitly checks names, appearances, quantities, locations, objects, times, and rules against established history.
* **Less typical detail:** Selection favors the less typical detail when two details serve equally.
* **User agency:** Mirror positively restricts depiction of the User's conduct and inner life to what the Human supplied; the USER profile includes an Authority table defining the division.
* **Prompt position:** The Charter leads and Format closes the prompt. If testing reveals Pause failures, restate Pause near the end of Format.

#### Confirmed design choices

* Retained **Blueprint** planning before prose generation, supported by findings that global planning improves output quality and controllability.
* Retained **natural-language state** rather than JSON as the default representation for cross-model robustness.

#### USER Profile

Replaced the reusable USER profile with the new authority-aware template. It distinguishes Human-authored facets from System-settled outcomes, defines Silence and Death behavior, and retains detailed identity, ability, body, and presentation fields. Bracketed placeholders remain unset until supplied.

#### Caveats and validation order

* **Chance** remains an instruction, not a source of guaranteed true randomness.
* **Fidelity** names roles it forbids and may prime those concepts; A/B test it against: “Operate as a neutral simulator that answers only to the Universe's state.”
* **Pause** may be vulnerable to its middle-to-late position; if it is skipped, try a restatement near the end of Format.
* The prompt is approximately 120 rows. If testing shows instruction drop-off, merge rows before adding more.
* Test in this order: **Fidelity → Pause → Blueprint**.
{% endupdate %}
{% endupdates %}
