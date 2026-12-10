---
name: free-short-drama-production
description: Produce AI short dramas for free with a personal AI secretary dispatching specialist models — style-locked stills, per-image audit gates, first/last-frame video, color script, and asset archive discipline.
---

# Free Short Drama Production

A personal AI runs production as secretary: memory, dispatch,
verification, preliminary acceptance. The human writes the script and
is final judge. Specialist models do the generation.

## Pipeline
1. Script + storyboard cards (shot, dialogue, expression, camera move,
   segment tone) — required fields, no blanks.
2. Asset masters first: characters (face authority), props, dishes.
   One authority file per asset; superseded versions to an archive
   folder, never deleted, never two "finals".
3. Style lock: every generation brief carries the same STYLE LOCK
   block verbatim (rendering style, anti-drift negatives, character
   anchors, prop proportions, light-source rule). See
   references/style-lock.md.
4. Color script: warm light only from an in-frame source; same scene
   same color temperature; segment tone sentence in every brief.
5. Stills by role: the model best at faces draws heroines; another
   handles male lead, beasts, props, scenes, mixed frames.
6. Audit before delivery: per-image yes/no checklist, zoomed crops of
   connection points (tail roots, hands, ladle grip), diff against the
   master. Any hard fail = auto-reject and rework. The secretary never
   declares work "合格"; the human approves in the review folder.
7. Video: first/last-frame lock where the engine supports it; beats
   synced to dialogue; no-dialogue shots state no speech/subtitles;
   effects (breath, snow spray) go in the video prompt, not the still.
8. Filing: approved still and approved video sit side by side with the
   same name; rejected takes to archive; review folder holds only
   pending work.

## Continuity rules that save rework
- Gaze/facing must match the scene partner.
- Props the video must recognize must be visible in the first frame;
  do not force-add props a close-up would exclude.
- Modern shoes/clothing in a period piece = reject.
- Pupil color, hair style, expression default are character anchors;
  check at zoom every time.
- Small-in-frame figures go blurry; keep figure share large enough.
- Whole-person redraw beats repeated face point-fixes (they drift
  smooth/young).
