# koy-workflow

My personal way of working with Claude, as a plugin. You don't need to call anything by name; ordinary requests trigger it.

| When I… | It uses |
|---|---|
| dictate a rough job, or ask for a better prompt | `handoff` |
| say "make it better" or "make this a 9.5" | `round-two` |
| finish something people will see | `fresh-eyes`, with the `picky-critic` agent |
| say "fix this project" or "zoom out" | `overhaul` |

`rules.md` is loaded at the start of every Claude Code session. Chat on the web and phone gets the skills, but not `rules.md` or the critic agent.
