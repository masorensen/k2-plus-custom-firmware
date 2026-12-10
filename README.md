# K2 Plus and K2 Pro Custom Firmware

**Questions, problems, or feedback? Join the [Discord](https://discord.gg/RcnUFd7dfX).**

A complete alternative firmware stack for the Creality K2 Plus and K2 Pro.

It replaces the stock software environment with a custom Linux kernel, root
filesystem, and [Kalico fork](https://github.com/Jacob10383/kalico). The
firmware includes ground-up implementations of CFS control, closed-loop motor
control, power-loss recovery, and other K2-specific systems.

This is a release repository containing the assembled firmware files and user
documentation.

This is an independent project and is not affiliated with Creality.

## This fork

`masorensen/k2-plus-custom-firmware` is a household fork, installed by an
ansible role with no internet access on the printer (masorensen/sindri
ADR-0074). Branch `k2plus` is upstream's `54d761b` plus one change:

- `install.py` sends no telemetry. With `K2_INSTALL_RELEASE_DIR` (a directory
  holding `release.json` and the release's files) and `K2_INSTALL_HELIX_ZIP`,
  it reads the release from disk and fetches nothing. With
  `K2_INSTALL_NO_POWEROFF=1` it leaves the printer on at the end, so the caller
  can finish its own setup and power it off itself.
- `bootstrap` takes each source from the environment when it is set:
  `K2_BOOTSTRAP_KALICO_REPO` and `_BRANCH`, `K2_BOOTSTRAP_MOONRAKER_REPO` and
  `_BRANCH`, `K2_BOOTSTRAP_FLUIDD_ZIP`, `_MAINSAIL_ZIP`, `_HELIX_ZIP`,
  `_TIMELAPSE_PY` and `_TIMEZONE`. With `K2_BOOTSTRAP_OFFLINE=1` it refuses
  every network fetch, and pip installs only from `PIP_FIND_LINKS`.

Unset, both behave as upstream's.

## Repository layout

- `install.py` — installation entrypoint
- `bootstrap` and `swap` — printer setup and firmware-slot commands
- `index` — release metadata
- `extras/` — Kalico extensions for K2-specific hardware and functionality
- `docs/` — user documentation

The firmware images, `rootfs.ext2` and `kernel.img`, are attached to each
[release](https://github.com/Jacob10383/k2-plus-custom-firmware/releases).

For installation, setup, calibration, OrcaSlicer configuration, updates, and
reference material, see the
[documentation](https://jacob10383.github.io/k2-plus-custom-firmware/).
