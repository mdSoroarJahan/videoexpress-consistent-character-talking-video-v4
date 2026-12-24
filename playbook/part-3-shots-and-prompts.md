# Playbook part 3 of 4

#### Construct the image prompt before every generation

Use this order: **verbatim character bible + verbatim PROP ANCHOR line(s) for props in the scene + natural opening expression + one stable pose + framing
+ object size, orientation, and support when relevant**. Write a single coherent
still image, not a sequence of movements. Resolve conflicting instructions before
submitting. Keep these additions outside the frozen character bible.

- Begin with a relaxed, attentive expression and a simple, physically plausible
  posture; express the intended emotion during the corresponding spoken words.
  Use one clear gesture; do not ask the same hand to
  hold a device, point, and touch the face at once. Identify hands from the
  character's perspective, not the viewer's.
- When hands matter, assign each visible hand a clear role, describe relaxed elbow
  and wrist alignment, and leave enough space in the composition to inspect the
  whole hand and its contact with the object. Prefer a clear waist-up view for
  a handheld demonstration. Avoid extreme foreshortening, crossed arms, and
  complicated overlapping fingers unless the scene specifically needs them.
- Define a prop concretely: its type, size relative to the torso or hand,
  orientation, which surface faces the camera, and where its weight is supported.
  Use two hands or an appropriate resting surface for a large or heavy object.
  Specify the contact points appropriate to that object; do not reuse a generic
  grip for every prop. If one hand gestures, the remaining support must still make
  sense. Keep the face unobstructed for the talking performance.
- Use concise positive descriptions such as "relaxed wrists aligned with the
  forearms" and "fingers naturally curled around the handle." Add only relevant
  exclusions, such as "no duplicated hands or fingers passing through the device."
  Avoid long repetitive negative lists and claims that words such as "perfect
  anatomy" guarantee success. Preserve the character's intended anatomy; natural
  occlusion does not require every finger or limb to be visible.
- Keep action and camera movement in the video direction compatible with the
  still pose. For a supported device, request subtle head and facial movement
  while the grip remains steady; do not also request vigorous hand gestures.
- When automatic prompt enhancement is available, prefer it off for these
  deliberately specified prompts. The app may still rewrite the image prompt and image-to-video direction, so verify the exposed text and the result. If the product exposes enhanced text, review it
  for changes to identity, pose, framing, or grip before submitting. If enhancement
  cannot be controlled or reviewed, record that limitation and judge the actual
  output using the image checkpoint; do not assume the wording was preserved.

Example for a lightweight tablet (adapt the object and spoken performance to the scene):

"<ENTIRE BIBLE VERBATIM> One person, relaxed attentive expression, looking at the camera in an
eye-level waist-up view. She holds a tablet approximately the width of her torso
in landscape orientation at lower-chest height, screen facing the camera below
her face. Both elbows are comfortably bent close to her body. Each hand supports
one lower corner, fingers curled behind the tablet and thumbs resting lightly
along the front bezel. Wrists align naturally with the forearms. Both hands and
the complete tablet fit inside the frame, with believable contact and scale;
no duplicated hands or fingers passing through the tablet."

Before submitting, check that the pose is possible, the prompt gives each hand
only one compatible job, and the framing accommodates the intended interaction.
Do this automatically without a routine customer approval pause. This prompt
review reduces ambiguity; the generated image must still pass visual inspection.

V4 prompt direction: preserve this workflow's Human image type and the full character bible, emotion, hand/prop guidance, and per-image inspection. Write the scene image as one coherent starting pose with clear light and natural texture. The v4 app may rewrite submitted wording; inspect the result and keep the reference and bible stable. In the Video Prompt available for Lipsync HD, use one flowing present-tense paragraph: begin with the supplied image as the opening frame, paste the frozen VOICE ANCHOR verbatim, then this scene's emotional delivery, then the verbatim PROP ANCHOR line for any visible prop, then direct one compatible action and a steady camera. Start with a natural, relaxed expression; change facial expression during the relevant spoken words. Keep the face sharp, preserve the outfit, background landmarks, light and any prop grip, and state sound/ambience. If a scene needs a second shot, describe a motivated hard cut in prose; do not use timestamped shot blocks. Keep the spoken words exclusively in Actor 1 Script, even though other VideoExpress workflows put dialogue in the motion prompt. These recommendations are based on v4 notes and UI inspection; the Lipsync HD dialog and eight-second behavior require a live v4 test.

For each scene, in story order:

1. Set the requested eight seconds using Advanced Mode and Manual Video Length when
   available, before enabling Lipsync HD, which hides those controls in the inspected v4 dialog. Verify the duration offered by the Lipsync flow and the actual returned duration; do not claim eight seconds was applied if it cannot be confirmed.
2. Verify Vertical 9:16, Human, the primary reference, Use Consistent Character,
   Lipsync HD, and public-gallery sharing off.
3. Construct and review Image Prompt using the guidance above, including the
   complete bible and this scene's natural opening expression, pose, framing, and object interaction.
   Where enabled, fill Video and Audio Prompt with camera, mood, movement, and the
   consistent voice/accent direction. If Lipsync HD disables it, provide these in
   the next dialog's Video Prompt. Put no spoken dialogue in either prompt field.
4. Create the scene image within the agreed count. Apply the image checkpoint below
   after each generation and correction, before selecting an image for video.
   Explicitly select this scene's passing image in the carousel. Verify selection and that
   Create Video is enabled; accumulated carousel items may belong to other scenes.
   Save the selected passing image to the product library for recovery before
   continuing. Verify the save; check the library before retrying a timed-out save.
5. Recheck public-gallery sharing off, then use the visible Create Video control.
   In the Create Lipsync Audio dialog, its Video Prompt identifies the actor and
   directs emotional delivery, without quoting the spoken line. Examples:
   "Actor 1 is the man in the green sweater. He starts attentive; as he speaks,
   his expression gradually brightens with the meaning of the line. Keep his
   clothing, the background and lighting unchanged; the camera stays steady."
6. Enter the spoken line only in Actor 1 Script, under 100 characters including
   spaces and punctuation. Count it, and check the visible total. Do not use Add
   Actor 2 for this single-character workflow. Scope each action to the visible
   dialog because similarly named fields may exist behind it.
7. Click Create in that dialog once. Record scene number, dialogue, selected image,
   and any visible job identifier/status in supported project notes.
8. Check progress roughly every 30 seconds; images may be checked more frequently.
   Respect the active dialog's concurrency limits. A timeout does not prove failure:
   inspect existing jobs before resubmitting. Follow the bounded recovery below.
9. Review the entire completed clip inside VideoExpress, pausing through movement
   to check both arms and hands, their connections, and any changing object grip.
   A passed source image does not establish a passed video. Reject duplicated or
   appearing/disappearing limbs; record any parts of playback not verified.
   Inspect the completed clip for character consistency, clothing, hands, mouth
   movement, framing, fixed background landmarks and lighting; check whether facial
   expression develops with the spoken words. Listen for the intended speech and delivery when audio
   review is supported. Verify lip-sync using audiovisual playback. A closed mouth
   during speech calls for checking dialogue placement, not assuming a cause.
10. Correct only affected scenes within the retry and batch limits. Preserve previous
    successful outputs. Save the project after each completed group of scenes.

### Image checkpoint — before saving a reference or creating a video

This is an automatic visual review by the agent, not a routine customer approval
pause. Inspect the actual image inside VideoExpress using Image Preview, View at
full size, and the product's zoom/pan controls. Check the whole composition and
enlarge the face, hands, joints, and object-contact areas as needed. Do not download
reference or scene images just for quality inspection. Save Image means saving to
the product library when needed, not downloading a local inspection copy. The final
MP4 download remains part of delivery. Do not pass an image from its prompt,
thumbnail, or completed status alone. Apply this
check after every reference or scene image generation, including replacements.
Inspect every candidate proposed for use; unused candidates need not be reviewed.

- Character continuity: compare the face, apparent age, hair, build, outfit details,
  background landmarks and lighting against the chosen reference,
  character bible and approved scene image; check framing and opening expression
  against the previous clip's ending when that ending was actually reviewed.
- Visible anatomy: check for extra, duplicated, missing, fused, or disconnected
  limbs; unnatural shoulders, elbows, wrists, joints, proportions, and posture.
  Assess what is visible: a naturally hidden or cropped limb is not a missing limb.
  Do not require every character to have identical anatomy or body proportions.
- Hands: inspect visible fingers, thumbs, palms, and wrist connections for fused
  or extra digits, duplication, implausible bending, and disconnected contact.
  Do not demand five visible fingers when some are naturally occluded.
  Before examining fingers, count all visible hands across the whole composition
  and trace each to its wrist, elbow, and shoulder. Check the chest, waist, sides,
  and frame edges for a stray hand; a plausible close-up of one hand is not a pass
  for the whole body. Record which hands are visible, occluded, or cropped.
- Prop consistency: compare every anchored prop with its PROP ANCHOR line and
  prop reference image: same colour, material, shape, size and distinctive marks.
  A prop that changes colour or shape between scenes is a mismatch; regenerate
  within the existing limits.
- Object interaction: check the object's size and orientation, plausible finger
  placement and grip, contact and occlusion, and support appropriate to its apparent
  weight. Reject a large device floating above a hand, fingers passing through it,
  a palm facing an impossible direction, or a grip that cannot support the pose.
- Whole image: check facial distortion, merged body/object edges, unintended extra
  people, and framing that hides an interaction essential to understanding the scene.

Record pass, fail, or not verified with a brief observation for the reference and
each selected scene image. If detail is too small, enlarge it; if it remains
unclear, mark it not verified. Do not claim anatomically perfect output: this check
establishes that no visible defect was found at the available inspection quality.
If visual inspection is unavailable, preserve progress and report the limitation
instead of automatically sending an unverified image to video generation.

For a failed candidate, choose an already-generated passing alternative first.
Otherwise regenerate only the affected image within the replacement and batch
limits. Keep the character bible and voice direction unchanged; refine only the
scene's action/pose/object-interaction clause to address the observed defect.
For example, specify a natural two-handed grip on the device's lower side edges,
thumbs on its front edges and fingers supporting it from behind, with relaxed,
aligned wrists. Choose directions appropriate to the actual object and pose;
do not add unrelated anatomy instructions or change the intended scene meaning.
Inspect the replacement again. Preserve successful prior images and do not select
a known defective image merely because its Create Video button is enabled.

Only passing images proceed to video generation. The completed video still needs
the separate visual and audiovisual checks in Step 4: animation can introduce new
defects even when its source image passed.


END OF PART
