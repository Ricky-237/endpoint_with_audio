# RunPod Wan Video Endpoint With Audio

Endpoint equivalent to `wlsdml1114/generate_video`, with extra audio support.

It keeps the original behavior:

- start image: `image_base64`, `image_url`, or `image_path`
- optional end image: `end_image_base64`, `end_image_url`, or `end_image_path`
- Wan/ComfyUI video generation
- output video as base64 in `video`

It adds:

- `last_image_base64`, `last_image_url`, `last_image_path` aliases
- generated voice from `narration_text`
- multiple character voices from `voice_lines`
- optional supplied voice/music/sound tracks
- optional external generated audio hook via `AUDIOGEN_CMD`
- final muxed MP4 with audio

## Minimal Payload

```json
{
  "input": {
    "image_base64": "...",
    "end_image_base64": "...",
    "prompt": "high quality 3D animated family film style, two children enter a glowing forest",
    "width": 480,
    "height": 832,
    "length": 81,
    "steps": 10,
    "seed": 42,
    "cfg": 2.0,
    "context_overlap": 48
  }
}
```

When an end image is present, the handler uses `/new_Wan22_flf2v_api.json`. Otherwise it uses `/new_Wan22_api.json`.

## Voice From Text

```json
{
  "input": {
    "image_base64": "...",
    "end_image_base64": "...",
    "prompt": "cinematic 3D animated scene",
    "narration_text": "The forest opened like a doorway, and the children stepped inside.",
    "voice": "en-US-AriaNeural",
    "voice_rate": "+0%",
    "voice_volume": 1.0,
    "width": 480,
    "height": 832,
    "length": 81,
    "steps": 10,
    "seed": 42,
    "cfg": 2.0
  }
}
```

## Multiple Voices

```json
{
  "input": {
    "image_base64": "...",
    "end_image_base64": "...",
    "prompt": "two kids and a robot discover a glowing forest",
    "voice_lines": [
      {
        "text": "Look, the gate is opening.",
        "voice": "en-US-JennyNeural",
        "pause_after": 0.2
      },
      {
        "text": "I will scan the path ahead.",
        "voice": "en-US-GuyNeural",
        "pause_after": 0.1
      }
    ],
    "width": 480,
    "height": 832,
    "length": 81,
    "steps": 10,
    "seed": 42,
    "cfg": 2.0
  }
}
```

## Supplied Audio Tracks

Use any of these:

```json
{
  "voice_audio_base64": "...",
  "voice_audio_url": "https://...",
  "voice_audio_path": "/runpod-volume/voice.wav",
  "music_audio_base64": "...",
  "music_audio_url": "https://...",
  "music_audio_path": "/runpod-volume/music.wav",
  "sound_audio_base64": "...",
  "sound_audio_url": "https://...",
  "sound_audio_path": "/runpod-volume/sfx.wav",
  "voice_volume": 1.0,
  "music_volume": 0.25,
  "sound_volume": 0.8
}
```

If several audio tracks are present, the handler mixes them with `ffmpeg`.

## Generated Sound Hook

The endpoint does not bundle a heavy audio generation model by default. To generate music/SFX from prompt, provide an external command through:

```text
AUDIOGEN_CMD="python /app/audio_gen.py"
```

The command will be called as:

```text
python /app/audio_gen.py --prompt "..." --output /path/generated_sound.wav
```

Then send:

```json
{
  "music_prompt": "soft magical orchestral background, gentle bells",
  "sound_prompt": "forest ambience, soft wind, distant sparkling chimes"
}
```

Without `AUDIOGEN_CMD`, `music_prompt` and `sound_prompt` are ignored.

## Output

```json
{
  "video": "...base64 mp4...",
  "has_audio": true
}
```
