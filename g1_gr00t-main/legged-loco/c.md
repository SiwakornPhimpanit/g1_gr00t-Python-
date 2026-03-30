1:
```
python scripts/train.py --task=g1_base --run_name=test --max_iterations=20 --save_interval=200 --headless
```

```
python scripts/play.py --task=g1_base --load_run=2025-09-16_03-30-49_test --stream --headless --num_envs=10
```

## 1. Fast Training Command (2000 iterations, titled 'full'):

```bash
python scripts/train.py --task=g1_base --run_name=full --max_iterations=2000 --save_interval=200 --headless --num_envs=4096
```

**Optimizations for speed:**
- `--num_envs=4096`: Maximum parallel environments for fastest training
- `--headless`: No GUI overhead
- `--save_interval=200`: Frequent checkpoints (every 200 iterations)
- `--run_name=full`: Clear identifier for your full training run

## 2. WebRTC Playback Command:

After training completes, you'll have a new run directory. The command will be:

```bash
python scripts/play.py --task=g1_base --load_run=TIMESTAMP_full --stream --headless --num_envs=1
```

Where `TIMESTAMP_full` will be something like `2025-09-16_XX-XX-XX_full` (you'll see this in the training output).