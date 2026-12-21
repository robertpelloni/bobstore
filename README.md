# bobstore

**bobstore** is an OpenBazaar-like decentralized marketplace spanning overlay networks — Tor, I2P, Freenet, and ZeroNet. Scope defined by Robert Dec 21, 2026 (main chat, ~01:29 EST): "bobstore supposed to be openbazaar-like etc for i2p/freenet/tor/zeronet etc but idk" — the "idk" is part of the record: the definition is tentative, with open questions preserved below.

## Status

- **Scope: DEFINED (tentative), Dec 21, 2026.** An OpenBazaar-like decentralized marketplace spanning overlay networks. Shape: a **transport-agnostic marketplace core** — listings, escrow, reputation — with **per-network adapters** for Tor, I2P, Freenet, and ZeroNet, so the marketplace logic is written once and each network is a transport plug-in.
- **Open questions, preserved on the record (not resolved here):** (1) ZeroNet is effectively unmaintained upstream — building its adapter as-is is building for a ghost town; whether it stays in the set, and in what form, is Robert's call. (2) Adapter order is unrated — which network gets the first adapter is undecided. (3) Robert's own "idk" stands over the whole definition until he firms it up.
- **No build cycle has run.** Staging only: this README + the canonical builder prompt (`BUILDER-PROMPT.md`, `prompts.txt`). This scope record is not a start.

## Included works

None. No works are pinned in this repo yet, and none are named as included.

Family context (named, not staged here): bobstore is a named member of the **supersystem** family (`robertpelloni/supersystem`), alongside:

| Member | Status |
| --- | --- |
| bobnet (`robertpelloni/bobnet`) | pinned reference in supersystem |
| bobtorrent (`robertpelloni/bobtorrent`) | pinned reference in supersystem |
| xrnet (`robertpelloni/xrnet`) | pinned reference in supersystem |
| bobos (`robertpelloni/bobos`) | pinned reference in supersystem |
| blang (`robertpelloni/blang`) | pinned reference in supersystem |
| veilid | reference (upstream, via GitLab) |
| gamelib | named, not staged |
| dublibs | named, not staged |
| bobmesh (`robertpelloni/bobmesh`) | staged, scope undefined |
| **bobstore** | **this repo — staged, scope defined (tentative) Dec 21, 2026** |

## Staging status

Staged Dec 20, 2026 on Robert's directive (main chat) under the no-build rule: this README + the canonical builder prompt (`BUILDER-PROMPT.md`, `prompts.txt` — prompts.txt byte-identical to canonical builder prompt v3), nothing built, nothing pinned.
