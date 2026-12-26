# Black holes branching off Kerr in quadratic gravity

**Arhan Canli** (Quantavane). Preprint, 26 December 2026, version 1.2: `paper/main.tex`, `paper/main.pdf`. Not peer reviewed.

## The question
Quadratic gravity, γR − αC² + βR², contains a massive spin-2 field of mass m besides the graviton. Every Kerr black hole is also a solution of this theory. Are there other rotating black holes near Kerr, and at which masses and spins do they begin?

## Whose ideas these are
- **O. J. C. Dias, G. Lingetti, P. Pani, J. E. Santos** ([arXiv:2304.01265](https://arxiv.org/abs/2304.01265)) say in print that the onset of the instability of a massive spin-2 field on a black hole signals a branch of solutions, for black strings and for holes of massive and Einstein-Weyl gravity, also with rotation.
- **R. Monteiro, M. J. Perry, J. E. Santos** ([arXiv:0903.3256](https://arxiv.org/abs/0903.3256), [arXiv:0905.2334](https://arxiv.org/abs/0905.2334)) computed the negative mode of the Kerr instanton for all spins and related it to the heat capacity at fixed angular velocity. This relation is the heart of the proof here.
- **W. E. East, N. Siemonsen** ([arXiv:2309.05096](https://arxiv.org/abs/2309.05096)) computed the critical mass on Kerr up to a/M = 0.998 and followed the instability in the full equations of Einstein-Weyl gravity. **T. May, W. E. East** ([arXiv:2509.13488](https://arxiv.org/abs/2509.13488)) did this for the superradiant instability.
- **H. Lü, A. Perkins, C. N. Pope, K. S. Stelle** ([arXiv:1502.01028](https://arxiv.org/abs/1502.01028)) found the second family of static holes. **R. Brito, V. Cardoso, P. Pani** ([arXiv:1309.0818](https://arxiv.org/abs/1309.0818)) constructed static holes with massive graviton hair in bimetric gravity. **A. Held, J. Zhang** ([arXiv:2209.01867](https://arxiv.org/abs/2209.01867)) studied the stability of the static holes of quadratic gravity.

The curve of critical masses is therefore known in numbers. What is added is proofs.

## The result
1. **At every spin.** For every j = J/M² with 0 ≤ |j| < 1 there is at least one value of mM at which black holes that are not Kerr (R = 0, R_ab ≠ 0) branch off Kerr. They form an analytic arc that ends at the Kerr hole. They are stationary, axisymmetric, regular at the horizon and asymptotically flat, and all of them have exactly this J/M². For j = 0 one gets back the known static holes. For each j ≠ 0 at least two such arcs begin at a Kerr hole, one for each sign of the amplitude of the wave, and mM lies between 2/11 and 9/2.
2. **Why.** On every Kerr hole the number of thresholds at which the massive field has all the symmetries of the Kerr metric (rotations about the axis, reflection at the equator, and t, φ reversed together), counted with multiplicity, is odd. It is one without rotation, and its parity cannot change, because the temperature and the angular velocity determine a Kerr hole.
3. **Up to |a|/M = 1 − 1/24000: one threshold and one family.** With our [paper on the number of thresholds](https://github.com/arhancanli/quantavane-kerr-number-of-thresholds) (above 2/5 with computer assistance) there is exactly one threshold at each of these spins, and it is an analytic function of the spin. All holes that branch off there form one analytic family with two parameters, J/M² and an amplitude. It contains static second holes near Schwarzschild.
4. **At all other masses Kerr is locally alone.** For each spin this holds for all but finitely many values of mM, among holes with the symmetries of Kerr; up to |a|/M = 1 − 1/24000 for all but exactly one. Near Schwarzschild no spatial symmetry is assumed, but the horizon has to have a constant temperature and a regular bifurcation sphere.
5. **A hole with J = 0 that is not spherical** exists arbitrarily close to one of the static second holes. This result uses computer-assisted theorems of our earlier preprints.
6. **By-product** in five-dimensional general relativity without matter: black strings that are not uniform, near every Kerr string.

## What is not shown
- The number of thresholds for |a|/M above 1 − 1/24000. It is odd, at least three for 0 < 1 − |a|/M ≤ 1/25000 (computer-assisted), and it tends to infinity near extremal spin ([paper on the number of thresholds](https://github.com/arhancanli/quantavane-kerr-number-of-thresholds)).
- How far the branch goes, on which side of the threshold the holes lie, whether they are stable, and what their mass and entropy are. What we know close to the threshold is in the [paper on stability](https://github.com/arhancanli/quantavane-kerr-branches-stability).
- Uniqueness farther away from Kerr, or, at spin different from zero, for holes that lack the reflection symmetry or the symmetry under t, φ → −t, −φ.
- That nature uses this theory. Its massive field is a ghost, that is, its kinetic term has the wrong sign.
- The search for earlier work has gaps; they are listed in the paper. There is no statement of priority.

## Changes in version 1.2
Theorems 1 to 6 of the paper and their proofs are unchanged. Added: Theorem 7 (one threshold and one family up to |a|/M = 1 − 1/24000) and Theorem 8 (at least two arcs at every spin, and 2/11 < mM < 9/2). Both use version 2.0 of the paper on the number of thresholds. Version 1.1 gave the range with exactly one threshold as |a|/M ≤ 1/2.

## Program
Python 3 with NumPy, about ten seconds:

    cd programs
    ./run_and_check.sh python3 kerr_thresholds.py

It computes the critical masses. The proofs do not use it. Floating point, no error bounds.

| a/M | 0 | 0.1980 | 0.5505 | 0.8000 | 0.8824 | 0.9396 | 0.9756 | 0.9945 |
|---|---|---|---|---|---|---|---|---|
| m M | 0.438081 | 0.446156 | 0.514171 | 0.670246 | 0.795524 | 0.966504 | 1.203008 | 1.547084 |

Converged to about 1e-6 up to a/M = 0.8, to about 1e-5 at 0.9756, and to a few units in the fifth decimal place at 0.9945. The curve agrees with the rounded values 0.44 and 1.73 of East and Siemonsen at a/M = 0 and 0.998. A run with a wrong coefficient is included as a control. It has to be rejected.

## How it was made
AI tools were used for assistance in all parts of this work: finding and writing the proofs, the program, the literature search, the internal checks and the text. The author takes responsibility for the content. Nobody outside the project has checked it.

## License
Text: CC BY 4.0 (`LICENSE`). Program: MIT (`LICENSE-CODE`).
