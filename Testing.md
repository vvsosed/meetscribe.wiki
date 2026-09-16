# Testing

```bash
uv run pytest        # 149 tests, about half a second
```

No audio hardware. No network. No credentials. No billing.

That is possible because every subprocess, socket and clock sits behind a `Protocol` — see
[Architecture](Architecture#ports-and-adapters). A 240-second stream rotation is exercised in
about 30 milliseconds by advancing a `FakeClock`.

## What the fakes cannot tell you

Worth stating plainly, because a green suite is persuasive: **a fake proves the code does
what we believe PipeWire and Google do.** When the belief is wrong, the fake reproduces the
mistake faithfully and the test still passes.

Every defect found in live running was exactly that:

| Defect | What the fakes believed |
|---|---|
| `_linked` keyed on port ids | that PipeWire ids are stable. They are recycled within ~1.5 s. |
| `stderr=subprocess.PIPE` deadlock | that a child never exceeds the 64 KB pipe buffer |
| Chirp 3 rejecting `enable_word_time_offsets` | that streaming accepts the same features as `Recognize` |
| 409 on gated silence | that a stream survives receiving nothing |
| 409 when the source disappears | that an unlinked capture node still emits silence. It emits **nothing**. |
| Timestamp drift of 197.5 s | that audio time and elapsed time coincide |

Two countermeasures follow from that, and both matter more than the test count.

## The real `pw-dump` fixture

Every other fixture in `tests/fixtures/` was hand-written from the same assumptions
`graph.py` was written from — so the parser was tested against its own premises.

`pw_dump_real.json` is a **real capture** (84 objects against the 7 in the hand-written idle
fixture), taken with an application streaming audio so the `Stream/Output/Audio` case is
covered. It is scrubbed by `scripts/scrub_pw_dump.py`, which redacts by key and substitutes
identifiers by value while keeping every object, key, nesting level and JSON type intact —
schema fidelity is the entire point.

Redacted: `application.process.*`, `pipewire.sec.pid/uid/gid`, `core.name`, `device.serial`,
`device.sysfs.path`, `device.bus-path`, the ALSA card names, the v4l2 capture card,
`user-name`, `host-name`. Deliberately kept: `object.serial`, because the parser keys on it.

`test_the_real_fixture_carries_no_identifying_data` guards the scrub itself, because the
fixture is public and git history is permanent.

## The manual smoke checklist

`docs/manual-smoke.md` covers what automation deliberately cannot: that audio actually flows,
that timing survives contact with a real engine, that shutdown really terminates
`pw-record`.

Step 4 is the one most worth doing — sit quiet for three minutes, say one sentence, and check
it is stamped near `00:03:00`. Then stop the audio **at the source** and leave the run going,
which is a different failure with the same error message.

That second half was added after the first version of the fix shipped against only the first
half and the bug came straight back. The checklist is the countermeasure, and it is only as
good as the failure modes it has learned about.

## Mutation testing

Tests here are expected to *bite*. When a test is added for a defect, the fix is reverted to
confirm the test fails — otherwise the test documents an intention rather than enforcing a
behaviour.

A concrete example of why: an early immutability test was named for mutation checking and
never actually mutated anything. It passed, and would have passed against a fully mutable
dataclass.
