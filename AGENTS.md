# Contributor rules

This is a public portfolio of thermal-engineering case studies. These rules cover how pages are built and what may be published.

## Structure

- The root `README.md` presents the lead case study and links every other case.
- Each further case lives in its own folder with a `README.md` and a `figures/` subfolder.
- Each case README opens with the result in one or two sentences, then covers geometry and loads, the main finding, checks on the prediction, and validation status.

## Figures

- Export figures as PNG at 300 DPI, sized to be legible at the width GitHub renders them.
- Label every axis with its quantity and unit. Use the same colour scale wherever two fields are compared.
- Give every image alt text that states what the figure shows.

## Numbers and claims

- Keep numerical verification and measured validation separate. Simulation results are labelled as predictions. Say plainly when bench measurements are still pending.
- Quote mesh-convergence and energy-balance checks with the numbers behind them.
- Cite published benchmarks by author and year, with a DOI where available.

## Publishing

- Publish a case only when its data and every figure it references are complete.
- Do not commit native model files, solver caches, logs or binaries over 5 MiB.
- Stage files by path; do not use `git add .`. Run `git pull --ff-only` before pushing, and never force-push.
- Keep this repository free of personal information, local or cloud file paths, and internal working notes.
