# Open Universe — Preprints

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24693326.svg)](https://doi.org/10.5281/zenodo.24693326)

The five substrate-campaign preprints, distributed under
**CC BY 4.0** (see `LICENSE`). This is the citation/distribution
repo — the canonical sources, engines, harnesses, and live docs
site live in [`B-2Me/open-universe`](https://github.com/B-2Me/open-universe).

## Papers

- **Paper I — The Lattice Ledger** (`paper1-moore26.pdf`, 15pp)
  `moore26`: a 26-channel Moore/FCC cellular automaton with
  integer-only ledgers — sealed conservation with measured
  attribution, exact Carnot bound, Ohm's law, Faraday + Lenz,
  stimulated optical coherence, and `NodeState[N]` walls
  (spacelike S = 2.000; timelike bulk phase wire S = 3.373,
  Δ_NS = 0.686).
- **Paper II — The Second Sheet** (`paper2-bravais.pdf`, 19pp)
  `bravais`: group-valued $O_h^D$ frames — spectral shells
  $\{2,2,4\}\to 3\Gamma_6{+}2\Gamma_7{+}4\Gamma_8$, funded demon
  cavity, decay-minted Bell pairs ($S_{\rm fix}=2.8284$),
  contact exchange, heralded entanglement swap, dynamic $\mathbb{Z}_2$
  gauge backreaction.
- **Paper III — The Measurement Floor** (`paper3-measurement.pdf`,
  10pp) — the M6–M9 measurement decomposition: vison $4\pi$
  holonomy → Stern–Gerlach readout → forced $|4-2v_b|E_v$ coupling
  → microstate-hash Born → record-in-field → deferred conformance
  → coherent $\mathbb{C}^8$ record with a $V=1.00$ interference
  fringe (cert8). What remains stipulated: the $\mathbb{C}^4$ pair
  spinor, the von Neumann coupling form, the apparatus hash.
- **Paper IV — The Closed 36-Byte Loop** (`paper4-closed-loop.pdf`,
  11pp) — `bravais3` (Engine v3): single-particle relativistic
  fermionic physics in a float-free `8 × int16` bispinor per site —
  Weyl-doubling census (`112→16→2`), `m_eff = (π/2)ρ_d`
  mass-as-medium, pointwise discrete $1/\gamma$ proper time,
  dynamic $\mathbb{Z}_2$ gauge backreaction, and a sealed
  $W_{\rm QUANT} = 2^{20}$ wave↔matter↔gauge loop — all in
  36 bytes/site, with the `bondTab` Bell floor drawn explicitly.
- **Paper V — The 384-Byte Counterexample** (`paper5-weyl.pdf`,
  9pp, source `paper5-weyl.tex`) — `weyl` (Engine v5.5): the
  constructive counterexample — a float-free, strictly local
  `384`-byte-per-site integer lattice runs weak-field
  electromagnetism **and** gravity from a 2×2 link-handshake
  mirror (universal cadence × charge-signed phase), forcing
  `c_EM = α²` and `γ_PPN = 1` with no PPN dial, and runs the full
  funded measurement chain — click detectors, Englert
  `V² + D² = 1` swept by bath funding alone, and a delayed-choice
  quantum eraser (`V_cond(±1) = ±1.000`, `0/0` after the ancilla
  pays the bath). All 38 cert groups (W0–W37) + 12-leg
  native↔WASM parity; bounds audit vs cavity/LHAASO/Cassini/
  Landauer/LAGEOS in the main body, and the funded pair channel —
  Schwinger production (W32) plus certified annihilation return
  (W34: `conv=1.000`, `asym=0.034`, resid `=0`) — closing the
  EM↔matter cycle — plus a charge-selected bound orbit
  (W35), a Creutz microcanonical bath with a measured
  temperature (W36), and local ℤ₂ link-parity exchange
  statistics (W37). Anchor: `v5.5` (`967ed74`).

`COVER-NOTE.md` carries the reviewer-facing summary (the M1–M5
freeze note plus the Paper III/IV addenda).

## Verification & provenance

Every headline number traces to a committed harness in the code
repo — **8/8 gate certs pass native (gcc) and WASM (emcc)** on the
Paper II/III engine; **11/11 native certs + WASM parity** on
bravais3 (`resid_total = 0`, `mints = 0`); **38 cert groups
(W0–W37) + 12-leg native↔WASM parity** on weyl
(`hash12 = 18057296516656669512`, `resid_total = 0`):

- Engines: `src/moore26.c`, `src/bravais.c`, `src/bravais3.c`,
  `src/weyl.c` (+ `src/desc_clean.c`)
- Gates: `src/test_bravais.c`, `src/test_bravais3.c`,
  `src/test_weyl.c`, `script/rellink/bravais-cert.mjs`,
  `script/verify-v3.mjs`, `script/verify-weyl.mjs`,
  `script/weyl/parity.{c,mjs}`
- Manifests: each paper's Appendix A
- Freeze points: tag `m1-m5` (Papers I–II), tag `paper3-bravais`
  (Paper III, at `97bf79b`), tag `v3.0.0` (Paper IV, at `d34434b`),
  `v5.5` (Paper V, at `967ed74`)

Live reading versions of all five papers are on the docs site
(`/moore26-paper1`, `/bravais-paper2`, `/bravais-paper3`,
`/bravais-paper4`, `/weyl-paper5`).

## Citing

See `CITATION.cff`. If you cite the papers, please attribute
Nathan R / open-universe per CC BY 4.0.
