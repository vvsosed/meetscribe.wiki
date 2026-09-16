# Audio Capture

## The PipeWire graph

PipeWire models audio as a graph of **nodes** (things that produce or consume audio) joined
by **links** between their **ports**. `pw-dump` prints the whole graph as JSON, and
`graph.py` parses it — purely, without ever running a subprocess itself.

Three `media.class` values matter:

| `media.class` | What it is | Used for |
|---|---|---|
| `Audio/Sink` | an output device — speakers, headphones | whole-system capture, via its monitor |
| `Audio/Source` | an input device — a microphone | the **mic** track |
| `Stream/Output/Audio` | an application currently playing sound | the **system** track, with `--app` |

> **Identify nodes by `object.serial`, never `object.id`.**
> PipeWire recycles ids. This is not theoretical: a restarted stream can be handed its dead
> predecessor's ids within a single 2-second poll. `graph.py` warns if a node has no serial
> rather than falling back silently.

An application only appears as a `Stream/Output/Audio` node **while it is playing audio**.
That single fact drives most of the design below — run `meetscribe devices` mid-call, not
before it.

## Two ways to capture the far side

### Per-application, with `--app` — the additive tap

![The additive tap](pipewire-tap.png)

The capture node is created by `pw-record` with `node.autoconnect=false`, then `pw-link`
connects the application's output ports to it.

`autoconnect=false` is load-bearing. Without it WirePlumber helpfully attaches the capture
node to the default microphone, and the "Them" track quietly records the room instead of the
application — which looks like working software until you read the transcript.

The application's existing link to the speakers is untouched, so the call is not interrupted.

### Whole system, with `--system` or by default

Captures the sink's **monitor** using `stream.capture.sink=true` — the Linux equivalent of
WASAPI loopback. Simpler, but it picks up every sound on the machine, notifications
included.

## Why the tap re-scans forever

![The tap loop](tap-loop.png)

`AppTap` polls the graph every `POLL_INTERVAL_S = 2.0` seconds for the life of the run. This
is not an optimisation, it is a correctness requirement:

- **Zoom does not create its audio stream until the meeting starts.** A recorder that
  resolves nodes once at launch records silence for the entire call.
- **Switching to headphones mid-call** tears down and recreates nodes.
- **A tab reload** does the same.

Links are deduped in `_linked`, keyed on **`(node.serial, out_port.name, in_port.name)`** —
never on port ids. Keying on ids was a real bug: a reviewer demonstrated on live PipeWire
that ids cycle and get reassigned within about 1.5 seconds, so a restarted stream would be
seen as already-linked and captured as silence for the rest of the meeting.

`pw-link` returning "File exists" is benign and treated as `ALREADY_LINKED`. A **failed**
link is deliberately *not* recorded in `_linked`, so it is retried on the next poll, and it
warns exactly once per port rather than every two seconds.

If the graph read itself fails `GRAPH_ERROR_WARN_AFTER = 3` times in a row, it escalates to a
warning — one blip is unremarkable, but failing repeatedly means the run is blind to new
streams for the rest of the meeting, which must not be debug-only.

## The audio contract

| Property | Value | Constant |
|---|---|---|
| Sample format | signed 16-bit | — |
| Sample rate | 16 000 Hz | `TARGET_RATE` |
| Channels | 1 (mono) | — |
| Block size | 100 ms = **3200 bytes** | `BLOCK_MS`, `BLOCK_BYTES` |

PipeWire does the resampling and downmixing via `--rate/--channels/--format` on `pw-record`.
Don't add resampling in Python.

When `--app` fans a stereo application into the mono capture node, each channel is linked to
the same input port and **PipeWire sums them**.

## The subprocess boundary

`adapters.py` is the only module that starts a subprocess, and it carries two hard-won
details:

**`stderr` goes to a `tempfile`, never `subprocess.PIPE`.** With `PIPE`, a child that writes
more than the 64 KB pipe buffer blocks forever, and because the parent is reading stdout in
the same call stack, capture stalls with no error. Verified: 200 KB to stderr now exits in
0.02 s. Only the last `STDERR_TAIL_BYTES = 8192` are read back for diagnostics.

**`--properties` is JSON-ish and values must stay quoted.** An unquoted space silently splits
a property and it is dropped with no error message at all.
