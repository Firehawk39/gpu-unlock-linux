# GPU power limits as a failsafe

Alongside `gpu_unlock`, my host uses a boot-time script to apply fixed power limits to the two installed GPUs. These limits act as a power-draw failsafe: they cap each card's configured maximum board power rather than allowing it to run at its unrestricted default limit.

## Power-limit script

The script, `apply-gpu-power-limits.sh`, discovers GPUs through `nvidia-smi -L` and iterates over their UUIDs rather than relying on GPU index order. It queries each card's name, enables persistence mode, and applies the limit by model match:

| GPU | Configured power limit |
|---|---:|
| RTX 3080 Ti | 305 W |
| RTX 3060 | 125 W |

The relevant logic is:

```bash
for uuid in $(nvidia-smi -L 2>/dev/null | awk '{print $NF}' | tr -d '()'); do
    name=$(nvidia-smi --query-gpu=gpu_name --format=csv,noheader -i "$uuid" 2>/dev/null)
    nvidia-smi -i "$uuid" -pm 1 >/dev/null 2>&1

    if [[ "$name" =~ "3080 Ti" ]]; then
        nvidia-smi -i "$uuid" -pl 305
    elif [[ "$name" =~ "3060" ]]; then
        nvidia-smi -i "$uuid" -pl 125
    fi
done
```

UUID-based selection avoids depending on which GPU Linux or the NVIDIA driver labels as index 0 or 1 after a reboot. The card-name match ensures each configured limit is applied to its corresponding GPU.

## Boot-time application

The `nvidia-power-limits.service` systemd unit runs `apply-gpu-power-limits.sh` during boot. Its purpose is to reapply the configured caps after startup, so the GPUs have their intended power limits before workloads use them.

The limits are a failsafe against excessive power draw under load; they are not a replacement for adequate cooling, a stable PSU, or monitoring. The configured wattages are specific to these cards and this host.

## Verification and limitation

After the service runs, check the applied limits with:

```bash
nvidia-smi --query-gpu=name,power.limit --format=csv
```

The script as shown does not explicitly verify the final limit values or exit non-zero for every failed `nvidia-smi` operation. Therefore, treat the configured values as the intended failsafe settings and verify the reported limits after boot rather than assuming the service's successful completion proves that every command succeeded. A stricter implementation would check each command and confirm the resulting power limit.

