# robust-driving-vla

**Can cheap RL post-training make a Vision-Language-Action (VLA) driving model robust to real-world perturbations, and does it beat simply adding data augmentation?**

Driving VLAs do well on standard simulator benchmarks, but camera shifts, lighting and weather changes, sensor noise and control latency can make them fail. This project studies that in simulation only, using open data and models.

## Planned pipeline

1. Infrastructure: simulator setup (e.g. CARLA), headless rendering, experiment tracking
2. Data: explore an open driving dataset
3. Imitation: fine-tune a small open VLA, plus an augmentation baseline
4. Robustness audit: success vs. perturbation severity
5. RL post-training under randomized perturbations
6. Evaluation on held-out perturbations, with seeds and confidence intervals

Status: just started.
