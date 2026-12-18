# chem-visualize

Interactive chemistry visualizations in the browser.

`index.html` is a single static page with no build step; libraries and fonts load
from CDNs. The header bar switches between tools, grouped by topic, and the home
page (`index.html` or `#home`) lists them all.

Every tool has a short **How to use** tour that points at its real controls one at a
time. It opens by itself the first time a tool is visited (there is a checkbox to stop
that), and from the header's How to use button or the <kbd>?</kbd> key any time after.
3D and drag-to-use views also show a one-line hint until they have been used.

Main actions can be done on the picture itself, not only from the side panel:

- **Titration** — click the burette's tap for one drop, keep it pressed to pour; the same
  buttons (1 drop, +0.5 mL, +1 mL, hold to pour) sit under the bench, <kbd>Space</kbd>
  adds a drop and holding <kbd>↓</kbd> pours. The add-titrant card is the first thing in
  the panel; in Unknown sample, *Record end point* is at the top of the viewer.
- **Buffers** — click an HCl or NaOH dropper to add 1 mL to both beakers (hold to keep
  dripping); in the titration view, click the burette to start and stop.
- **Ideal gas law** — drag the piston handle (V), drag the thermometer (T), hold the + / − buttons on the gas valve (n), or drag the point along the graph.
- **Osmosis** — drag the piston down on the U-tube; it snaps to ΔΠ, where osmosis stops.
- **Bomb calorimeter** — click the ignition unit to burn the sample.
- **Dissolving** and **Acid–base theories** — ‹ › in the viewer step through the animation.
- **Salt hydrolysis** — ‹ › (or clicking the beaker, or ← →) step through dissolving, the ion that reacts and the pH;
  drag along the pH-vs-concentration chart; in Predict, the Acidic / Neutral / Basic buttons sit under the rule table.

| Topic | Tool | URL |
| --- | --- | --- |
| Atomic structure | Atomic Orbital Viewer — every occupied orbital of an element or ion in 3D | `#orbitals` |
| Atomic structure | Quantum Number Explorer — one orbital from n, l, mₗ, mₛ | `#quantum` |
| Atomic structure | Periodic Trends — the periodic table as a 3D bar chart | `#trends` |
| Chemical bonding | Lewis Structure Viewer — Lewis structure from a formula, step by step, with formal charges, resonance and VSEPR shape | `#lewis` |
| Chemical bonding | VSEPR Model — 3D electron-domain geometry with lone pairs and bond angles; optional polarity view (bond dipoles, net dipole, δ+/δ−) | `#vsepr` |
| Chemical bonding | Valence Bond Theory — hybrid orbitals forming σ bonds, with orbital diagrams; σ and π overlap (overlap and bonding-orbital views) with an energy curve | `#vbt` |
| Chemical bonding | Molecular Orbital Theory — MO diagrams in two modes: General (two identical atoms, any number of valence electrons, 1s or 2s + 2p, with or without s–p mixing) and Molecules (H₂–Ne₂ and ions); bond order and magnetism; 3D bonding/antibonding orbitals | `#mo` |
| Gases | Ideal Gas Law — a cylinder of gas with a piston, thermometer, pressure gauge and valve, beside a live graph. Boyle’s (P vs V), Charles’s (V vs T, extrapolated to 0 K), Gay-Lussac’s (P vs T) and Avogadro’s (V vs n) laws, each holding two variables constant, or set any three of P, V, n, T and solve PV = nRT for the fourth. Sliders tagged *you change* / *held constant* / *calculated*; state 1 → state 2 with the before-and-after (combined gas law) working; atm, kPa or mmHg; He, Ne, Ar, N₂, O₂, CO₂ with density and u<sub>rms</sub>; STP and 25 °C presets | `#gas` |
| Solutions | Dissolving — the three steps (separate solute, separate solvent, mix) with ΔH₁, ΔH₂, ΔH₃ and ΔH<sub>soln</sub>; set solute–solute, solvent–solvent and solute–solvent strengths or pick a real pair | `#dissolve` |
| Solutions | Solubility Curves — g per 100 g water against temperature; drag a point for unsaturated / saturated / supersaturated, beaker view, cool or heat to see how much crystallizes | `#solubility` |
| Solutions | Osmosis — U-tube with a semipermeable membrane and a close-up of water molecules crossing it; osmotic pressure Π = iMRT worked out, a piston to stop osmosis or force reverse osmosis, molar mass from Π; red blood cells in hypotonic, isotonic and hypertonic solutions | `#osmosis` |
| Acids and bases | Acid–Base Theories — Arrhenius, Brønsted–Lowry and Lewis, animated molecule by molecule. Arrhenius: HCl, CH<sub>3</sub>COOH, NaOH, Ba(OH)<sub>2</sub> ionizing in water, HCl + NaOH neutralization with a NaOH-volume slider, and NH<sub>3</sub> as the case it can't explain; pH and the indicator scale. Brønsted–Lowry: pick any acid and base from a Kₐ ladder of conjugate pairs, watch the proton move (curved electron arrows), conjugate pairs, K = Kₐ(acid) ÷ Kₐ(conj. acid), forward or reverse. Lewis: H⁺, BF<sub>3</sub>, AlCl<sub>3</sub>, CO<sub>2</sub> and metal ions with NH<sub>3</sub>, H<sub>2</sub>O, OH⁻, F⁻, Cl⁻, CN⁻ forming coordinate bonds, adducts and complex ions, with an orbital picture. A nested-sets diagram shows which theories cover each example | `#acidbase` |
| Acids and bases | Salt Hydrolysis — build a salt from any cation (Na⁺, K⁺, NH₄⁺, CH₃NH₃⁺, C₅H₅NH⁺, Al³⁺, Fe³⁺) and anion (Cl⁻, NO₃⁻, F⁻, NO₂⁻, CH₃COO⁻, OCl⁻, CN⁻, CO₃²⁻, HCO₃⁻, H₂PO₄⁻, HSO₄⁻) or pick a common one. Molecules: the crystal dissolves, spectator ions fade, the conjugate acid/base trades a proton with water (OH⁻ or H₃O⁺), with each ion's reaction and K, a pH meter and universal indicator. Calculate pH: K<sub>b</sub> = K<sub>w</sub>/Kₐ, ICE table with the 5 % rule or the quadratic, ½(pKₐ + pKₐ′) for amphiprotic anions and weak–weak salts, the exact pH against concentration and every species at equilibrium. Predict: acidic, neutral or basic quiz with a 2 × 3 rule table that fills in as you answer | `#salt` |
| Acids and bases | Buffers — a weak acid + its conjugate base (or a weak base + its conjugate acid). Add acid or base: the same 1.00 M HCl/NaOH drips into a buffer and into plain water, molecule by molecule (the proton hops to the conjugate base or the weak acid), with pH-vs-added curves, the react-then-Henderson–Hasselbalch working and buffer capacity. Titration curve: weak acid with NaOH or weak base with HCl at 0.0100/0.100/1.00 M, buffer region, half-equivalence pH = pKₐ, equivalence point, worked calculation for each region, indicators colouring the flask, strong-acid comparison. Make a buffer: target pH → which pair (pKₐ ± 1 ladder), ratio, amounts, two recipes, capacity β against pH | `#buffer` |
| Acids and bases | Titration — a lab bench (burette on a stand, Erlenmeyer flask on a stirrer, pH meter): drops and streams of titrant, indicator colour with transient patches near the end point. Titration curve: HCl, HF, HNO<sub>2</sub>, CH<sub>3</sub>COOH, HOCl, HCN, oxalic, sulfurous, ascorbic, carbonic and phosphoric acid with NaOH; NaOH, methylamine, NH<sub>3</sub>, pyridine and Na<sub>2</sub>CO<sub>3</sub> with HCl; any sample/titrant concentrations and volume; dpH/dV, species strip, buffer regions, half-equivalence pH = pKₐ, every equivalence point (with or without a clear jump), working for each region, indicators with end point and error. Compare curves: strength, concentration or your own picks, with a table. Unknown sample: titrate by hand, read the burette, record the end point and get your concentration (and optionally identity) marked | `#titration` |
| Thermodynamics | Bomb Calorimeter — animated cutaway with q = C·ΔT → ΔU → ΔH | `#calorimeter` |
| Thermodynamics | Gibbs Free Energy — two views. ΔG° = ΔH° − TΔS° against temperature for real reactions (ice melting, boiling, N₂O₄, a cold pack, limestone, iron smelting, the Haber process, methane, peroxide, diamond, ozone) or your own ΔH°/ΔS°, with the four sign cases, the crossover T = ΔH°/ΔS°, K and a worked calculation from formation tables. And G of a reacting gas mixture against the extent of reaction: its slope is ΔG = ΔG° + RT ln Q, its minimum is Q = K; change T and P to watch the equilibrium move, plus ΔG° ↔ K ↔ E° | `#gibbs` |
| Reference | Exam Appendix — General Chemistry II constants, equations and Kₐ tables | `#appendix` |
| Reference | Scientific Calculator — trig, logs, powers, roots, factorials; answers in Auto / sig figs / Sci / Fix; constants (R, N<sub>A</sub>, h, F…) and unit factors (atm, torr, cal, eV); molar masses with `M(CuSO4·5H2O)`; variables, Ans and history. The header's calculator button opens the same calculator as a floating window over any tool (a bottom sheet on phones) | `#calculator` |

### Adding a tool

1. Add its markup as a `<div class="app" id="…" hidden>` with a `.viewer` and a `.panel`.
2. Add one entry to `TOPICS` in the site map + router `<script>`. The header
   nav, the home page card and routing are all generated from that list.
3. Add its tour to `GUIDES` in `<script id="tour">`: a few steps, each pointing at a CSS
   selector or at a place on a canvas (a function in `window.GUIDE_AT`), plus an optional
   one-line viewer hint.

### Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

### Deploy

Served by GitHub Pages from the `main` branch root:
https://cccccbt.github.io/chem-visualize/

