# Timestamps

This is the subtlest thing in the codebase, and the one most worth understanding before
changing anything in `vad.py`, `rotation.py` or `google.py`.

## Audio time is not elapsed time

![Audio time is not elapsed time](audio-time.png)

Google numbers its results from the start of **the audio it received**. The silence gate
drops blocks *before* they are sent. So an engine's `result_end_offset` counts only the audio
that actually went over the wire — not wall-clock elapsed time.

Adding a real-time offset to an audio-relative position therefore stamps the transcript early
by however much silence was dropped. In a real session that error was measured at **197.5
seconds**: a sentence spoken after 200 s of mostly-quiet listening was stamped near zero.

## What `AudioTimeline` does

`rotation.py:AudioTimeline` records the real capture time of **every block it sends**:

```python
def sent(self, real_t: float) -> None:
    self._real_at.append(real_t)

def absolute(self, audio_seconds: float) -> float:
    if not self._real_at:
        return self.offset + audio_seconds
    index = int(audio_seconds / BLOCK_S)
    index = max(0, min(index, len(self._real_at) - 1))
    return self._real_at[index] + (audio_seconds - index * BLOCK_S)
```

A position in the sent audio is an **index into the blocks that were sent**, and each of those
remembers when it was captured. One entry per block, so a four-minute stream holds at most
about 2,400 floats, discarded at every rotation.

The clamp matters: float division can land a whole multiple one index low. Being out by one
block is 100 ms, against the hundreds of seconds it prevents.

## Why this is worse than one wrong number

The two tracks drop **different amounts of silence** — you and the other party are not quiet
at the same times. So a naive offset does not shift the transcript uniformly; it shifts the
two tracks by *different* amounts.

`render_markdown` sorts by timestamp. Get this wrong and You/Them interleave in the wrong
order in the saved Markdown: the answer appears before the question. The live console looks
fine, because it prints in arrival order — the corruption only shows up in the file.

## Two clocks, not one

They are easy to confuse:

| | `StreamClock` | `AudioTimeline` |
|---|---|---|
| Question | where does this *stream* start on the session timeline? | when was this *audio* captured? |
| Granularity | one offset per stream | one entry per block sent |
| Lifetime | carried across rotations | fresh per stream |
| Fixes | rotation resetting timestamps to zero | gated silence stamping early |

`StreamClock.rotated(last_chunk_t)` takes a **session-absolute** time — a raw
`AudioChunk.t_start`, not a time reported by the closing stream. Passing it through
`absolute()` first double-applies the offset and compounds on every rotation.

## Keepalive blocks

Synthetic `SILENCE_BLOCK`s are stamped by extrapolating from the last real chunk:
`last_chunk_t + (now - last_chunk_at)`. Only results landing *inside* a keepalive block could
be affected by that estimate, and by construction those contain no speech.

## Verifying it

Automated tests drive `AudioTimeline` with a fake clock and a fake gate. They cannot prove
the mapping survives a real VAD gate dropping a real three minutes of room tone into a real
streaming session — so step 4 of `docs/manual-smoke.md` does that by hand:

> Start a run, sit completely quiet for about three minutes, say one short sentence, Ctrl-C.
> That sentence should be stamped near `00:03:00`, not near `00:00:0x`.

Do the same run with `--app`, then **stop the audio at the source** — end the video, close the
tab — and leave it going. That is a different failure wearing the same error message, and it
is the one the first version of the smoke test missed.
