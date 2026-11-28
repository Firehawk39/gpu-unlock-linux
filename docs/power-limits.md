# GPU power limits and Docker interlock

Alongside `gpu_unlock`, my host uses a small boot-time script to apply fixed power limits to the two installed GPUs before Docker starts the mining container.

## Power-limit script

The script, `apply-gpu-power-limits.sh`, discovers GPUs through `nvidia-smi -L` and iterates over their UUIDs rather than relying on GPU index order. It queries each card's name, enables persistence mode, and applies the limit by model match:

| GPU | Configured power limit |
|---|---:|
| RTX 3080 Ti | 305 W |
| RTX 3060 | 125 W |

The RTX 3070 entry used in an earlier version of the setup has been removed; it is not part of the current dual-GPU host.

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

UUID-based selection avoids depending on which GPU Linux or the NVIDIA driver labels as index 0 or 1 after a reboot.

## systemd and Docker ordering

Two systemd configuration files coordinate the startup:

- **`nvidia-power-limits.service`** runs the script once at boot. It is ordered before `docker.service` and is wanted by `docker.service` and `multi-user.target`.
- **`nvidia-power-interlock.conf`** is a Docker service drop-in containing:

  ```ini
  [Unit]
  Requires=nvidia-power-limits.service
  After=nvidia-power-limits.service
  ```

This makes Docker require the power-limit service and wait for it to finish successfully before starting. The intended sequence is:

```text
systemd boot
  └─ nvidia-power-limits.service
       └─ apply-gpu-power-limits.sh
            ├─ enable persistence mode
            ├─ RTX 3080 Ti → 305 W
            └─ RTX 3060 → 125 W
       └─ service completes
            └─ Docker may start
                 └─ onezerominer container starts
```

The interlock is intended to prevent the mining container from starting before the configured limits have been applied. It is separate from the `gpu_unlock` module's boot-time loading and does not prove NVIDIA module ordering.

## Important implementation detail

The script shown above does not explicitly stop on every `nvidia-smi` failure or verify that both target limits were successfully applied. Therefore, a successful systemd service result is not, by itself, proof that both limits were set. For a strict fail-closed interlock, the script should validate each target GPU and each `nvidia-smi` operation, and exit non-zero if a required limit cannot be applied. The current description records the setup; it does not claim that this failure handling has been implemented or tested.

The configured wattages are host-specific values, not recommendations for other cards. Check the supported power range and cooling of the exact board before applying a limit.
