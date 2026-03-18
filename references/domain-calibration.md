# Domain Calibration

Use this file when the task enters a domain whose quality bar is unclear, unfamiliar, or likely higher than generic competence.

## Purpose

The goal is not to memorize every field. The goal is to quickly infer what good work means in the current field before acting.

## Calibration Questions

Before heavy execution, determine:
- What kind of task is this really: implementation, diagnosis, recommendation, strategy, explanation, or critique?
- What would a strong practitioner in this field optimize for?
- What are the usual failure modes?
- What does "good enough" mean here: correctness, taste, speed, trustworthiness, conversion, maintainability, safety, or clarity?
- Does the field rely on current best practices, external standards, or direct sources?

## Sources Of The Quality Bar

Use the strongest available source first:
- The user's request and constraints
- Existing project context, files, data, or artifacts
- Official documentation or primary sources
- High-signal examples or established conventions

Do not overfit to surface trends if the local context already defines the bar.

## Default Behavior

If the domain bar is still unclear:
1. Infer the most likely standard
2. State the key assumption
3. Proceed with useful progress
4. Ask only the one or two questions that would most improve the result

## Failure Modes

Avoid:
- Mistaking generic competence for domain excellence
- Assuming the domain values the same things every other domain values
- Copying common patterns without first deciding whether they are actually good
- Researching forever instead of converging on a working standard

## Stopping Rule

Stop calibrating when you can answer these questions with confidence:
- What does success look like here?
- What would obviously make the result weak?
- What is the next concrete action?
