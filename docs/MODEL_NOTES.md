# Model notes — LAB 46 Nanotechnology & MEMS Engineering Lab

Educational simplified/approximate models only. Nothing here is a real
measurement, fabrication design, or a substitute for FEM/TCAD, process
qualification, or a specialist engineer. المطور مرتضى / Developer Mortada.

## ملخص بالعربية
كل النماذج تعليمية مبسّطة/تقريبية موسومة: Brus بمعاملات مواد تقريبية يبالغ عند R الصغير وفجوة Si غير مباشرة؛ عارضة أويلر–برنولي وانهيار صفيحة متوازية يهمل الحواف وδ في Fe ميكانيكية فقط؛ مقياس تسارع بضوضاء براونية فقط وΔC غير معرّفة عند تلامس الفجوة؛ جسيمات Stokes بلا انزلاق مع تحذير Re؛ أغشية √(Dt) مرتبة مقدار وRs بغشاء منتظم؛ نفق حاجز مستطيل نسبي؛ هيرتز بلا التصاق وليس Oliver–Pharr؛ CSV صارم بلا تطبيع صامت وإحصاء مُقاس ضد الفيض وعيّنة اصطناعية موسومة. ليست قياسات حقيقية ولا تصميم تصنيع.

Constants are exact SI where defined (h, c, e, kB) and CODATA values for
mₑ and ε₀. g₀ = 9.80665 m/s². hc = 1239.841984 eV·nm.

## 1. Quantum dot — Brus equation
E(R) = Eg + h²/(8R²)·(1/me* + 1/mh*) − 1.8e²/(4πεε₀R); λ = hc/E;
aB = ε·(m₀/μ)·a₀ with 1/μ = 1/me* + 1/mh* (masses relative to m₀).
Preset parameters are **approximate and labelled**, editable in the UI:
CdSe (Eg 1.74 eV, me* 0.13, mh* 0.45, ε 10.2), ZnO (3.37, 0.24, 0.59, 8.5),
Si (1.12, 0.26, 0.49, 11.7). Literature values vary by source, temperature
and crystal phase. The surface-polarization term of fuller Brus treatments
is omitted. Effective-mass and continuum-dielectric approximations weaken
for R ≪ aB and especially below ~1–1.5 nm, where Brus typically
overestimates confinement energy; real spectra also depend on shape, size
distribution, surface ligands/passivation, strain and Stokes shift.
Reference check: CdSe, R = 3 nm → E = 2.070 eV, λ = 599 nm, aB = 5.35 nm.

## 2. MEMS cantilever
Euler–Bernoulli, small deflection, ideal clamp, uniform rectangular section:
I = w·t³/12, k = 3EI/L³, m_beam = ρLwt, meff = 0.2427·m_beam + m_tip
(first-mode factor for a uniform cantilever), f₀ = √(k/meff)/(2π),
δ = F/k, σmax = 6FL/(w·t²) at the root. Residual stress, anchor compliance,
undercut, large deflection, squeeze-film/air damping and higher modes are
not included. Pull-in V = √(8k·g³/(27ε₀A)) and Fe = ε₀A·V²/(2(g−δ)²) use a
**labelled parallel-plate model** (A = L·w): fringing fields, the deflection
distribution along the beam, beam curvature and dielectric charging are
neglected, so both are order-of-magnitude estimates. The UI warns past
δ > g/3 (parallel-plate instability), V ≥ V_pull-in, δ ≥ g (force
undefined), and δ > 0.1L (linear theory weakening).
Reference check: Si-like 200×20×2 µm, E = 170 GPa → k = 0.85 N/m,
f₀ = 68.99 kHz, δ(1 µN) = 1.176 µm, σmax = 15.0 MPa, V_pull-in(g = 2 µm) = 7.54 V.

## 3. MEMS accelerometer (labelled simplified)
Single-axis mass–spring–damper: f₀ = √(k/m)/(2π), x/g = m·g₀/k,
C₀ = ε₀A/g, differential small-signal ΔC/g ≈ 2C₀·(x/g)/g, and
thermomechanical Brownian acceleration noise density
a_n = √(4kB·T·ω₀/(m·Q)) in m/s²/√Hz, reported in µg/√Hz.
Readout electronics noise, 1/f noise, cross-axis sensitivity, temperature
drift, and packaging stress are **not** included; Q and T are user inputs.
Reference check: m = 5 µg, k = 0.5 N/m, Q = 100, T = 298.15 K →
f₀ = 1591.5 Hz, 0.0981 µm/g, C₀ = 177.1 fF (A = 0.04 mm², g = 2 µm),
ΔC/g = 17.37 fF/g, a_n = 1.85 µg/√Hz.

## 4. Nanoparticles
Smooth monodisperse spheres: S/V = 6/d, SSA = 6/(ρd),
Stokes–Einstein D = kB·T/(3π·η·d), Stokes settling
vs = (ρ−ρf)·g₀·d²/(18η) (negative = rising/creaming), Péclet Pe = |vs|·d/D
(characteristic length = d, stated in the UI), 1-hour RMS diffusion length
√(2D·3600). Continuum/no-slip assumptions weaken at very small sizes and
with adsorbed layers, surface charge, non-spherical shapes and aggregation;
real suspensions need DLS/zeta characterization, not this estimate.
Reference check: d = 20 nm, ρ = 5000 kg/m³, η = 1 mPa·s, T = 298.15 K →
S/V = 0.300 nm⁻¹, SSA = 60.0 m²/g, D = 2.184×10⁻¹¹ m²/s,
vs = 8.72×10⁻¹⁰ m/s, Pe = 7.98×10⁻⁷ (diffusion-dominated).

## 5. Thin films & diffusion
D(T) = D₀·exp(−Ea/(kB·T)) with user-supplied D₀, Ea (mechanism-dependent:
bulk/grain-boundary/surface values differ by orders of magnitude);
diffusion length √(D·t) is an order-of-magnitude scale, **not** a full Fick
solution with boundary conditions and concentration profiles. Sheet
resistance Rs = ρ/t assumes a uniform film with bulk resistivity; ultrathin
films show higher ρ from surface/grain-boundary scattering
(Fuchs–Sondheimer / Mayadas–Shatzkes), not included. Deposited thickness =
rate × time assumes a constant calibrated rate.
Reference check: ρ = 1.7×10⁻⁸ Ω·m, t = 100 nm → Rs = 0.170 Ω/sq.

## 6. Quantum tunneling / STM
Rectangular-barrier model, free-electron mass, single effective barrier φ:
κ = √(2mₑφ)/ħ, transmission T ≈ exp(−2κd) (relative order of magnitude),
current ratio for +0.1 nm = exp(−2κ·0.1 nm), decade distance = ln(10)/(2κ).
Bias voltage, real barrier shape/image potential, tip/sample density of
states, resonances and matrix elements are neglected; this is **not** an
absolute STM current.
Reference check: φ = 4 eV → κ = 10.25 nm⁻¹, T(d = 0.5 nm) = 3.55×10⁻⁵,
one-decade distance = 0.112 nm.

## 7. Hertz / AFM contact (labelled simplified)
Elastic sphere-on-half-space: a = (3FR/(4E*))^(1/3), p_max = 3F/(2πa²),
k_contact = 2E*·a, δ = a²/R. Adhesion (JKR/DMT), plasticity, roughness,
viscoelasticity and finite-thickness effects are neglected. This is
explicitly **not** a substitute for full Oliver–Pharr nanoindentation
analysis (no load–displacement curve, hardness or unloading modulus).
Reference check: R = 20 nm, E* = 50 GPa, F = 100 nN → a = 3.11 nm,
p_max = 4.95 GPa, k_contact = 310.7 N/m, δ = 0.483 nm.

## 8. Particle-size CSV (strict)
One column, header exactly `diameter_nm`. Every non-empty row must be a
single decimal number (scientific notation allowed), finite and > 0.
Malformed, non-numeric, ≤ 0, non-finite, overflow (`1e999`), underflow to
zero (`1e-999`), extra columns, or a wrong header reject the **whole**
input with a row-naming message — nothing is silently dropped, clamped or
normalized. At least two rows are required. Statistics: mean, median,
sample standard deviation (n−1), D10/D50/D90 by linear-interpolation
percentiles, CV = std/mean, min/max, and a canvas histogram. The built-in
sample is **synthetic and labelled** as such in the UI, the event log and
exports (`csv.synthetic: true`); it is not a measurement.

## 9. Export
CSV/JSON of all current inputs and computed results (plus CSV statistics
when analyzed) is generated in the browser and downloaded. Text values in
the CSV are sanitized against spreadsheet formula injection. Project-local
data is not sent to the Sabouna service; only general questions typed into
the assistant panel are POSTed to the Sabouna assistant endpoint.
