# Firmware handling

No NVIDIA firmware, driver package, or proprietary binary is distributed in this repository.

Operators must obtain any required files independently from a legitimate source and verify that their use complies with the applicable license and terms.

## Deployment record

For each tested setup, document locally:

- Firmware/driver version
- Original source or package provenance
- Exact file names required
- SHA-256 checksums
- Destination path and ownership/permissions
- Which component consumes each file

Do not commit firmware blobs, NVIDIA driver archives, extracted proprietary files, or local firmware staging directories. The repository's `.gitignore` helps avoid accidental additions, but it is not a substitute for checking the staged diff and Git history before pushing.

## Do not use unverified mirrors

Do not download firmware from random file hosts or mirrors merely because a filename matches. Verify provenance and integrity before staging files on a production host.
