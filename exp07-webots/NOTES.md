# Experiment 7 Execution Notes

Simulation Platform: Webots R2025a, Python 3.11 controllers.

Commands executed:
- Part A (e-puck swarm):
  python tools/run_experiment.py swarm --seconds 120
  python tools/run_experiment.py swarm --seconds 120 --set cruise=0.9
- Part B (Pioneer 3-DX lidar navigation):
  python tools/run_experiment.py pioneer --seconds 180
  python tools/run_experiment.py pioneer --seconds 180 --set bubble=0.15
  python tools/run_experiment.py pioneer --seconds 180 --set bubble=0.90
- Analysis:
  python analysis/metrics.py
  python analysis/plot_trajectories.py
