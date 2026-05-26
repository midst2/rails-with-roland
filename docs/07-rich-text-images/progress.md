---
branch: 07-rich-text-images
type: progress
student: work.amiryunuh@gmail.com
---

# Progress — Rich Text + Images

## Student Progress

### Amir (work.amiryunuh@gmail.com)

**Checkpoint 1 (Green) — How many commands? What was created?**
- [x] Pass (with correction)
- Initial answer: "one command" — close but not exact
- Corrected to: 2 commands (install + migrate), created Trix JS, CSS, view partials, 2 migrations
- Notes: Needed one prompt to expand the answer. Got there correctly.

**Checkpoint 2 (Yellow) — What tables did Active Storage create?**
- [x] Pass (with guidance)
- Initial answer: "handling text storing and image storing" — too vague
- Final answer: Understood the 4 tables after explanation (blobs, attachments, variant_records, action_text_rich_texts)
- Key connection made: active_storage_attachments = join table, same as post_tags
- Notes: Knew the join table concept, just needed the specific table names

**Checkpoint 3 (Red) — What would you need in React/Next.js?**
- [x] Pass
- Answer: "Firebase on everything" — pragmatic answer, acknowledged complexity
- Key insight: Even with Firebase, still need rich text editor library + config
- Notes: Made a valid architectural point about React's client-side strengths

**Issues Encountered (not in guide)**
- Missing libvips: `brew install vips` required for image processing
- `image_tag @post.cover_image` not rendering correctly — fixed with `url_for(@post.cover_image)`
- multipart: true required on form_with for file uploads
- post_params needed `.tap { |p| p.delete(:cover_image) if p[:cover_image].blank? }` to prevent clearing attachment on edit

**Branch Summary**
- [x] Action Text installed (`rails action_text:install`)
- [x] Active Storage tables created
- [x] Post model: has_rich_text :body, has_one_attached :cover_image
- [x] Form: rich_text_area :body, file_field :cover_image
- [x] Params: :cover_image permitted + blank guard
- [x] Show page: image displays correctly
- [x] Full CRUD works (create, edit, publish all preserve image)
- [x] libvips installed via brew
- Status: Completed
