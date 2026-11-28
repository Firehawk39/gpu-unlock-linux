# Security policy

## Scope

This repository is currently documentation and integration notes. It does not distribute the upstream kernel module, NVIDIA firmware, driver packages, an installer, or a rollback utility.

The documented module interacts with NVIDIA devices at kernel level. Do not treat an example configuration or a successful report from one machine as a safety guarantee for another host. Keep a working recovery path and retain backups before changing boot or module-loading configuration.

## Reporting

- For vulnerabilities in the upstream gpu-unlock module, report them to the upstream [Zagitta/gpu-unlock repository](https://github.com/Zagitta/gpu-unlock), following its reporting guidance.
- For a security issue in this repository's documentation or workflow, use GitHub's private vulnerability reporting if it is enabled for this repository. Otherwise, contact the maintainer privately through the [GitHub profile](https://github.com/Firehawk39).
- Do not publish credentials, private logs, firmware blobs, driver packages, or a working exploit in a public issue.

## Supported versions

There are no released software versions of this documentation repository. The default branch is the maintained documentation state.