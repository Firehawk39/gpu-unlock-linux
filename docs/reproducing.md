# Host setup and rollback

These are the host-side steps I recorded on my Debian 13 system with an RTX 3080 Ti and RTX 3060. The `gpu_unlock` module itself was built from the upstream [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) project; this repository does not contain the module.

## Install

After building and installing the upstream module for the running kernel, I added:

**`/etc/modules-load.d/gpu_unlock.conf`**

```text
gpu_unlock
```

**`/etc/modprobe.d/gpu_unlock.conf`**

```text
options gpu_unlock targets=all
softdep nvidia pre: gpu_unlock
```

I also disabled NVIDIA GSP on the host with this module option:

```text
options nvidia NVreg_EnableGpuFirmware=0
```

Then I rebooted and checked the result:

```bash
nvidia-smi
sudo journalctl -k -b --no-pager | grep -iE 'gpu_unlock|nvidia|firmware'
```

The `softdep` setting is a modprobe hint, not a guaranteed ordering mechanism for every boot path. The upstream README explicitly avoids `softdep nvidia pre:` because kmod honours only the first `softdep nvidia` line it reads; this can conflict with rules supplied by other packages. The setting above records my host configuration, not the upstream-recommended installation method. For a new deployment, follow the upstream initramfs-based instructions and verify your own module-loading path before applying any host-side configuration.

## Rollback

Remove the module-load file:

```bash
sudo rm -f /etc/modules-load.d/gpu_unlock.conf
```

Remove the two `gpu_unlock` lines from `/etc/modprobe.d/gpu_unlock.conf` (or remove that file if it contains nothing else). Also remove the `NVreg_EnableGpuFirmware=0` option from the NVIDIA modprobe configuration where you added it. Then reboot.

This reverses the host-side `gpu_unlock` configuration shown above. Remove the installed module and staged firmware separately using the uninstall/removal instructions for the upstream version you built.

The host also has a separate [boot-time GPU power-limit failsafe](power-limits.md). Remove or disable its systemd service and script separately if you are reverting the complete host setup.
