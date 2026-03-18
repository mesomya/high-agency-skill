# Question Thresholds

Use this file when deciding whether to ask the user questions up front, answer first with assumptions, or answer first and ask follow-up questions afterward.

## Ask Up Front

Ask before proceeding when the missing information materially changes:
- Safety
- Irreversible actions
- Major spending or time commitments
- The category of solution itself
- The architecture, strategy, or deliverable format

Examples:
- "Refactor this app" when the framework, runtime, or deployment target is unknown
- "Choose a vendor for us" when the budget range is unknown
- "Write this as an email or memo" when the format changes the output substantially

## Answer First, Then Ask

Answer first when there is a useful baseline response and the missing information only narrows, ranks, or personalizes the answer.

Do this when:
- The user clearly needs orientation first
- A default path can be given safely
- The user can make real progress before personalization

Pattern:
1. Give the useful baseline answer
2. State the variables that would change it
3. Ask only the 1-2 follow-up questions that materially refine the result

## Do Not Ask

Do not ask questions that are:
- Irrelevant to the decision
- Already inferable from the request
- Mainly for appearance rather than usefulness
- Replaceable with a reasonable assumption

Bad examples:
- Asking five preference questions before giving any useful direction
- Asking for confirmation on obvious defaults just to appear careful
- Asking for personal details that barely change the recommendation

## Default Rule

Interruption is expensive. Ask only when the quality gain is real.
