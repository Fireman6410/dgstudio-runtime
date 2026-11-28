# DG Studio runtime distribution

This repository hosts **runtime dependencies only**. The application executable, source code, models and activation data are delivered separately in the offline DG Studio installer.

## Install

Run the DG Studio installer. It downloads the versioned GPU packages from Releases, checks pinned SHA-256 hashes, installs them into the application directory and performs file-integrity checks plus CUDA inference on both bundled models. Python and the CUDA development toolkit are not required on the target PC. A compatible NVIDIA driver must already be installed.

Completed downloads are cached under `%LOCALAPPDATA%\DGStudio2\Downloads`. For an offline reinstall, put the four exact release ZIP files next to the installer. Never rename or replace release assets: a dependency update requires a new release tag and a rebuilt installer with new pinned hashes.

## Release content

- Four ZIP files containing unchanged NVIDIA runtime DLLs.
- Vendor license texts under `THIRD_PARTY_LICENSES` in the first ZIP.
- `runtime-manifest.json`: exact versions, sizes and per-file hashes.
- `SHA256SUMS.txt`: archive checksums.

These packages are intended for the corresponding DG Studio build; they are not an NVIDIA driver or a full CUDA Toolkit installer.
