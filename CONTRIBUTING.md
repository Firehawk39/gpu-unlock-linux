# Contributing

Thanks for taking the time to improve these notes.

## Scope

This repository documents a personal Linux integration around the upstream [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) project. It does not currently maintain a separate kernel module, installer, firmware package, or rollback utility.

Useful contributions include:
- Corrections to hardware, kernel, driver and firmware-family documentation.
- Reproducible test procedures and benchmark scripts.
- Additional host reports with complete environment details.
- Documentation fixes, link fixes and safety improvements.

## Evidence standards

When reporting a result, include:
- Exact GPU model, PCI device ID and PCI address.
- Distribution, kernel, headers, compiler and NVIDIA driver versions.
- Exact upstream gpu-unlock commit.
- Firmware source/version and checksums; never attach proprietary firmware blobs.
- Build commands and complete relevant output.
- Boot logs and module-loading path.
- Before/after measurements, commands, warm-up, sample count and summary statistics.

Clearly distinguish measurements from your own machine, upstream reports, inference and unverified assumptions. Do not generalise one host's result into universal compatibility.

## Safety and sensitive files

- Do not submit NVIDIA firmware, driver packages, compiled .ko files, private logs, credentials or machine-specific secrets.
- Do not propose destructive install or rollback commands without explaining their effects and recovery path.
- Preserve upstream attribution and licensing notices.
- Avoid claiming that a boot-order configuration is guaranteed unless the actual boot path has been demonstrated.

## Pull requests

Keep changes focused. Explain what changed, why it is correct, and how you checked it. For technical claims, link to the exact source revision, test log or upstream report that supports them.