---
branch: 03-auth
student: work.amiryunuh@gmail.com
status: completed
---

# Progress: 03-auth — Who Posted This?

## Student Progress

### Amir (work.amiryunuh@gmail.com)

**Checkpoint 1 (Green): belongs_to Meaning**
- [x] Pass
- Explained: "Post belongs to User means post has a user_id foreign key"
- Understood: Foreign key column stores the relationship
- Notes: Grasped the database-level concept immediately.

**Checkpoint 2 (Yellow): dependent :destroy**
- [x] Pass
- Correct answer: When user is deleted, destroy all their posts
- Knew alternative: :nullify (set posts.user_id to nil instead)
- Notes: Understood both cascade delete and nullify patterns.

**Checkpoint 3 (Red): before_action**
- [x] Pass
- Explained except clause: "authenticate_user! needed everywhere except index and show"
- Notes: Understood why index and show can be public, create/edit/update/destroy need auth.

**Key Moments**
- First time wiring models together (belongs_to relationship)
- Added Devise gem and generated User model
- Used current_user in controller
- Saw ActiveRecord associations work in console

**Branch Summary**
- [x] Devise installed and User model generated
- [x] Post model: belongs_to :user
- [x] User model: has_many :posts, dependent: :destroy
- [x] Posts controller: authenticate_user! before_action with except
- [x] Posts create: current_user.posts.build(params)
- [x] All 3 checkpoints passed
- Status: Completed
- Independence: 90% — mostly self-directed, asked for clarification on dependent options
