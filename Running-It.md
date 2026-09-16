# Running It

## Requirements

- Linux with **PipeWire ≥ 0.3.60** (`target.object` and `stream.capture.sink` misbehave
  below that; meetscribe warns and continues)
- `pw-dump`, `pw-record`, `pw-link` on `PATH`
- A Google Cloud project with Speech-to-Text enabled and billing linked
- **uv** — this project does not use pip

Verify the PipeWire toolchain *before* debugging anything in Python:

```bash
pw-cli --version                   # needs >= 0.3.60
pw-dump | head                     # graph as JSON
pw-record --target=0 /tmp/t.wav    # Ctrl-C, then play it back
```

## Credentials

```bash
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=<your-project-id>    # the ID, not the display name
```

An API key will **not** work — Speech-to-Text v2 streaming needs Application Default
Credentials or a service account key (`GOOGLE_APPLICATION_CREDENTIALS`).

## Finding what to record

```bash
uv run meetscribe devices
```

**Run this mid-call.** An application only appears in the graph while it is actually playing
audio.

```
=== OUTPUT DEVICES (sinks) ===
  serial=62     Analog Stereo [default]
=== INPUT DEVICES (sources / microphones) ===
  serial=60     USB Microphone Mono [default]
=== APPLICATIONS CURRENTLY PLAYING AUDIO ===
  serial=2214   Firefox  binary=firefox  pid=3449
      --app 'firefox'
```

## Running

```bash
uv run meetscribe run --app firefox --lang uk-UA --lang en-US
```

### Flags

| Flag | Default | Notes |
|---|---|---|
| `--app NAME` | — | Tap only this application. Mutually exclusive with `--system`. |
| `--system DEV` | default sink | Capture an output device's monitor — everything on the machine. |
| `--mic MIC` | **default source** | Which microphone. Name or substring. |
| `--no-mic` | off | Turn the mic track off entirely. |
| `--no-system` | off | Turn the far-side track off entirely. |
| `--latency` | `100ms` | PipeWire stream latency. |
| `--lang` | `en-US` | BCP-47; repeat for multilingual recognition. |
| `--region` | `eu` | GA: `us`, `eu`, `asia-northeast1`, `asia-southeast1`. |
| `--project` | `$GOOGLE_CLOUD_PROJECT` | GCP project **id**. |
| `--phrase` | — | Boost a term — names, jargon. Repeatable. |
| `--out` | `transcripts` | Output directory. |
| `--no-interim` | off | Only print finalised text. |
| `-v` | off | Debug logging, and re-raises exceptions with a real traceback. |

> **The mic is recorded by default.** Both mic flags are opt-outs. `--mic` changes *which*
> microphone; `--no-mic` turns the track *off*. There is no default-off state.

## Output

Three sinks, from one `TranscriptWriter`:

**Console** — live, colour-coded, You in cyan and Them in yellow. Interim results overwrite
in place, clipped to the real terminal width so a long line cannot wrap and leave debris on
screen for the rest of the meeting.

**`<session>.jsonl`** — append-only, flushed per final segment, so an unclean exit still
keeps everything transcribed up to that point.

**`<session>.md`** — rendered only in `close()`, sorted by timestamp, with consecutive
same-speaker lines grouped under one heading:

```markdown
# Transcript 20260916-185029

**Them** _00:00:06_
Did you know that there's a gene for cleft palate?
```

`transcripts/` is gitignored — it holds real call content.

## What it costs

Two tracks means **two** concurrent Google streams. Silence gating cuts most of it, but the
keepalive floor is about 5% of real time per track while nothing is being said — roughly
$0.05/hour for a session left open after a call ends.

If you are only transcribing one-sided audio, `--no-mic` halves the cost and removes the echo
problem below entirely.

## What bites at runtime

**Echo on speakers.** Your microphone picks up what comes out of your speakers, so the other
party lands on *both* tracks and "Them" appears twice. Headphones fix it. Otherwise
`pactl load-module module-echo-cancel` and point `--mic` at the resulting
`echo-cancel-source`. This is the single most likely reason a transcript looks wrong.

**Run `devices` mid-call.** Before the call, the application is not in the graph at all.

**Wayland is irrelevant here.** Audio capture needs no portal permission — that is video.

**Consent.** The project targets UA/EU users, where recording participants without telling
them is a legal question, not a preference. The tool announces itself on start; that is the
floor, not the ceiling.

## Known rough edges

Deliberate, accepted, and not bugs:

- No gRPC-level keepalive; the 270 s call deadline is the backstop.
- Audio lost during a backoff is counted and logged but leaves no marker in the transcript.
- Worst-case Ctrl-C is around 10–12 s if every stage takes its full budget.
- `pw-link`'s presence is not checked at startup — a missing binary surfaces through the tap
  watcher's repeated-failure warning instead.
