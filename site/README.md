# DagDB — demos

Two proof-of-concept demos for DagDB. The engine source lives
one level up in this same repo — browse [`../`](../) for code,
tests, docs, and the top-level README.

These assets used to live at `github.com/norayr-m/DagDB` as a
separate repository. They were folded in on 2026-04-22 so one
repository holds both the engine and its demos. The old `norayr-m/DagDB` repository has been removed; its
`norayr-m.github.io/DagDB/*` URLs no longer resolve — the material lives here.

## What is this?

Every node connects to at most **6 directed edges**. That single constraint makes the entire system viable:

- **LUT6**: Every 6-input Boolean function fits in one `UInt64` (64-bit lookup table)
- **ELLPACK**: Fixed 6 columns = GPU-friendly sparse matrix format
- **Morton Z-curve**: Connected nodes land in the same cache line
- **7-coloring**: Lock-free parallel update (no two adjacent nodes update simultaneously)
- **Carlos Delta Transport**: 50x compression, full ACID, bidirectional time-travel

## Demos

- **[Grid Demo](https://norayr-m.github.io/dagdb-engine/site/grid-demo.html)** — Interactive ranked power-grid visualization (Substations, Feeders, Transformers, Meters).
- **[City Demo](https://norayr-m.github.io/dagdb-engine/site/citydrt.html)** — City infrastructure variant with Delta Replay Transport.

## Status

Engine landing: [`../README.md`](../README.md), which carries the current test counts and measurements. See [`../CURRENT_STATE.md`](../CURRENT_STATE.md) for the live picture. The demos are records of the day each was made; their figures are as of that day.

The engine lives in [`../dagdb/`](../dagdb/).

## Humble Disclaimer

This is an amateur engineering project. We are not HPC or database professionals and make no competitive claims. Numbers speak; ego does not. Errors likely.
