---
branch: 05-comments
student: work.amiryunuh@gmail.com
status: completed
---

# Progress: 05-comments

## Student Progress

### Amir (work.amiryunuh@gmail.com)

**Checkpoint 1 (Green): belongs_to in DB**
- [x] Pass
- Mentioned: post_id foreign key column (Comment table)
- Mentioned: user_id foreign key column (Comment table)
- Notes: Understood that each comment needs TWO foreign keys to connect to posts and users.

**Checkpoint 2 (Yellow): Why Remove Routes**
- [x] Pass
- Understood: Defense in depth — hiding dangerous routes (edit, update) from the UI
- Notes: Recognized that security is layered; removing routes is just one layer.

**Checkpoint 3 (Red): dependent :destroy**
- [x] Pass
- Answer: Delete associated comments when post or user is deleted
- Understood relationships: Post has_many :comments, dependent: :destroy
- Notes: Remembered pattern from previous branches.

**Challenge: Write Test**
- [x] Completed independently
- Test: Comments association and behavior
- Hints: None needed
- Test passes: Yes

**Key Moments**
- First time working with two foreign keys on one model
- Added edit/update routes to show route list for first time
- Understood that edit and update were dangerous without proper authorization
- Saw comments display in post show page

**Branch Summary**
- [x] Comment model created with post:references, user:references
- [x] Comment model: belongs_to :post, :user
- [x] Post model: has_many :comments, dependent: :destroy
- [x] User model: has_many :comments, dependent: :destroy
- [x] Comments controller: except [:edit, :update] (routes hidden)
- [x] Form and display in post show page
- [x] All 3 checkpoints passed
- Status: Completed
- Independence: 90% — mostly independent, good understanding of patterns
- Notes: Showed growth from earlier branches — applied concepts to new problems
