# CLAUDE.md

## What this is

EqVIO (van Goor, Mahony, "EqVIO: An Equivariant Filter for Visual Inertial Odometry", T-RO 2023): a monocular
visual-inertial odometry filter built on an equivariant filter (EqF) with the VI-SLAM symmetry group. C++20 library and
two programs, no ROS needed. The feature front end is the authors' GIFT library (GFTT + Lucas-Kanade).

## Layout

- `src/VIOFilter.cpp`, `src/mathematical/` - the filter: state, group, EqF matrices, three landmark coordinate charts
  (`coordinateSuite/`: Euclidean, inverse depth, normal).
- `src/main_opt.cpp` -> `eqvio_opt`: runs a dataset (`--mode asl|uzhfpv|anu|ros|hilti`, `--start` seconds, `--timing`,
  `--output`). `src/main_sim.cpp` -> `eqvio_sim`: built-in simulation, configured by the `sim:` block.
- `src/dataserver/` - one reader per dataset format; reading runs in its own thread, processing is offline.
- `configs/` - tuned settings for EuRoC and UZH-FPV and the authors' results for both (`EQVIO_results_*.yaml`).
- `scripts/` - Python: `run_and_analyse_dataset.py`, `analysis_tools.py` (alignment and RMSE with the authors' `pylie`),
  `euroc_sequences.yaml` (start times: Machine Hall sequences start after the calibration motion).
- `external/` - submodules GIFT, LiePP, argparse (ssh URLs). `libs/visualisation` - freeglut viewer (`--display`).
- `test/` - googletest unit tests.

## Build / run (upstream)

```bash
cmake -S . -B build && cmake --build build -j8      # GIFT sets RelWithDebInfo if no build type is given
build/eqvio_opt <euroc>/V1_01_easy/ configs/EQVIO_config_EuRoC_stationary.yaml --mode asl --timing
build/eqvio_opt <euroc>/MH_01_easy/ configs/EQVIO_config_EuRoC_stationary.yaml --mode asl --start 40
```

Dataset paths of the `asl` mode need the final slash. `IMUState.csv`: time, position, quaternion (w x y z), body velocity.

## Docker (replication)

- `Dockerfile` (ubuntu:22.04, CPU only): Ubuntu's OpenCV 4.5.4 and Eigen 3.4.0, the submodules cloned over https at
  the recorded commits, `pylie` 1feb1cc, googletest v1.15.2. ROS support is off; bags are converted instead.
- `docker/run_demo.sh` (default CMD): EuRoC tables if `/data/<sequence>/mav0` exists, else unit tests and simulation.
- `docker/run_euroc.py`: runs `eqvio_opt` with the authors' config and start times, evaluates with the authors' scripts,
  prints ours / authors / paper (Tables 3 and 4), adds an independent SE(3), yaw and Sim(3) alignment.
  `--runs N`, `--config FILE`, sequence names as arguments.
- `docker/bag_to_asl.py`: EuRoC bag to ASL folder. `docker/check_simulation.py`: error of the simulation.

```bash
docker build -t eqvio .
docker run --rm eqvio                                                          # tests + simulation
docker run --rm -v <euroc>:/data:ro -v <results>:/results eqvio                # EuRoC tables
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/pvangoor__eqvio:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/pvangoor__eqvio:demo osrr/pvangoor__eqvio:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
