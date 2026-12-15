# One Round at the River — Kling 4.5 Preview

![The riverbank fight](river-poster.jpg)

https://github.com/user-attachments/assets/e8216997-765e-453f-8fdd-7c1aa60182a3

The finished film is 1920×1080, 24fps, 17.083 seconds, 22.83 MiB, with Japanese voices and English subtitles. The MP4 is hosted as a GitHub attachment and excluded from Git history; this showcase retains its poster and provenance.

This variant demonstrates the optional Kling workflow. **Happy WAN remains the default for action and other footage**, with MiniMax H3 Max for static dialogue.

## How it was made

Four action shots were generated with `kling/v4.5-preview/image-to-video` at 480p. Each resulting `draft_id` was then sent to **`kling/v4.5-preview/draft-to-video`**. The native conversions preserve the fresh drafts' performances; no external video upscaler was used in this film.

| Action | Generated duration | Edited frames at 24fps | Edit |
| --- | --- | --- | --- |
| Run | 3s | 36 | First 60 source frames retimed to 36 |
| Exchange | 5s | 84 | First 108 source frames retimed to 84 |
| Finishing punch | 3s | 14 | Skip 12 frames, then use 14; contact near 10.083s in the film |
| Fall | 3s | 36 | First 36 source frames |

The two opening panel performances and two closing dialogue shots use **MiniMax H3 Max at 1080P**, guided by the original voices separated with Demucs. The opening panels are joined with a diagonal mask. The original soundtrack is copied without re-encoding; its encoded audio packet hash matches exactly. Subtitles and fades are rendered locally.

Kling's raw conversions returned 1888×1072 at 24fps, conformed to 1920×1080 in the final edit. The full timeline is 410 frames. The public [provenance record](provenance.json) contains the endpoints, request IDs, media properties, edits and file hashes; it excludes reusable draft IDs, temporary media URLs and local paths.

The user explicitly authorized generating fresh action drafts and converting them. By default, the workflow requests a separate Yes/No after footage review. Native conversion must happen before the provider's actual returned expiry; these drafts had approximately one hour of validity. Fresh IDs were used because the earlier drafts had expired.

## Use the workflow

See the [Kling command guide](../../../skills/make-an-anime/references/kling.md) and the [riverbank example variant](../../../skills/make-an-anime/examples/03-riverbank-bout/kling.md). Keep dialogue on `auto` or `h3`, and set `model: kling` only on the selected action shots. The original [story and production files](../../../skills/make-an-anime/examples/03-riverbank-bout) remain available.

Generation is stochastic: a new render will not reproduce this exact performance, and its punch cut must be inspected again. Review evidence for this export consists of draft/full frame boards, denser impact samples, exact frame counts, matching native-conversion IDs and an unchanged audio hash. Audible playback and precise dialogue phoneme alignment were not independently verified by the assistant.
