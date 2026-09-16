# meetscribe

Live transcription of **any** call on a Linux machine — Zoom, Slack huddles, Meet, Teams,
Discord, or just a browser tab — by tapping **PipeWire** instead of integrating with each
platform's API.

Mic and call audio are captured as two separate tracks, which gives **You** vs **Them**
separation for free. No diarization model, no per-platform bot, no meeting invite.

```
$ uv run meetscribe run --app firefox --lang uk-UA --lang en-US

Recording app=firefox via Chirp 3. This session is being recorded. Ctrl-C to stop.

Them  00:00:06  Did you know that there's a gene for cleft palate?
You   00:00:11  No, I didn't.
```

## Why tap PipeWire

Every "meeting notetaker" that integrates per-platform has the same problem: it needs an API,
a bot account, or a browser extension for each one, and it breaks whenever the platform
changes. Tapping the audio graph works at a layer below all of that.

The trick that makes it pleasant rather than invasive is that **a PipeWire output port can
feed many inputs at once**. meetscribe adds itself as a second consumer of the application's
audio. Nothing is stolen, nothing is duplicated, and the person on the call keeps hearing it
normally. On PulseAudio the equivalent involved sink monitors or null sinks and an awkward
tradeoff; here it is one `pw-link` call.

## Start here

| Page | What it covers |
|---|---|
| **[Architecture](Architecture)** | The pipeline end to end, the module map, and why the suite needs no hardware |
| **[Audio Capture](Audio-Capture)** | The PipeWire graph, the additive tap, and why it re-scans forever |
| **[Transcription](Transcription)** | Chirp 3, silence gating, stream rotation, and the two failures that kill a stream |
| **[Timestamps](Timestamps)** | Why audio time is not elapsed time — the subtlest thing in the codebase |
| **[Running It](Running-It)** | Every flag, the output formats, what it costs, and what bites at runtime |
| **[Testing](Testing)** | 149 tests with no audio, no network and no credentials — and the limits of that |

## Status

Personal tool, Linux only, Google Cloud Speech-to-Text (`chirp_3`) as the only engine.
It works end to end and has been run against real calls. See
[Running It](Running-It#what-bites-at-runtime) for the rough edges that are known and
deliberate.
