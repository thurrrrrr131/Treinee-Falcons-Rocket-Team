# Falcons Rocket Team — Trainee Work (Trajectory)

Trajectory and propulsion simulations developed as a trainee in the Falcons / Falcon-6 Rocket Design team at the Federal University of Itajubá (UNIFEI), Itabira campus, Brazil.

Working in the Trajectory sector, in partnership with the Motor and Propulsion sector, I translated geometric and propulsive parameters into flight metrics for our 500 m-class rocket, **Zezé**. The central questions were:

- How does the nozzle throat radius affect flight performance, and what size is most efficient within its physical limits?
- Which parameters change with the number of propellant grains, and what happens when they change while keeping the rest of the rocket the same?

## Contents

### Notebooks (`treinee/`)

- **`Zeze_triturado.ipynb`** — full-flight simulation of the Zezé rocket with [RocketPy](https://docs.rocketpy.org/), using real atmospheric data from NOAA's GFS model (with an ISA standard-atmosphere fallback), the team's drag curves, and the motor thrust curve.
- **`simulador_raio_bocal_real-v5.ipynb`** — the latest version of the nozzle-throat-radius simulator. Earlier versions (`simulador_raio_bocal.ipynb` and `-v2` … `-v4`) are kept in `archive/notebooks/`. They model the internal ballistics of the KNSB propellant with the official grain geometry, generate new thrust curves for different throat radii, and run a parametric sweep to find the most efficient throat size under a safe chamber-pressure limit, comparing apogee, total impulse, chamber pressure, and expansion ratio against the original design (original throat radius: 2.90 mm). Later versions embed the team's real files and launch conditions so they run directly in Google Colab, including a fixed official atmosphere/wind dataset for reproducibility (~515.35 m AGL apogee).

> Note: the notebooks were written in Portuguese for my own understanding while learning simulation and Jupyter Notebook.

### Data files (`data/`)

- **`drag-curve-mach-off.csv`** / **`drag-curve-mach-on.csv`** — aerodynamic drag curves (drag coefficient vs. Mach), with and without Mach correction.
- **`jorge-motor-thrust-curve.eng`** — thrust curve of the “Jorge” motor (I283 class) in RASP `.eng` format: thrust over time, second by second.
- **`zeze-lasc-2026.kml`** — KML file with the rocket's trajectory/landing geography (Google Earth format).

### Presentation

- **`Apresentacao_Treinee- 12_11_26 (1).pdf`** — trainee presentation/report with the Trajectory sector's simulation results, including the physical limits of the throat radius (it must stay smaller than the 7.30 mm nozzle exit radius, otherwise the divergent section disappears) and the effects of changing grain quantities.

## Technologies

- Python, Jupyter Notebook / Google Colab
- RocketPy, NumPy, SciPy, Matplotlib
- NOAA GFS atmospheric data

## What this demonstrates

- Flight simulation with real weather data
- Internal ballistics modelling of a solid (KNSB) motor
- Parametric studies and optimization under physical and safety constraints
- Technical reporting and teamwork across engineering sectors

## Author

**Arthur Mendes Ferreira** — Computer Engineering student at UNIFEI (Itabira, Brazil), trainee in the Falcons Rocket Team.
