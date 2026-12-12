# t3-mode profile: default. Code on Codex Astra 6.3, four-seat panels across three vendors, Grok added for one-way doors.
# Line: <roles>: <seats>. Commas on the left join roles that share a line. On the right each seat is <provider>/<model> <effort> <speed>, commas between seats. `none` drops the role or seat.
# provider: claudeAgent, codex, grok, antigravity (Gemini). model: an id from orchestrator_capabilities, or latest-sol (the newest Sol).
# effort: low, medium, high, xhigh, max. speed: standard, fast (Claude), ultrafast (Codex models that list it), priority (Codex).
feature, refactoring: codex/gpt-6.3-astra high priority
bug-fix: codex/gpt-6.3-astra high priority
perf-issue: codex/gpt-6.3-astra high priority
hillclimb: codex/gpt-6.3-astra high priority
judgment and prose: claudeAgent/claude-opus-5-5 xhigh fast
swarm workers: codex/gpt-6.3-astra medium priority
arena runners: claudeAgent/claude-fable-5-2 high standard, claudeAgent/claude-opus-5-5 high fast, antigravity/gemini-4-neon xhigh standard, codex/gpt-6.3-astra high priority
interrogate reviewers: claudeAgent/claude-fable-5-2 high standard, claudeAgent/claude-opus-5-5 high fast, antigravity/gemini-4-neon xhigh standard, codex/gpt-6.3-astra high priority
one-way door seat: grok/grok-4.7 high standard
arena cross-judge pool: claudeAgent/claude-opus-5-5 high fast, antigravity/gemini-4-neon xhigh standard, codex/gpt-6.3-astra high priority
