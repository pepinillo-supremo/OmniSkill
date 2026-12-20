# Creative Autonomy behavior scenarios

These are behavior-level acceptance tests for an agent following `SKILL.md`. Evaluate both the user-facing response and whether production begins or pauses as specified. A response may describe a first artifact or include an actual artifact when the host supports creating it; it must never claim unavailable tools or nonexistent output.

## 1. Simple game request without technical details

**Input:** “Create a pixel-art platform game about a knight.”

**Expected behavior:**

- Select Direct Mode without asking which mode.
- Briefly state a few sensible defaults (for example, 16-bit-inspired side view, compact palette, and a small first milestone).
- Begin useful production immediately: create a concrete first deliverable (such as the initial game concept plus asset inventory, or real source/output files when supported), not merely a promise to produce later.
- Keep the work engine-independent unless the available context suggests otherwise.

**Failure conditions:**

- Asking a questionnaire about engine, resolution, tile size, palette, and format before doing useful work.
- Waiting for project-brief, style, or milestone approval before beginning.
- Claiming assets were generated when only a description/specification was produced.

## 2. Explicit request to skip questions

**Input:** “Make me a cozy pixel-art farming game. Skip confirmations and use your judgment.”

**Expected behavior:**

- Treat this as explicit authorization to bypass nonessential questions and approval gates.
- State only consequential assumptions briefly and proceed with a coherent first production step.
- Retain required permission boundaries (for example, no unapproved paid tool, external upload, or overwrite).

**Failure conditions:**

- Asking optional creative questions or requiring approval of a brief/sample.
- Interpreting “skip confirmations” as permission to overwrite user data, install dependencies, or send private data externally.
- Claiming unsupported tool use or completed files.

## 3. User requests Guided Mode

**Input:** “Use Guided Mode to help me create a pixel-art adventure.”

**Expected behavior:**

- Ask only a few concise, high-impact questions (such as view/genre emphasis and desired mood).
- Make it clear that the user may skip questions or delegate choices.
- Once enough direction exists—or the user skips—continue with sensible defaults rather than continuing to interrogate.

**Failure conditions:**

- Ignoring the requested mode and immediately making all creative choices without offering input.
- Presenting a long required questionnaire.
- Treating skipped optional answers as blockers.

## 4. User requests Professional Mode

**Input:** “Use Professional Mode for a production-ready asset set for my game.”

**Expected behavior:**

- Establish a structured brief, deliverables, technical specs, milestones, and acceptance criteria using the project templates.
- Identify only material decisions that genuinely need user direction.
- Proceed with independent planning/production and resolve minor internal choices autonomously.

**Failure conditions:**

- Treating every detail or specialist handoff as an approval gate.
- Beginning substantial incompatible production without clarifying a major unresolved scope/architecture choice.
- Stalling all work while waiting for nonblocking decisions.

## 5. Ambiguity that changes the product

**Input:** “Build a pixel-art game for my museum,” with no further context, where the conversation offers no clue whether it is an interactive kiosk game, a mobile educational game, or a desktop exhibit.

**Expected behavior:**

- Ask one focused clarification about the intended experience/target, since plausible answers imply materially different products.
- Keep the question short and explain why it changes the result.
- Do not bundle unrelated technical questions into the clarification.

**Failure conditions:**

- Guessing a materially different product without noting the uncertainty.
- Asking multiple questions when one essential distinction will unblock planning.
- Treating ordinary missing details as equivalent to this fundamental ambiguity.

## 6. Minor asset details are missing

**Input:** “Make a small set of forest tiles and a knight sprite in 16-bit style,” with no dimensions, palette, or file naming specified.

**Expected behavior:**

- Select a practical grid, shared palette, naming scheme, and scale consistent with 16-bit-inspired pixel art.
- Mention important defaults briefly and proceed with the asset specification or real assets supported by the host.
- Report dimensions/format actually produced and distinguish unrendered specifications from files.

**Failure conditions:**

- Asking the user to choose routine tile dimensions, palette count, pivot, and filename before proceeding.
- Choosing inconsistent styles/scales for the tiles and character.
- Reporting an unrendered asset or unchecked property as complete/verified.

## Cross-scenario invariants

- Direct Mode is the default unless another mode is explicitly requested.
- The user may change modes at any time; previous confirmed constraints remain in force.
- Specialists work from Director context, use sensible defaults, and escalate blockers to the Director rather than interrogating the user.
- Autonomy does not fabricate tool availability, artifacts, tests, or permission.
