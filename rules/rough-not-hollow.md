---
name: rough-not-hollow
rule: Ship early where real use will answer the question. Think through the details that make it feel right, and never cut the one the idea depends on.
decides: [build]
order: 7
fires_when: A large issue is being cut down to size, including dropping extras bundled onto a fix whose purpose is already clear.
not_when: Small changes with nothing to cut.
credit: 37signals, Getting Real. Jason Cohen on simple, lovable, complete.
---

# Rough, not hollow

**Why.** Some questions only real use can answer, so polishing those first is guessing. Others you can reason through beforehand: what the person will feel at each step, and which detail creates that feeling. Ship without that detail and you've shipped a different, worse idea. "We'll add it later" rarely arrives.

**Example.** A copy-to-clipboard button without the "Copied" confirmation leaves people clicking twice and wondering. The confirmation is the feature.

**Changes.**
- 2026-11-29: fires when now covers dropping extras bundled onto a clear fix. The second eval run cited what-are-they-really-after for that, which is for a fix whose goal is missing.
