---
name: cloud-ffmpeg-video-pipeline
description: Process videos in the cloud with FFmpeg through the Field Drifter Apify Actor. Make vertical 9:16 video for Shorts, Reels and TikTok, burn in SRT or ASS captions, add a logo watermark, join, trim or compress clips, mix audio, and extract MP3, WAV, thumbnails or GIFs. Use when the user wants to convert, resize, caption, watermark or edit a video file without installing FFmpeg.
license: MIT
compatibility: Needs the hosted Apify MCP server connected to field_drifter/cloud-ffmpeg-video-pipeline, or an Apify API token for the Apify API. Input videos must be reachable by direct or presigned HTTP(S) URL, or stored in an Apify key-value store.
metadata:
  author: Field Drifter
  actor: field_drifter/cloud-ffmpeg-video-pipeline
  mcp-tool: field_drifter--cloud-ffmpeg-video-pipeline
---

# Cloud FFmpeg video pipeline

Runs the Apify Actor [Cloud FFmpeg Video Converter](https://apify.com/field_drifter/cloud-ffmpeg-video-pipeline). It processes video files the user provides and saves the result to the run's key-value store. It does not download videos from YouTube, TikTok, Instagram or other websites.

## Connect

MCP server URL:

```text
https://mcp.apify.com?tools=field_drifter/cloud-ffmpeg-video-pipeline
```

The Actor is exposed as the tool `field_drifter--cloud-ffmpeg-video-pipeline`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`. Client configs are in the repository README. Official MCP Registry ID: `io.github.field-drifter/cloud-ffmpeg-video-pipeline`.

## Operations

| `operation` | What it does | Main inputs |
|---|---|---|
| `resize_crop` (default) | Converts to `9:16` (1080x1920), `16:9`, `1:1`, `4:5` or `custom` | `aspectRatio`, `fitMode` (`crop`, `pad`, `blur_bg`), `width`, `height`, `padColor` |
| `concat` | Joins 2 to 20 clips in order, normalizing mixed formats | `videoUrls`, `width`, `height`, `fps`, `fitMode` |
| `burn_subtitles` | Burns SRT or ASS captions, including Chinese, Japanese, Korean and emoji | `subtitlesText` or `subtitlesUrl`, `subtitleFormat`, `subtitleStyle` (`clean_bottom`, `tiktok_bold`, `top_bar`, `custom`), `customSubtitleStyle` |
| `watermark` | Overlays a PNG or WebP logo | `watermarkUrl`, `position`, `opacity` (0.05-1), `scalePercent` (5-60), `marginPx` |
| `mix_audio` | Mixes or replaces the audio track | `audioUrl`, `originalVolume`, `audioVolume`, `loopAudio`, `fadeOutSec` |
| `trim_compress` | Trims and re-encodes to web H.264 | `startSec`, `endSec` or `durationSec`, `crf` (18-35), `preset` (`veryfast`, `fast`) |
| `extract_audio` | Extracts audio | `audioFormat` (`mp3`, `wav`, `aac`), `whisperReady` (16 kHz mono WAV) |
| `thumbnail` | Saves one cover frame | `timestampSec`, `outputFormat` (`jpg`, `png`, `webp`), `width`, `height` |
| `to_gif` | Makes an animated GIF, up to 30 seconds | `startSec`, `durationSec`, `fps`, `width` |
| `pipeline` | Runs up to 10 steps in one run and saves one final file | `steps` |

Other inputs: `videoUrl` (direct or presigned HTTP(S) URL, or `kvs://<key>`), `outputFilename`, `kvStoreId` and `kvRecordKey` (read the input from a key-value store), `inputAuthHeader` (secret) and `inputHeaders` (sent only to the primary input video on the same origin).

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `operation` | string | `"resize_crop"` | `concat`, `burn_subtitles`, `watermark`, `resize_crop`, `mix_audio`, `trim_compress`, `extract_audio`, `thumbnail`, `to_gif`, `pipeline` |
| `videoUrl` | string | none | Direct or presigned HTTP(S) media URL, or `kvs://<key>`, `kvs://<storeId>/<key>`, `apify://kv/<storeId>/<key>`. A signed key-value record URL (`...?signature=...`) can read from another private store |
| `videoUrls` | array of strings | none | 2 to 20 clips for `concat`, in order |
| `steps` | array | none | Up to 10 steps for `pipeline`. Each step has `operation` and that operation's inputs; step N output feeds step N+1. The source is the top-level `videoUrl`, or the first step's `videoUrl` / `videoUrls` |
| `aspectRatio` | string | `"9:16"` | `9:16`, `16:9`, `1:1`, `4:5`, `custom` |
| `fitMode` | string | `"crop"` | `crop`, `pad`, `blur_bg` |
| `width` | integer | none | 64 to 3840. Custom size, `concat`, `thumbnail`, `to_gif` (480 default for GIF) |
| `height` | integer | none | 64 to 3840 |
| `fps` | number | none | 1 to 120. Default 30 for `concat`, 10 for `to_gif` (max 30) |
| `padColor` | string | `"black"` | Pad color, for example `white` or `#111111` |
| `subtitlesText` | string | none | Inline SRT or ASS text |
| `subtitlesUrl` | string | none | HTTP(S) or `kvs://` URL of an .srt or .ass file |
| `subtitleFormat` | string | `"auto"` | `auto`, `srt`, `ass` |
| `subtitleStyle` | string | `"clean_bottom"` | `clean_bottom`, `tiktok_bold`, `top_bar`, `custom` |
| `customSubtitleStyle` | object | none | ASS style overrides when `subtitleStyle` is `custom`: `fontName`, `fontSize`, `primaryColor`, `outlineColor`, `outline`, `marginV`, `alignment`, `bold` |
| `watermarkUrl` | string | none | HTTP(S) or `kvs://` URL of a transparent PNG or WebP logo |
| `position` | string | `"bottom-right"` | `top-left`, `top-right`, `bottom-left`, `bottom-right`, `center` |
| `opacity` | number | `0.85` | 0.05 to 1 |
| `scalePercent` | number | `18` | Logo width as % of video width, 5 to 60 |
| `marginPx` | integer | `24` | 0 to 400 |
| `audioUrl` | string | none | MP3, WAV, AAC or M4A track for `mix_audio` |
| `originalVolume` | number | `1` | 0 to 2. `0` replaces the original audio |
| `audioVolume` | number | `0.4` | 0 to 2 |
| `loopAudio` | boolean | `true` | Loop the added track to the video length |
| `fadeOutSec` | number | `0` | 0 to 60 |
| `startSec` | number | `0` | Trim or GIF start |
| `endSec` | number | none | Trim end, ignored if `durationSec` is set |
| `durationSec` | number | none | Length from `startSec`. GIF max 30 s |
| `crf` | integer | `23` | 18 to 35, lower is higher quality |
| `preset` | string | `"veryfast"` | `veryfast`, `fast` |
| `audioFormat` | string | `"mp3"` | `mp3`, `wav`, `aac` |
| `whisperReady` | boolean | `false` | 16 kHz mono 16-bit PCM WAV |
| `outputFilename` | string | none | Key of the saved file. If empty, the file is saved as `output.<ext>` |
| `kvStoreId` | string | none | Key-value store to read the input from with `kvRecordKey` |
| `kvRecordKey` | string | none | Key of a video in a key-value store, used instead of `videoUrl` |
| `timestampSec` | number | none | Thumbnail time. Default 1 s, falls back if the clip is shorter |
| `outputFormat` | string | `"jpg"` | `jpg`, `png`, `webp` |
| `inputAuthHeader` | string (secret) | none | Authorization header for a private input video on the same origin |
| `inputHeaders` | object | none | Other headers for a private input video on the same origin. Prefer `inputAuthHeader` for tokens |

Limits: input clips up to 15 minutes each, up to 8K resolution, files up to 2 GB. Short clips up to 3 minutes, 500 MB and 1080p pay only the base price; longer, larger or higher-resolution inputs add extra charges shown on the Store page.

## How to run

1. Get a direct or presigned URL for the user's video. If the user only has a page link from a video site, ask for the file or a direct link instead.
2. Pick the operation from the Operations table. For several edits in a row (for example resize, then captions, then watermark), use `pipeline` with `steps` so it is one run and one output file.
3. Set `outputFilename` if the user wants a specific name.
4. Call the Actor tool. If the run is still going, check it with `get-actor-run`.
5. Read `outputUrl` from the dataset row or from the `OUTPUT` record and give it to the user. Tell them the link is temporary: Apify deletes the run's unnamed storage after the account's retention period, so they should save the file if they need to keep it.

## Example prompts

- "Turn this clip into a vertical 9:16 Short with a blurred background: https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4"
- "Burn these captions into the video in the bold TikTok style and add our logo top right."
- "Extract a Whisper-ready WAV from this interview recording."

Vertical video with a blurred background:

```json
{
  "operation": "resize_crop",
  "videoUrl": "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4",
  "aspectRatio": "9:16",
  "fitMode": "blur_bg",
  "outputFilename": "short.mp4"
}
```

Multi-step Short in one run:

```json
{
  "operation": "pipeline",
  "outputFilename": "short-final.mp4",
  "steps": [
    {
      "operation": "resize_crop",
      "videoUrl": "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4",
      "aspectRatio": "9:16",
      "fitMode": "blur_bg"
    },
    {
      "operation": "burn_subtitles",
      "subtitleStyle": "tiktok_bold",
      "subtitlesText": "1\n00:00:00,000 --> 00:00:02,500\nThree steps to ship faster"
    },
    {
      "operation": "watermark",
      "watermarkUrl": "https://interactive-examples.mdn.mozilla.net/media/examples/mdn-info.png",
      "position": "top-right",
      "opacity": 0.8
    }
  ]
}
```

Whisper-ready audio:

```json
{
  "operation": "extract_audio",
  "videoUrl": "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4",
  "whisperReady": true,
  "outputFilename": "interview-whisper.wav"
}
```

## Output

The processed file is saved in the run's default key-value store under `outputFilename` (default `output.mp4`, `output.mp3`, `output.wav`, `output.aac`, `output.jpg`, `output.png`, `output.webp` or `output.gif`).

The dataset row and the `OUTPUT` record hold: `operation`, `status`, `outputKey`, `outputUrl` (signed link), `contentType`, `sizeBytes`, `durationSec`, `width`, `height`, `fps`, `hasAudio`, `videoCodec`, `audioCodec`, `stepsExecuted`, `processingMs`. `OUTPUT` also holds `charges`: `currency`, `events`, `startUsd`, `processingUsd`, `totalUsd`. Charges are written only to `OUTPUT`, not to the dataset.

A failed run writes `OUTPUT` with `ok: false`, `status: "failed"`, `reason` (`cost_cap` or `failed`), `error` and `charges`.

## Troubleshooting

- **Input URL cannot be fetched**: the URL must be a direct media file over http or https. Private network and localhost addresses are refused.
- **File in another private key-value store**: the Actor runs with limited permissions. Pass that record's signed URL (`...?signature=...`) in `videoUrl`.
- **Run stopped by the cost cap**: `reason` is `cost_cap`. The maximum charge per run is below the price of this job. Raise it or use a shorter input.
- **Private input needs a token**: put it in `inputAuthHeader`, which is masked as a secret.
- **Captions show boxes**: the Actor bundles fonts with CJK and emoji fallbacks. If text still looks wrong, check that the subtitle file is valid SRT or ASS.
