# Install and rollback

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

The `softdep` setting is a modprobe hint, not a guaranteed ordering mechanism for every boot path. Check the upstream instructions and your initramfs/module-loading path before applying this configuration to another system.

## Rollback

Remove the module-load file:

```bash
sudo rm -f /etc/modules-load.d/gpu_unlock.conf
```

Remove the two `gpu_unlock` lines from `/etc/modprobe.d/gpu_unlock.conf` (or remove that file if it contains nothing else). Also remove the `NVreg_EnableGpuFirmware=0` option from the NVIDIA modprobe configuration where you added it. Then reboot.

This reverses the host-side `gpu_unlock` configuration shown above. Remove the installed module and staged firmware separately using the uninstall/removal instructions for the upstream version you built.

The host also has a separate [GPU power-limit script and Docker startup interlock](power-limits.md). Remove or disable that systemd service and Docker drop-in separately if you are reverting the complete host setup.
