# Methods, derivations and honest limitations

Author: NIE, Zhenrong (independent researcher).
Prepared with AI assistance; the author reviewed all content and takes full responsibility.
Companion files: `compute_pyramid27.py`, `data/*.csv`, `data/pyramid27_result.json`.

---

## 1. Definitions and conventions

A **right square pyramid** with base edge `a` and apex above the centre of the base.

The slope angle `theta` is defined the way Egyptologists define the "angle of slope":
the angle between a **triangular face** and the **base plane**, measured in the vertical
cross-section that passes through the apex and the midpoints of two opposite base edges.
This convention matters — the alternative convention (angle of the *lateral edge*) gives a
much smaller number (~41.9° here) and mixing them up is the most common error in
pyramid-angle discussions.

Derivation, all from the right triangle (apex, base centre, midpoint of a base edge):

```
b = a/2                         half-base (the adjacent side)
H = b * tan(theta)              opposite / adjacent = tan
l = b / cos(theta)              hypotenuse = slant height
```

Lateral edge (apex to base corner) uses the horizontal distance from centre to corner,
`b*sqrt(2) = a/sqrt(2)`:

```
E = sqrt(H^2 + (b*sqrt(2))^2) = sqrt(H^2 + 2 b^2)
```

Volumes and areas are the standard formulas; the lateral area is four triangles of
base `a` and height `l`, i.e. `4 * (a*l/2) = 2*a*l`.

### Edge inclination (lateral edge above the base plane)

```
eps = atan( H / (b*sqrt(2)) )
```

### Dihedral angle between two adjacent faces

Computed from face normals. With `a = 2` (so `b = 1`, `H = tan theta`) and vertices
`P=(0,0,H)`, `A=(1,1,0)`, `B=(-1,1,0)`, `C=(1,-1,0)`, the normals of faces `PAB` and
`PAC` give, after simplification, the closed form

```
cos(delta) = -cos^2(theta)
```

Sanity check: for a regular octahedron the face slope is `theta = arctan(sqrt(2)) =
54.7356°`, so `cos^2 = 1/3` and `delta = arccos(-1/3) = 109.4712°`, the textbook octahedral
dihedral. The formula reproduces it exactly, which is the validation used in the script.

### Seked

Egyptians expressed slope as the **seked**: the horizontal run in *palms* for a vertical
rise of one *cubit*, with 1 cubit = 7 palms and 1 palm = 4 fingers.

```
seked_palms = 7 / tan(theta)
```

---

## 2. What `51.8°` actually is — the central finding

Three different angles are routinely conflated in popular writing. They are **not** equal.

| Label | Value | Source |
|---|---|---|
| Measured face slope of Khufu (Petrie 1883) | 51° 50' 40" = **51.84444°** | survey figure, secondary sources |
| Canonical Egyptian slope, seked = 5 palms 2 fingers = 5.5 palms | **51.84277°** = 51° 50' 34" | `arctan(7/5.5)` |
| Value used in this study | **51.80000°** | study parameter |

`51.8°` is therefore **not** the pyramid's angle. It is a rounded value that sits
**0.04277° = 2.566 arcmin below** both the measured slope and the canonical seked slope.
Two consequences, both computed for `a = 27`:

- Height is smaller by **0.026378 u = 0.1535 %**; volume smaller by the same 0.1535 %.
- The implied seked is **5.508457 palms = 5 palms 2.034 fingers**, i.e. 0.034 fingers
  (≈ 1/117 of a palm) flatter than the canonical 5 palms 2 fingers.

That last line is the interesting one: `51.8°` is an extremely close *decimal*
approximation to the Egyptian 5-palm-2-finger slope — closer, in seked terms, than most
rounded figures suggest — while simultaneously being measurably *not* the angle recorded
for Khufu. Both statements are true and they are not in conflict.

The script reports this gap rather than hiding it, and the sensitivity table lets anyone
see how fast the geometry changes across that gap.

## 3. Sensitivity: how much 2.6 arcmin matters

At `a = 27`, `dH/dtheta` ≈ **+0.061748 u per +0.1°**. So the 2.566 arcmin
(= 0.04277°) shortfall is worth 0.026378 u of height.

Because `H` is linear in `a`, the same angular gap is proportionally larger on a real
monument. At Khufu's base of 230.33 m the script computes:

- `dH/dtheta` = **+0.5278 m per +0.1°**
- the 2.566 arcmin gap costs **0.2250 m** of height

That is roughly one to two courses of casing blocks. Judging an ancient slope from a
rounded decimal angle is therefore not robust; the seked, or the raw height/base pair, is
the sturdier quantity. This is the main practical reason the dataset reports the gap
instead of quietly rounding it away.

## 4. The pi observation, tested and kept in proportion

The ratio `perimeter / height = 4a / ((a/2) tan theta) = 8 / tan(theta)` depends on the
**slope alone** — the base edge cancels. This is verified numerically as self-check 6
(`a = 7` and `a = 27` give the identical ratio).

The ratio equals `2*pi` exactly when

```
8 / tan(theta) = 2*pi   =>   tan(theta) = 4/pi   =>   theta = arctan(4/pi) = 51.853974°
```

i.e. **51° 51' 14.3"**. Measured deviation from `2*pi`, computed by the script:

| Slope | theta | deviation from 2pi |
|---|---|---|
| This study (51.8) | 51.800000° | **+0.1941 %** |
| Canonical seked 5.5 | 51.842773° | +0.0402 % |
| Khufu, Petrie | 51.844444° | +0.0342 % |
| pi-exact slope | 51.853974° | 0 % |

Two conclusions follow, and they are the opposite of the popular claim:

1. The near-2*pi ratio is an **arithmetic property of any slope close to seked 5.5**, not
   an independent signal. Any pyramid built at that slope shows it automatically.
2. Rounding the slope to `51.8°` moves the ratio **further** from `2*pi` (+0.1941 %, about
   five times worse than the canonical angle), because the pi-exact slope is slightly
   *steeper* than seked 5.5. If anything were encoding pi, 51.8° is the wrong way to
   round it.

## 4b. Runtime self-checks

The script refuses to finish unless all seven checks pass (`raise AssertionError`
otherwise). Output on the current run: **7/7 passed**.

| Check | Asserts | Value |
|---|---|---|
| `octahedron_dihedral` | formula vs `arccos(-1/3)` | 109.471220634491 |
| `limit_theta_90` | vertical wall -> dihedral 90° | 90.000000000000 |
| `limit_theta_0` | flat sheet -> dihedral 180° | 179.999998792582 |
| `slant_identity` | `l^2 = H^2 + b^2` | 476.559118032459 |
| `lateral_edge_identity` | `E^2 = H^2 + a^2/2` | 658.809118032459 |
| `pi_ratio_scale_invariant` | ratio independent of `a` | 6.295379229760 |
| `seked_roundtrip` | seked -> angle -> seked | 51.800000000000 |


## 5. What is NOT claimed

Stated explicitly so this dataset cannot be misread:

1. **No archaeological claim.** Nothing here was surveyed, excavated or measured by the
   author. Every external figure is a secondary-source number, cited as such.
2. **`27` has no asserted provenance.** The value 27 is a **parameter chosen for this
   study**, unit-neutral. It is deliberately not equated with any known dimension of any
   real pyramid. In particular, if `27` were read as Egyptian royal cubits (0.5236 m,
   itself a disputed value) it gives `a = 14.137 m`, `H = 8.983 m` — which matches nothing
   at Giza. Khufu's base is conventionally given as 440 cubits, not 27 of anything.
   Any reader who has a documented source for a "27" figure should state it before
   reusing this model as a scale claim.
3. **No precision claim.** The reference figures for Khufu (230.33 m, 146.59 m) come from
   19th- and 20th-century surveys and are quoted by secondary sources with spread of
   several centimetres between publications. Results are printed to 6 decimals only so the
   arithmetic is checkable; that is *not* a claim that the physical reality is known to
   6 decimals.
4. **The 7.6 mm residual is a formula check, not a discovery.** Feeding Petrie's angle and
   base into `H = b*tan(theta)` reproduces the published height to within 7.6 mm. That
   verifies the code and confirms the published figures are mutually consistent — it tells
   us nothing new about the pyramid.

## 6. Reproducing

```
python compute_pyramid27.py
```

Python 3 (developed on 3.14). Standard library only — `math`, `json`, `csv`, `pathlib`.
No network, no third-party packages, no external data fetched at run time. The script
deterministically rewrites the four files under `data/`. Every printed number in
`README.md` is a copy of a line from that run.

## 7. Reference values and their standing

- Khufu base 230.33 m, original height 146.59 m, face slope 51° 50' 40" — Flinders Petrie's
  survey figures as transmitted by modern secondary sources. Not independently verified by
  the author; different publications give slightly different values.
- Seked definition and the 1 cubit = 7 palms, 1 palm = 4 fingers system — standard
  Egyptological account of the Rhind Mathematical Papyrus slope method.
- Royal cubit 0.5236 m — used **only** as an illustrative probe, value disputed in the
  literature.
- Octahedral dihedral `arccos(-1/3) = 109.4712°` — elementary solid geometry, used as the
  correctness check for the dihedral formula.

Anyone reusing this dataset should replace the secondary figures with primary survey
sources if the argument ever becomes load-bearing.
