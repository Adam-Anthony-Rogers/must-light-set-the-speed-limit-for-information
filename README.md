# Must light set the speed limit for information?

**Quotiens Research Series · Zenodo v4 · manuscript revision 12**  
Adam Anthony Rogers · Quotiens Press · Edition dated **31 December 2026**

[Latest GitHub release](https://github.com/Adam-Anthony-Rogers/must-light-set-the-speed-limit-for-information/releases/tag/v4) · [Zenodo DOI 10.5281/zenodo.25858615](https://doi.org/10.5281/zenodo.25858615)

[Read the PDF](https://github.com/Adam-Anthony-Rogers/must-light-set-the-speed-limit-for-information/releases/download/v4/Quotiens-Research-Series-Light-N12-v12.pdf) · [LaTeX source](https://github.com/Adam-Anthony-Rogers/must-light-set-the-speed-limit-for-information/releases/download/v4/Quotiens-Research-Series-Light-N12-v12.tex) · [Source ZIP](https://github.com/Adam-Anthony-Rogers/must-light-set-the-speed-limit-for-information/releases/download/v4/Quotiens-Research-Series-Light-N12-v12.zip)

A finite dispersion record constrains the parameter governing a signal front within stated Lorentz-oscillator models. The revised 22-page article also studies timing resolution near light speed. The results provide no evidence of superluminal communication.

AI tools assisted with editing and computation. Independent human peer review remains outstanding.

Original report published on 28 December 2026; version 1 appeared 27 December 2026. Prior files, releases, commits and priority dates are retained.

<details>
<summary>Previous edition information (archived; retained for provenance)</summary>

# Must light set the speed limit for information?

*A Silly Toy and a Serious Question*

**Quotiens Research Series · Mathematical physics**  
Adam Anthony Rogers · Swanson Reed, Fort Worth, Texas, USA  
Published 28 December 2026 by Quotiens Press · Version 2

[Read the paper](Must-Light-Set-the-Speed-Limit-for-Information.pdf) · [Technical supplement](Technical-Supplement.pdf) · [Replication files](Replication-Files.zip) · [Zenodo](https://doi.org/10.5281/zenodo.25730568)

## Which pulse arrives first?

Two optical models agree on the speed of light at low frequencies and on how that speed begins to change. Over the same distance, a reference pulse arrives first in one model and last in the other. The difference depends on a high-frequency limit that these readings leave undetermined.

The paper asks how many further measurements would decide the order. For a lossless Maxwell model with at most N resonances, the worst case requires 2N + 1 exact scalar conditions on squared slowness, including the static reading. With exact static calibration, a finite ceiling on squared resonance frequencies and uniform errors in measured values, an optimal design with 2N positive samples matches the full band’s sharp first-order error multiplier. In the two-resonance example the multiplier falls from 839 for equal spacing to about 462.264.

A separate toy model distinguishes a signal front from the time at which a receiver can read a bit. The calculation assumes a preferred time and an additional hypothetical channel. It gives no evidence that information travels faster than light in vacuum.

| Question | Paper | Supplement |
| --- | --- | --- |
| What can a finite record determine? | pp. 2–5 | |
| Which measurements give the sharp error bound? | pp. 6–9 | p. S2 |
| Can electrical measurements miss a faster mode? | pp. 10–16 | p. S3 |
| Can a receiver miss an earlier arrival? | pp. 17–22 | p. S4 |
| What was verified and which assumptions remain? | pp. 23–24 | p. S1 |

## Reproduce the calculations

Extract [Replication-Files.zip](Replication-Files.zip) to a clean directory. From that directory, use Python 3.12 in a virtual environment and run the following commands.

```sh
python -m pip install -r requirements.txt
python reproduce.py
```

The runner compares the outputs of four programs with archived logs. The programs check interpolation, optimal sampling, finite-grid linear programs and the receiver calculation. Computational checks do not establish the continuum theorem or constitute an experiment. Page 23 records the author’s contribution, interests, AI assistance and review status. Independent human peer review remains outstanding.

## Build the documents

Use XeLaTeX with a current TeX Live installation. Run it twice on each standalone source to resolve the internal links.

```sh
xelatex -no-shell-escape -halt-on-error Must-Light-Set-the-Speed-Limit-for-Information.tex
xelatex -no-shell-escape -halt-on-error Must-Light-Set-the-Speed-Limit-for-Information.tex
xelatex -no-shell-escape -halt-on-error Technical-Supplement.tex
xelatex -no-shell-escape -halt-on-error Technical-Supplement.tex
```

## Citation and history

Rogers, Adam Anthony (2026). *Must light set the speed limit for information?* A Silly Toy and a Serious Question. Quotiens Research Series, version 2. Quotiens Press. [10.5281/zenodo.25730568](https://doi.org/10.5281/zenodo.25730568).

[Version 1](https://doi.org/10.5281/zenodo.25709119) appeared on 27 December 2026 as *Identical electromagnetic records with different maximum signal speeds*. This version corrects the publication category to Quotiens Research Series. It adds the optical inverse problem and optimal sampling results, revisits the projected transport model and specifies the receiver’s initial conditions.

The cited book is *Principles of Recorded Analysis*, third edition, [10.5281/zenodo.25706431](https://doi.org/10.5281/zenodo.25706431).

© 2026 Adam Anthony Rogers. The deposited material is available under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).


</details>
