# DSH Studio

An agent-first video editing system for [DeepSeek Harness](https://github.com/deepseek-harness): drop raw footage in, get a reviewable edit back in the browser, leave timestamped notes, and have **only the pieces you touched** re-rendered before the final export.

Reverse-engineered from a working Claude-based workflow (see `docs/reference/transcript2.txt`), then rebuilt around three ideas the original does not have:

1. **The edit is data** — `edl.json`, word-anchored, resolved to frames by one pure function used by both the renderer and the browser preview.
2. **The segment is the unit of rendering** — content-addressed cache, so a note that changes 4 seconds re-renders ~4 seconds. *Measured on this machine: 14.2 s cold vs 4.2 s for a one-note round, untouched segments byte-identical.*
3. **Style is executable** — `skill.md` for the agent *plus* `rules.json` with code-backed validators, so "never make that mistake again" is enforced rather than hoped for.

## Status

| | |
|---|---|
| Phase | **Building.** Both architecture gates are closed (**S2**: the pane mounts in the harness UI · **S3**: window rendering is absolute-time and deterministic). Live ledger: [`docs/build-state.md`](./docs/build-state.md) |
| Target | Single-operator, local (DSH `web` profile), out-of-tree plugin bundle · `deepseek-v4-flash` for bulk work · preview at 540p, delivery at 1080p |
| Hardware baseline | Intel i7-3720QM · 8 GB · FFmpeg 7.0.2 · Chrome 156 → T0-first, ≤2 Chromium workers |

## Editing on the timeline

The pane is the editor, not a preview. Drag a stretch on the bar under the player and the composer turns
it into one of three things, each re-rendering only what changed:

| Marker | What it does |
|---|---|
| **Cut** | removes the stretch; the neighbours butt together |
| **Zoom in** / **Zoom out** | ramps the framing across the stretch and then holds, so one of each composes into a push-and-release without either knowing the other's amount |
| **No captions** / **Text card** / **Image** | suppresses captions, or puts something on screen there |

Cuts are stored in **source time** and re-applied on every render, so a cut survives a change of pace or
a re-window. That also means a cut which has already been rendered away has no programme position left:
it is listed with what it removed and restored with an ✕, rather than painted as a block over unrelated
footage.

Zoom is a time-varying scale on the composited frame, applied **before** the captions are burned, so the
text never grows with the picture. Measured on the reference clip (SSIM against the unzoomed render):

```
before the range   → 1.000000   untouched; the pull leaks nowhere
inside the hold    → 0.732      the framing is genuinely pushed in
after the release  → 0.989      released; the residue is lanczos resampling, not framing
```

Depth is 12% by default, overridable per render with `--zoom`.

## Documents

| Doc | What it is |
|---|---|
| [`docs/build-plan.md`](./docs/build-plan.md) | **The execution plan** — steps, gates, verification commands, blockers |
| [`docs/build-state.md`](./docs/build-state.md) | Live ledger: what is `pass`, `fail`, `blocked`, `cut` |
| [`docs/TESTING-GUIDE.md`](./docs/TESTING-GUIDE.md) | **Hands-on testing guide** — step-by-step workflows, what you should see, and a report template |
| [`docs/development-plan.md`](./docs/development-plan.md) | The engineering specification (requirements, architecture, data model, contracts, cost) |
| [`docs/reverse-engineered-blueprint.md`](./docs/reverse-engineered-blueprint.md) | The reference system reconstructed: prompt, 12 style rules, template taxonomy, review-app contract, run order, economics + a 17-item gap register |
| [`docs/hyperframes-vs-hypit-brief.md`](./docs/hyperframes-vs-hypit-brief.md) | Evidence for the toolchain decision (HyperFrames as renderer; Hypit's licence forbids the multi-tenant future) |
| [`docs/reference/`](./docs/reference/) | Original brief and the video transcript |

## Proofs (measured, kept)

`proofs/hyperframes/` — gate S3: does a *window* of a composition render as the same frames it would
have had in the full render?

```
window(6-9 s) vs full[6-9 s]   → mean SSIM 0.999892   (control vs full[0-3 s]: 0.880)
two identical window renders   → 90/90 decoded frames byte-identical
throughput                     → ~13.6 s fixed per render + 3.2 s per output second @540p
```

`proofs/segment-cache/` — a runnable demonstration of the core claim:

```sh
cd proofs/segment-cache && node build.mjs
# cold render 4 segments (24 s of 1080x1920): 14.2 s
# one-note round (1 dirty segment + concat):   4.2 s   -> 3.37x
# untouched segments: byte-identical (sha256)
```

Outputs: `out/preview-rev1.mp4`, `out/preview-rev2.mp4` (watch the caption change in segment 2 only).

## Layout

```
docs/       specification, reconstruction, plan, ledger
proofs/     measured evidence
studio/     the product (pnpm workspace; created by build step A0)
```

## Next

`docs/build-plan.md` §12: skeleton + doctor → gate S2 → gate S3 → transport → media spine. Blockers are listed in §11 — the ASR key and one real clip are needed before the media spine can be validated on real footage.
