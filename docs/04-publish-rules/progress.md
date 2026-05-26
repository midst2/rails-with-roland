---
branch: 04-publish-rules
student: work.amiryunuh@gmail.com
status: completed
---

# Progress: 04-publish-rules

## Student Progress

### Amir (work.amiryunuh@gmail.com)

**Checkpoint 1 (Green): Where Do Business Rules Live?**
- [x] Pass
- Answer: Model (validations, not controller)
- Explained: "Rules enforced everywhere, not just UI"
- Notes: Understood the principle "business logic belongs in the model" correctly.

**Checkpoint 2 (Yellow): Test-First Meaning**
- [x] Pass
- Understood: Write failing test first, then code to make it pass
- Notes: Got the red-green-refactor cycle immediately.

**Checkpoint 3 (Red): changed? vs published_changed?**
- [x] Pass (with explanation needed)
- Initial confusion: "published change again I didnt follow", "wdf"
- Clarification needed: Concrete example — "You edit title of published post"
  - published? = true
  - changed? = true
  - published_changed? = false
  - Result: BLOCK edit
- Final understanding: Prevents editing published posts but allows publishing drafts
- Notes: Complex logic, needed concrete walkthrough but understood after example.

**Challenge: Write Test**
- [x] Completed
- Test: "draft post can be edited, published post cannot"
- Hints: None needed (test was provided in guide)
- Test passes: Yes

**Branch Summary**
- [x] Post model: validates :published, presence validations
- [x] Post model: cannot_edit_once_published validation with `changed? && !published_changed?` logic
- [x] Tests written for draft/published behavior
- [x] All 3 checkpoints passed (CP3 with explanation)
- Status: Completed
- Independence: 80% — struggled with the triple-condition logic but got there
- Understanding: Strong once concrete example was provided
