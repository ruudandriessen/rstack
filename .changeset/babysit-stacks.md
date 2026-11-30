---
"rstack": patch
---

babysit now retargets and rebases a stacked PR as soon as the PR below it merges, so no PR merges into another PR's branch. It uses gh-stack when installed.
