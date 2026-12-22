# Troubleshooting

| Situation | Action |
|---|---|
| Main video prompt disabled | With Lipsync HD enabled this is expected. Use Video Prompt in the Create Lipsync Audio dialog for movement, voice and emotion; use Actor 1 Script for words. |
| Duration control hidden | Set it before Lipsync HD if available; confirm what the downstream dialog and final clip actually use. |
| Prompt changed | Review the visible image and reference; v4 can rewrite prompts. |
| Image has extra hand or faulty grip | Correct the scene pose and support, regenerate within the original limits, inspect the full image again. |
| Unknown generation state | Check existing jobs and library before retrying; do not duplicate pending work. |
| Audio and video drift | Keep paired layers together and verify their start and end after every trim. |
| Export queued | Wait and verify completion; report queued if still pending. |

The original playbook's detailed recovery limits apply.
