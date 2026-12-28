# CLAUDE.md

ENM-MCL (ICRA 2025, University of Bonn): global localization of a robot with a 2D LiDAR.
A small neural map (feature grid + MLP) predicts signed distance and direction-aware projective
distance; a particle filter uses both as its observation model.

## Architecture
- `run_mapping.py`, `mapping/`: map network and its training (not part of the Docker demo).
- `eval_map.py`: size and picture of a trained map.
- `run_localization.py`: one MCL run (config, `--seed`, `--suffix`). Particles start in free space
  (`localization/mcl/initialization.py`), weights come from `sensor_model.py`, motion and resampling
  from the C++ module `localization/mcl/srrg_utils/pf_library` (pybind11).
- `run_loc.sh`: the paper's experiment, 5 sequences x 5 seeds, then `eval_localization.py`.
- `configs/`: paths are relative to the repository root (`data/`, `results/`).

## Facts worth knowing
- The filter counts as converged when the position spread is below 0.3 m; then 80000 -> 1000 particles.
- Errors: no alignment, only t >= 20 s, only frames in which the robot moved. Success: RMSE <= 30 cm.
- `--seed` reaches the initial particles only. The C++ motion noise uses `std::random_device`, so
  equal seeds give slightly different runs.
- Output is `ENM<suffix>.txt` (TUM format). The `loc_results.npz` named in the messages is never written.

## Docker
See the header of `Dockerfile`. `docker/run_demo.sh` fetches data and map (`fetch_data.py`), runs
`run_loc.sh` and `check_results.py` (own evaluation against Table I, prints `[demo] RESULT`).
Needs about 5 GB of GPU memory and 5 GB of RAM. Without a GPU the released code stops in `torch.load` (map saved on CUDA); `docker/suggested_fixes.patch` solves it.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/prbonn__enm-mcl:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/prbonn__enm-mcl:demo osrr/prbonn__enm-mcl:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
