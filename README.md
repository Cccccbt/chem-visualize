# chem-visualize

Interactive chemistry visualizations in the browser.

`index.html` is a single static page with no build step; libraries and fonts load
from CDNs. The header bar switches between tools, grouped by topic, and the home
page (`index.html` or `#home`) lists them all.

| Topic | Tool | URL |
| --- | --- | --- |
| Atomic structure | Atomic Orbital Viewer — every occupied orbital of an element or ion in 3D | `#orbitals` |
| Atomic structure | Quantum Number Explorer — one orbital from n, l, mₗ, mₛ | `#quantum` |
| Atomic structure | Periodic Trends — the periodic table as a 3D bar chart | `#trends` |
| Chemical bonding | Lewis Structure Viewer — Lewis structure from a formula, step by step, with formal charges, resonance and VSEPR shape | `#lewis` |
| Chemical bonding | VSEPR Model — 3D electron-domain geometry with lone pairs and bond angles; optional polarity view (bond dipoles, net dipole, δ+/δ−) | `#vsepr` |
| Chemical bonding | Valence Bond Theory — hybrid orbitals forming σ bonds, with orbital diagrams; σ and π overlap (overlap and bonding-orbital views) with an energy curve | `#vbt` |
| Chemical bonding | Molecular Orbital Theory — MO diagrams in two modes: General (two identical atoms, any number of valence electrons, 1s or 2s + 2p, with or without s–p mixing) and Molecules (H₂–Ne₂ and ions); bond order and magnetism; 3D bonding/antibonding orbitals | `#mo` |
| Solutions | Dissolving — the three steps (separate solute, separate solvent, mix) with ΔH₁, ΔH₂, ΔH₃ and ΔH<sub>soln</sub>; set solute–solute, solvent–solvent and solute–solvent strengths or pick a real pair | `#dissolve` |
| Solutions | Solubility Curves — g per 100 g water against temperature; drag a point for unsaturated / saturated / supersaturated, beaker view, cool or heat to see how much crystallizes | `#solubility` |
| Solutions | Osmosis — U-tube with a semipermeable membrane and a close-up of water molecules crossing it; osmotic pressure Π = iMRT worked out, a piston to stop osmosis or force reverse osmosis, molar mass from Π; red blood cells in hypotonic, isotonic and hypertonic solutions | `#osmosis` |
| Acids and bases | Acid–Base Theories — Arrhenius, Brønsted–Lowry and Lewis, animated molecule by molecule. Arrhenius: HCl, CH<sub>3</sub>COOH, NaOH, Ba(OH)<sub>2</sub> ionizing in water, HCl + NaOH neutralization with a NaOH-volume slider, and NH<sub>3</sub> as the case it can't explain; pH and the indicator scale. Brønsted–Lowry: pick any acid and base from a Kₐ ladder of conjugate pairs, watch the proton move (curved electron arrows), conjugate pairs, K = Kₐ(acid) ÷ Kₐ(conj. acid), forward or reverse. Lewis: H⁺, BF<sub>3</sub>, AlCl<sub>3</sub>, CO<sub>2</sub> and metal ions with NH<sub>3</sub>, H<sub>2</sub>O, OH⁻, F⁻, Cl⁻, CN⁻ forming coordinate bonds, adducts and complex ions, with an orbital picture. A nested-sets diagram shows which theories cover each example | `#acidbase` |
| Acids and bases | Buffers — a weak acid + its conjugate base (or a weak base + its conjugate acid). Add acid or base: the same 1.00 M HCl/NaOH drips into a buffer and into plain water, molecule by molecule (the proton hops to the conjugate base or the weak acid), with pH-vs-added curves, the react-then-Henderson–Hasselbalch working and buffer capacity. Titration curve: weak acid with NaOH or weak base with HCl at 0.0100/0.100/1.00 M, buffer region, half-equivalence pH = pKₐ, equivalence point, worked calculation for each region, indicators colouring the flask, strong-acid comparison. Make a buffer: target pH → which pair (pKₐ ± 1 ladder), ratio, amounts, two recipes, capacity β against pH | `#buffer` |
| Acids and bases | Titration — a lab bench (burette on a stand, Erlenmeyer flask on a stirrer, pH meter): drops and streams of titrant, indicator colour with transient patches near the end point. Titration curve: HCl, HF, HNO<sub>2</sub>, CH<sub>3</sub>COOH, HOCl, HCN, oxalic, sulfurous, ascorbic, carbonic and phosphoric acid with NaOH; NaOH, methylamine, NH<sub>3</sub>, pyridine and Na<sub>2</sub>CO<sub>3</sub> with HCl; any sample/titrant concentrations and volume; dpH/dV, species strip, buffer regions, half-equivalence pH = pKₐ, every equivalence point (with or without a clear jump), working for each region, indicators with end point and error. Compare curves: strength, concentration or your own picks, with a table. Unknown sample: titrate by hand, read the burette, record the end point and get your concentration (and optionally identity) marked | `#titration` |
| Thermodynamics | Bomb Calorimeter — animated cutaway with q = C·ΔT → ΔU → ΔH | `#calorimeter` |
| Thermodynamics | Gibbs Free Energy — two views. ΔG° = ΔH° − TΔS° against temperature for real reactions (ice melting, boiling, N₂O₄, a cold pack, limestone, iron smelting, the Haber process, methane, peroxide, diamond, ozone) or your own ΔH°/ΔS°, with the four sign cases, the crossover T = ΔH°/ΔS°, K and a worked calculation from formation tables. And G of a reacting gas mixture against the extent of reaction: its slope is ΔG = ΔG° + RT ln Q, its minimum is Q = K; change T and P to watch the equilibrium move, plus ΔG° ↔ K ↔ E° | `#gibbs` |
| Reference | Exam Appendix — General Chemistry II constants, equations and Kₐ tables | `#appendix` |
| Reference | Scientific Calculator — trig, logs, powers, roots, factorials; answers in Auto / sig figs / Sci / Fix; constants (R, N<sub>A</sub>, h, F…) and unit factors (atm, torr, cal, eV); molar masses with `M(CuSO4·5H2O)`; variables, Ans and history. The header's calculator button opens the same calculator as a floating window over any tool (a bottom sheet on phones) | `#calculator` |

### Adding a tool

1. Add its markup as a `<div class="app" id="…" hidden>` with a `.viewer` and a `.panel`.
2. Add one entry to `TOPICS` in the last `<script>` (site map + router). The header
   nav, the home page card and routing are all generated from that list.

### Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

### Deploy

Served by GitHub Pages from the `main` branch root:
https://cccccbt.github.io/chem-visualize/

