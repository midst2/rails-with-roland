---
step: 08-team-survival
student: work.amiryunuh@gmail.com
status: completed
---

# Progress — Team Survival

## Student Progress

### Amir (work.amiryunuh@gmail.com)

**Checkpoint 1 (Green) — What does `rails db:migrate:status` show?**
- [x] Pass
- Answer: Correctly explained it shows migration status (UP/DOWN) for all migrations
- Notes: Understood immediately after running the command. Recognized UP = run, DOWN = not run.

**Checkpoint 2 (Yellow) — When can you delete a migration vs. when must you create a new one?**
- [x] Pass
- Initial answer: "remove the migration file or add to gitignore, create new migration to resolve it" — mostly correct but gitignore comment was wrong
- Corrected to: Delete only if not pushed yet. Create new if already pushed (golden rule).
- Notes: Understood the "iron rule" quickly after explanation with email analogy.

**Checkpoint 3 (Red) — Resolve a teammate's conflicting migration**
- [x] Pass (with guidance)
- Initial answer: "talk to friends, choose whether to accept incoming/denied/both" — on right track but incomplete
- Corrected to: Accept either version of schema.rb + `rails db:migrate` to regenerate it
- Notes: Understood conflict resolution conceptually, needed details on the `db:migrate` regeneration step

**Key Moments**
- Error: Credentials failure on branch switch — student remembered the fix pattern from earlier
- Error: Duplicate migration files (old March migrations lingering from previous branches)
- Error: PG::DuplicateTable — student correctly deleted old migration files
- Success: Practice migration (AddViewCountToPosts) created and ran successfully
- Success: Rollback worked, understood the cycle

**Branch Summary**
- [x] rails db:migrate:status understood
- [x] Practice migration created (AddViewCountToPosts)
- [x] Rollback tested and verified (migration went DOWN)
- [x] Golden rule learned: never edit/delete pushed migrations
- [x] schema.rb conflict resolution understood
- [x] All 3 checkpoints passed
- Status: Completed
- Independence: 80% — tried commands first, asked questions when needed

**Notes**
- No code changes needed for this step (it's about workflow, not code)
- Student showed strong error-reading skills — got valuable errors and learned from them
- Fatigue visible but motivation high ("push" request at end of step 06)
