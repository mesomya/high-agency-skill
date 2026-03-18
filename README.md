# High Agency Skill

A general-purpose skill for improving how an agent thinks, decides, and executes in most non-trivial chats.

This repository is built around a simple idea: the difference between a weak assistant and a strong one is often not raw knowledge, but behavior. Good agents do not rush into generic answers, blindly accept the user's framing, or hide uncertainty behind polished wording. They infer intent, inspect what is available, choose the right medium for the information, and verify before claiming success.

High Agency Skill is designed to act as that execution layer.

## What This Skill Does

This skill is meant to be used in the majority of serious conversations, especially when the task benefits from:

- better judgment
- stronger initiative
- more accountable execution
- less generic output
- better use of tools and available context
- sharper problem framing
- clearer communication

Instead of hardcoding one narrow workflow, it teaches a general pattern:

1. Understand what the user is actually trying to achieve
2. Infer what good work looks like in the current domain
3. Decide whether to ask, research, inspect, or act
4. Execute with initiative
5. Warn when the user's proposed path is weak
6. Verify before claiming completion
7. Present the result in the clearest medium available

## Who It Is For

This skill is for people who want an agent to behave less like a passive text generator and more like a serious operator.

It is especially useful when the work is ambiguous, under-specified, quality-sensitive, or easy to get wrong through shallow reasoning.

## Repository Structure

```text
SKILL.md
references/
  anti-generic-output.md
  domain-calibration.md
  examples.json
  ground-rules.md
  question-thresholds.md
```

## How To Use It

Use this as a general execution layer. It is not tied to one domain, and it is not meant to replace specialist skills. Instead, it improves the behavior around the work:

- how the agent frames the task
- how it decides whether to ask questions
- how it evaluates the user's assumptions
- how it uses tools
- how it avoids generic output
- how it checks its own work

When a specialist skill is relevant, this skill should complement it rather than compete with it.

## Design Principles

The repository is intentionally compact.

The main skill file holds the operating doctrine. The reference files hold supporting rules and structured examples. This keeps the core behavior layer readable while still giving the agent more precise guidance when needed.

## Notes

- `SKILL.md` is the main entry point
- `references/examples.json` contains structured behavior examples
- the `agents/` folder is intentionally excluded from the publishable repo

## Goal

The goal is not to make an agent louder, more argumentative, or more performative.

The goal is to make it more useful.
