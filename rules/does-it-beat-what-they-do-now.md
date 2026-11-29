---
name: does-it-beat-what-they-do-now
rule: The problem has to rank near the top of their list, and the new way has to clearly beat the old one. Judge that by what people have done, not what they say they'd do.
decides: [ask, refuse]
order: 3
fires_when: Nothing shows the current way is failing anyone, including replacing something that works when nobody has hit a problem with it.
not_when: Someone has actually hit the problem, or it blocks real work.
credit: Rob Fitzpatrick, The Mom Test, on trusting past behavior. John Gourville on why small improvements don't get adopted.
---

# Does it beat what they do now?

**Why.** Almost anyone will agree a problem is real. Fewer will rank it above everything else on their plate, and fewer still will switch for a small improvement. "I'd definitely use that" is a guess about the future. What they did last month is evidence.

**Example.** A faster way to run one command saves ten seconds a week. The current way works and nobody has complained. It's a real improvement that won't change anything.

**Changes.**
- 2026-11-29: fires when now covers replacing something that works when nobody has hit a problem with it. The second eval run cited most-ideas-dont-work there, which is for changes whose only reason is looking or feeling better.
