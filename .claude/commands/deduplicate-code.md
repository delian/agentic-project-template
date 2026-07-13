---
description: Find and safely refactor duplicated/abstractable code across the whole repo (any language/infra), then update the lessons docs
---

Check every part of the code for code that could be deduplicated and abstracted and proceed with the deduplication in order to make minimize the surface area that could produce bugs. This should be done for every piece of the code, no matter of is it infrastructure, programming language as typescript, python, or even dockerfiles and docker-compose. Always make sure the changes are not breaking the application build and behavior. You are free to refactor the application and move code into modules, libraries during this session. You may run /bug-hunt command before deduplication to make sure bugs are double checked and do not affect the deduplication effort.
After the deduplication completes please update (following the CLAUDE.md and CLAUDE.local.md rules) lessons.md and lessons-summary.md with the lessons learned in order to prevent repeating the same duplications.
