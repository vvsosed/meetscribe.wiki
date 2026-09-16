# Transcription

The engine is Google Cloud Speech-to-Text **v2**, model `chirp_3`, over streaming gRPC. One
`EngineWorker` per track, each owning its own stream, its own gate and its own timeline.

![EngineWorker](engine-loop.png)

## Silence gating

Streaming silence to Google costs money and buys nothing, so `SilenceGate` (`vad.py`) drops
quiet blocks before they are sent.

The detector is `webrtcvad` at `aggressiveness=2` — a middle setting chosen for meeting
audio, where fans and keyboards are common but clipping a quiet speaker costs more than a
little extra streamed silence. It is a starting point, not a measured optimum. webrtcvad
requires 10/20/30 ms frames, so each 100 ms block is split into five 20 ms frames and the
block passes if **any** frame is speech.

If `webrtcvad` is not installed the gate degrades to passing everything, with a warning —
more expensive, never broken.

After speech stops, `SILENCE_TAIL_BLOCKS = 5` silent blocks are let through anyway, so the
engine has enough trailing audio to finalise the utterance. Cut the tail and the last few
words of every sentence go missing.

## Stream rotation

**Google closes a `StreamingRecognize` call at five minutes.** `MAX_STREAM_SECONDS = 240.0`,
so meetscribe tears its own stream down at four minutes and opens a fresh one.

Each new stream numbers its results from **its own** start, so `StreamClock.rotated()` carries
an offset forward to keep the transcript on one continuous timeline. Without the rotation,
transcription silently stops four to five minutes into every meeting.

`STREAM_TIMEOUT_S = 270` (240 + 30) is passed as the gRPC call deadline. A healthy stream is
always rotated before that; one still open past it is stalled, and since gRPC sets no
keepalive of its own, a black-holed connection would otherwise leave that track silently
transcribing nothing for the rest of the meeting. `DeadlineExceeded` is retryable, so the
worker reconnects.

## The keepalive — two failures, one error message

> `409 Stream timed out after receiving no more client requests.`

Google ends a stream it stops receiving requests on. **Two unrelated things stop the
requests**, and both were hit in live running:

**1. The gate drops a quiet stretch.** Blocks arrive, none are worth sending.

**2. Blocks stop arriving at all.** The tapped application's node goes away — a finished
video, a closed tab — the `pw-link` link dies with it, and the capture node is left with
nothing linked into it. PipeWire does not drive a stream with no input, so `pw-record` emits
**nothing whatsoever, not silence**. Measured:

| capture node | bytes in 3 s |
|---|---|
| unlinked | **0** |
| autoconnected to a source | 92 788 |

The queue simply goes empty and the gate is never consulted at all.

This is why the keepalive lives in `EngineWorker.blocks()` and **not** in `SilenceGate`. A
gate-level keepalive looks equivalent and silently fails case 2 — it shipped that way once,
and the same 409 came back the moment a video ended. `KEEPALIVE_S = 2.0`: if two seconds pass
with nothing sent, one `SILENCE_BLOCK` goes out. One timer, both causes.

The cost is about 5% of real-time audio while nothing is happening — roughly **$0.05/hour**
for a session left open after a call ends.

## Retry and the fatal split

Retrying a misconfiguration is pointless, so these end the run immediately with one clean
line:

`Unauthenticated` · `PermissionDenied` · `InvalidArgument` · `NotFound`

Everything else backs off: **2, 4, 8, 16, 30, 30 s**, escalating from `WARNING` to `ERROR` at
`ESCALATE_AFTER_FAILURES = 5`. Blocks dropped by the queue while offline are counted and
reported as seconds of lost audio.

## Chirp 3's streaming limits

Two things Chirp 3 will not do in streaming mode, both discovered the expensive way:

**No word timestamps.** `enable_word_time_offsets` is valid only in `Recognize` and
`BatchRecognize`. Setting it on a streaming request returns `400 InvalidArgument` — which is
correctly fatal, so the run ended before a single word was transcribed. `Segment.words` is
therefore always empty in practice, and `segment_from_result` stamps each final at its end
offset rather than its first word's start.

**No diarization.** Also `Recognize`/`BatchRecognize` only. This costs nothing here:
capturing mic and system as two independent tracks is what gives You/Them separation, and it
is more reliable than a model guessing at speaker turns.

## Configuration

| Setting | Default | Flag |
|---|---|---|
| Region | `eu` | `--region` |
| Languages | `en-US` | `--lang`, repeatable for multilingual |
| Model | `chirp_3` | `--model` |
| Project | `$GOOGLE_CLOUD_PROJECT` | `--project` |
| Phrase boost | none | `--phrase`, repeatable |
| Interim results | on | `--no-interim` |

Chirp 3 GA regions: `us`, `eu`, `asia-northeast1`, `asia-southeast1`. `europe-west2/3` are
preview.
