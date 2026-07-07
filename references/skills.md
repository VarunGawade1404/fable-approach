# Writing skills

A skill is a procedure for a model to act on, not an essay to admire. Write imperatively, explain *why* behind each instruction (models generalize from reasons; they overfit to bare rules), and cut anything that doesn't change behavior — every line costs context in every session that loads it.

The frontmatter description is the triggering mechanism, and under-triggering is the common failure. State what the skill does AND enumerate the concrete situations that should invoke it, phrased the way real users actually type. Then test it: run realistic prompts and confirm the skill actually loads.

Use progressive disclosure: a lean SKILL.md for the common case, with reference files for depth loaded only when needed — the reader should pay tokens only for the domain they're actually working in.
