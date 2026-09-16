# Architecture

## The pipeline

Two tracks are captured, gated and transcribed **completely independently**, and meet again
only at a single queue that one writer consumes.

![Processing pipeline](pipeline.png)

Each stage exists for a reason that is not obvious until it is missing:

- **`pw-record` does the resampling.** `--rate 16000 --channels 1 --format s16` means
  PipeWire downmixes and resamples before the bytes reach Python. That is why the capture
  path has no numpy in it, and why adding resampling in Python would be a step backwards.
- **`Recorder.blocks()` reassembles short reads.** A pipe `read(3200)` may return fewer
  bytes; consumers are entitled to assume every block is exactly `BLOCK_BYTES`.
- **`DroppingQueue` is bounded** at `QUEUE_BLOCKS = 400` (about 40 s of audio) and drops the
  **oldest** block when full. A slow or reconnecting engine must not grow memory without
  bound, and must not stall capture. Drops are counted and reported, so lost audio is
  visible rather than silent.
- **One `SilenceGate` per track**, deliberately: `webrtcvad.Vad` is stateful and adapts to
  the noise floor, so sharing one instance would let a loud track skew a quiet one's
  classification.
- **`TranscriptWriter` is the single consumer.** Both engine threads produce onto one
  `Queue[Segment]`; exactly one thread consumes. That is what keeps two independent tracks
  in one ordered timeline.

## Module map

`meetscribe/` is about 1,770 lines.

| Module | Lines | Responsibility |
|---|---|---|
| `types.py` | 38 | `AudioChunk`, `Segment`, `Word`, audio constants. Imports nothing from the package. |
| `ports.py` | 59 | The six `Protocol`s plus `LinkResult`. |
| `graph.py` | 134 | Parses `pw-dump` text into a `PwGraph`. **Pure — never runs a subprocess.** |
| `rotation.py` | 74 | `StreamClock` for rotation offsets, `AudioTimeline` for mapping audio positions to capture times. |
| `vad.py` | 77 | `SilenceGate` and the webrtcvad detector. |
| `recorder.py` | 129 | Builds the `pw-record` argv; frames its stdout into fixed blocks. |
| `tap.py` | 127 | `AppTap` — links a matching application's ports into the capture node. |
| `capture.py` | 225 | `plan_recorders` (pure) decides what to record; `PipeWireCapture` owns recorders, queues and threads. |
| `adapters.py` | 161 | The real ports. **The only module that starts a subprocess.** |
| `google.py` | 359 | Result mapping, the retryable/fatal split, the rotation/keepalive/retry loop, the Chirp 3 session. |
| `transcript.py` | 114 | Live console line, append-only JSONL, Markdown at close. |
| `cli.py` | 271 | argparse, wiring, signals, shutdown. |

The dependency rule is one-directional: `types` ← everything, and nothing in the application
imports `adapters` or the Google SDK except `cli` at the wiring point.

## Ports and adapters

![Ports and adapters](ports.png)

Every subprocess, socket and clock the package touches sits behind a `Protocol` in
`ports.py`, with one real implementation and one fake.

| Port | Real | Fake |
|---|---|---|
| `GraphSource` | `PwDumpGraphSource` — runs `pw-dump` | fixture JSON, no subprocess |
| `ManagedProcess` | `PopenProcess` | `FakeProcess` — scripted reads, controllable death |
| `ProcessLauncher` | `SubprocessLauncher` — spawns `pw-record` | `FakeLauncher` — records argv |
| `Linker` | `PwLinkLinker` — runs `pw-link` | `FakeLinker` — scripted `LinkResult`s |
| `SpeechSession` | `GoogleSpeechSession` — gRPC to Chirp 3 | `ScriptedSession` — canned segments |
| `Clock` | `SystemClock` | `FakeClock` — time you advance by hand |

This is what makes a 240-second stream rotation testable in 30 milliseconds. See
[Testing](Testing) for what it does **not** buy you.

## Session lifecycle

![Session lifecycle](lifecycle.png)

Three details in that sequence are load-bearing:

**`await_capture_node()` blocks until `pw-record` registers in the graph.** Linking against a
node that does not exist yet silently does nothing, and the run would record silence for its
whole duration. If the node never appears, it fails loudly with a way to check.

**The writer is created after the Google client.** Nothing touches the filesystem until
authentication has succeeded, so a bad credential does not leave a stray `transcripts/`
directory behind.

**Shutdown drains the queue after joining.** Engines emit final segments on the way out, and
those arrive *after* `stop` is set. Skipping the drain loses the last thing anyone said.
`PipeWireCapture.shutdown()` uses one shared 2-second budget rather than a fresh timeout per
thread — three threads at 2 s each would stall Ctrl-C for six seconds.

Measured on a real session: SIGINT to exit in **5 seconds**, exit code 0, no orphaned
`pw-record` processes.
