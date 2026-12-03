# Open Universe — Preprints

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24693326.svg)](https://doi.org/10.5281/zenodo.24693326)

The four substrate-campaign preprints, distributed under
**CC BY 4.0** (see `LICENSE`). This is the citation/distribution
repo — the canonical sources, engines, harnesses, and live docs
site live in [`B-2Me/open-universe`](https://github.com/B-2Me/open-universe).

## Papers

- **Paper I — The Lattice Ledger** (`paper1-moore26.pdf`, 15pp)
  `moore26`: a 2-channel Moore/FCC cellular automaton with
  integer-only ledgers — sealed conservation with measured
  attribution, exact Carnot bound, Ohm's law, Faraday + Lenz,
  stimulated optical coherence, and `NodeState[N]` walls
  (spacelike ~1.4 cells, Bell pair at full no-signaling violation).
- **Paper II — The Second Sheet** (`paper2-bravais.pdf`, 19pp)
  `bravais`: group-valued $O_h^D$ frames — spectral shells
  $\{2,2,4\}\to 3\Gamma_6{+}2\Gamma_7{+}4\Gamma_8$, funded demon
  cavity, decay-minted Bell pairs ($S_{\rm fix}=2.8284$),
  contact exchange, heralded entanglement swap, dynamic $\mathbb{Z}_2$
  gauge backreaction.
- **Paper III — The Measurement Floor** (`paper3-measurement.pdf`,
  ~11pp) — the M6–M9 measurement decomposition: vison $4\pi$
  holonomy → Stern–Gerlach readout → forced $|4-2v_b|E_v$ coupling
  → microstate-hash Born → record-in-field → deferred conformance
  → coherent $\mathbb{C}^8$ record with a $V=1.00$ interference
  fringe (cert8). What remains stipulated: the $\mathbb{C}^4$ pair
  spinor, the von Neumann coupling form, the apparatus hash.
- **Paper IV — The Closed 36-Byte Loop** (`paper4-closed-loop.pdf`,
  ~11pp) — `bravais3` (Engine v3): single-particle relativistic
  fermionic physics in a float-free `8 × int16` bispinor per site —
  Weyl-doubling census (`112→16→2`), `m_eff = (π/2)ρ_d`
  mass-as-medium, pointwise discrete $1/\gamma$ proper time,
  dynamic $\mathbb{Z}_2$ gauge backreaction, and a sealed
  $W_{\rm QUANT} = 2^{20}$ wave↔matter↔gauge loop — all in
  36 bytes/site, with the `bondTab` Bell floor drawn explicitly.

`COVER-NOTE.md` carries the reviewer-facing summary (the M1–M5
freeze note plus the Paper III/IV addenda).

## Verification & provenance

Every headline number traces to a committed harness in the code
repo — **8/8 gate certs pass native (gcc) and WASM (emcc)** on the
Paper II/III engine; **11/11 native certs + WASM parity** on
bravais3 (`resid_total = 0`, `mints = 0`):

- Engines: `src/moore26.c`, `src/bravais.c`, `src/bravais3.c`
- Gates: `src/test_bravais.c`, `src/test_bravais3.c`,
  `script/rellink/bravais-cert.mjs`, `script/verify-v3.mjs`
- Manifests: each paper's Appendix A
- Freeze points: tag `m1-m5` (Papers I–II), tag `paper3-bravais`
  (Paper III, at `97bf79b`), tag `v3.0.0` (Paper IV, at `d34434b`)

Live reading versions of all four papers are on the docs site
(`/moore26-paper1`, `/bravais-paper2`, `/bravais-paper3`,
`/bravais-paper4`).

## Citing

See `CITATION.cff`. If you cite the papers, please attribute
Nathan R / open-universe per CC BY 4.0.
