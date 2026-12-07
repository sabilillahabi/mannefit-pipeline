# Production workflow and operating gates V1

Status: documented requirements only. No code or tests executed.

## Intake protocol (required)
On a new request, identify channel/date, reuse already provided inputs and ask only for missing mandatory items. Do not assume unreadable links or omit instructions. Request 5-10 affiliate product links from founder, clarify whether pool is per account or shared, and ask for preferred music links or permission to auto-select commercially cleared tracks. Optional themes, priorities, performance and special instructions. Default roster, schedules and style come from approved docs. Validate access, variants, references, rights and account eligibility. If mandatory input is missing, ambiguous or contradictory, stop before expensive generation and request resolution. Read back scope and batch plan for founder approval. No repeated approvals for each minor production step after brief approval; escalate blockers, material deviations and cost or quality changes.

## Production sequence
1. Intake and validation: source IDs, seller URL, variant, accessible photos, size chart if sizing information used, available stock, permission, audio reference and commercial usage. Preserve source evidence and distinguish complementary non-affiliate clothing.
2. Daily editorial plan: eight distinct concepts per requested account with scheduled model, format A-E, product mapping, outfit composition and performance. Reuse products when meaningful; avoid nearly identical final outputs. Founder approves batch.
3. Music/beat and storyboard lock: selected track segment, rights, tempo, timeline, pose and outfit transitions, camera/shot coverage, studio/outdoor stage, expression choices and thumbnail concept. Plan platform audio adaptations if necessary.
4. 3D blocking: validated character/rig/studio references, scale, camera, choreography, prop contact and realistic pose. Save reusable assets, not forced identical videos.
5. AI generation and assembly: outfit variants, motion, beat-matched edits, SFX, minimal overlay, conditional detail shots, clean master and platform-specific output. No hallucinated product features, no clothing morphing, no unwanted identity shift. TTS/subtitles only if spoken format is used.
6. QC and package: inspect actual final files; validate links and platform rules again; prepare visual-first thumbnail, selected cover timestamp, caption, disclosure, metadata and publish.md.
7. Founder final approval and manual publishing; record URLs, actual time and market metrics. Automated publishing is out of scope.

## Three-layer QC
Technical: playable output; correct dimensions/aspect and intended frame rate; no accidental freezes, black frames, bad joins, unintended clipping or audio sync mismatch; music/SFX balance; overlay readability; correct files. Creative: actual character face/body/joints, studio and signage, garment/product accuracy against source, variant/link mapping, performance and contact, intended surprise, expression count <=3, continuity, modest coverage, no excessive promotional elements, distinct styling value, thumbnail fidelity. Independent reviewer records severity, output ID, evidence/timestamp and required fixes; bind PASS to final output hash and approved brief version. Missing QC, missing material continuity data, pending review or unresolved fixes block publishing. Changed output invalidates affected approvals. Market: views, retention, completion, rewatch, comments, product clicks, conversions, approved commissions, production time/cost, platform/time slot; post-publication, NOT_EVALUATED does not block initial publishing. No fabricated metrics.

## Delivery
For each content ID: final video, clean master where relevant, cover image and candidate frame timestamp, product manifest (IDs, variants, URLs, outfit/shot mapping), rights record, QC report, publish.md. Suggested status sequence: PRODUCED -> QC_PASSED -> PUBLISH_READY -> APPROVED -> PUBLISHED -> MARKET_REVIEWED. No publish-ready without metadata and thumbnail/cover. Store heavy assets outside Git when appropriate; version references/manifests, never credentials or tokens.

## Minimum implementation milestones (proposed)
- First: use approved Arka/Naya benchmark, create consistent masters/rigs, controlled miniature vs human-scale tests, then validate Ara hijab.
- Pilot two videos with three looks each, product accuracy, one dance and one non-dance performance, reliable music sync and intentional outfit transitions, complete publish package. Use approved real product pool and source rights. Verify actual outputs independently, not just unit tests.
- Expand remaining roster, reusable performance/studio templates and sports test. Do not require huge libraries or publishing integrations before first useful pilot.
- Measure actual generation quotas, time, retries, product QA and total lead time. Prove 8/account/day progressively within free resources and platform limits; no quality reduction or paid service without founder approval. Maintain a one-day buffer if feasible; recheck stock/links.
- Record decisions, unresolved assumptions and evidence. Use existing verified components only; no changes to horror-pipeline or PCHKM, no new work assignment implied. Aboy remains focused on current R&D until founder activates this project.
