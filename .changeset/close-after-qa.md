---
"mattpocock-skills": patch
---

The GitHub and GitLab tracker templates gain a "Close after QA" flag, on by default: commits and PRs reference issues with `Refs #N` instead of closing keywords, the issue gets a QA handover comment when work lands, and its checklist is ticked and the issue closed only once the build is verified. `implement` and `implement-spec` follow the flag.
