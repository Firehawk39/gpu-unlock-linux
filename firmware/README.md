# Firmware handling

This repository does not distribute NVIDIA firmware, driver packages, or compiled kernel modules.

## Reported GPU family mapping

The two GPUs in the documented host map to the upstream **GA10x** family:

| GPU | Architecture | PCI device ID | Upstream family |
|---|---|---|---|
| RTX 3080 Ti | GA102 | <code>0x2208</code> | GA10x |
| RTX 3060 | GA106 | <code>0x2504</code> | GA10x |

The current upstream family descriptor selects these assets:

- SEC2 Booter: <code>booter_load_ga102.bin</code>
- GSP firmware: <code>gsp_ga10x.bin</code>
- GSP boot image: <code>gsp_boot_ga102.bin</code>
- GSP boot descriptor: <code>gsp_boot_desc_ga102.bin</code>

The upstream Makefile's 16-entry firmware list is a multi-family package inventory. It includes assets for GA100, GA10x, AD10x, and TU10x; it does not mean every GPU uses all 16 files.

I checked this mapping against upstream commit [`7eb51bccae0a0b7e599e084d971170e9a1e82d0c`](https://github.com/Zagitta/gpu-unlock/commit/7eb51bccae0a0b7e599e084d971170e9a1e82d0c) on 29 November 2026. This pins the source revision used for this documentation; it does not claim that this exact revision was used to build the module on my host. Pin and inspect the exact revision used by any deployment.

References:
- [Upstream Makefile](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/Makefile)
- [Upstream firmware README](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/firmware/README.md)
- [Upstream recipes and GPU-family table](https://github.com/Zagitta/gpu-unlock/blob/7eb51bccae0a0b7e599e084d971170e9a1e82d0c/kernel/gpu_unlock/recipes.c)

## Version and provenance

The author reports using firmware extracted from NVIDIA version <code>610.43.03</code> while the host NVIDIA driver remained at <code>550.163.01</code>. The upstream Makefile currently pins <code>NV := 610.43.03</code> and stages firmware under:

~~~text
/usr/lib/firmware/gpu-unlock/610.43.03/
~~~

This does not establish broad compatibility between arbitrary firmware and driver versions.

## Deployment record

For each tested deployment, record locally:

- Exact upstream Git commit
- Firmware input version and source/package provenance
- Required generated filenames
- SHA-256 checksums
- Destination path and file permissions
- Kernel release and NVIDIA host-driver version
- Which GPU family consumes each asset

Do not publish proprietary firmware blobs, NVIDIA driver archives, generated assets, or local staging directories. <code>.gitignore</code> is a convenience, not a substitute for checking staged changes and Git history.

## Licensing

The upstream firmware notice explains that NVIDIA firmware has separate licensing from the open-source module. Preserve relevant NVIDIA license and upstream notices when generating or packaging assets. Do not assume the kernel module's source license grants redistribution rights for firmware.
