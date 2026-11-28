# Quick installation and rollback

This is the short version of the setup recorded on my Debian 13 host (RTX 3080 Ti + RTX 3060). The module itself comes from [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock); build and install it for your running kernel using the upstream instructions first.

## Install

1. Extract and stage the firmware required for your GPU family using the upstream firmware instructions. My GA10x setup used firmware from NVIDIA 610.43.03. See [firmware notes](../firmware/README.md).
2. Create the module-load configuration:

   `/etc/modules-load.d/gpu_unlock.conf`

   ```text
   gpu_unlock
   ```

3. Create the modprobe configuration:

   `/etc/modprobe.d/gpu_unlock.conf`

   ```text
   options gpu_unlock targets=all
   softdep nvidia pre: gpu_unlock
   ```

4. On my host, I also disabled NVIDIA GSP by adding this option to the NVIDIA modprobe configuration:

   ```text
   options nvidia NVreg_EnableGpuFirmware=0
   ```

5. Rebuild the initramfs and reboot:

   ```bash
   sudo update-initramfs -u
   sudo reboot
   ```

After reboot, check `nvidia-smi` and the kernel log:

```bash
nvidia-smi
sudo journalctl -k -b --no-pager | grep -iE 'gpu_unlock|nvidia|firmware'
```

The `softdep` line is a modprobe ordering hint, not a guarantee for every initramfs or module-loading path. This is the configuration I recorded, not a universal recipe; check the upstream instructions and your boot path before applying it.

## Rollback

Remove the two files created above and remove the GSP-disable option from the NVIDIA modprobe file where you added it:

```bash
sudo rm -f /etc/modules-load.d/gpu_unlock.conf
sudo rm -f /etc/modprobe.d/gpu_unlock.conf
sudo update-initramfs -u
sudo reboot
```

If you added the GSP option to a separate file, edit or remove that file too. The rollback above removes the host-side configuration; uninstall the `gpu_unlock` module and remove staged firmware using the uninstall/removal steps for the upstream version you installed.

**Note:** These commands reflect my Debian/Ubuntu-style initramfs workflow. Other distributions may use a different initramfs command. Keep a recovery path available before changing boot-time module configuration.
