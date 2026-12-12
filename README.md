# UAV-Pursuit-Evasion-Sim/ 2D


A JAX-based simulation framework for multi-agent UAV pursuit-evasion, integrating Particle Swarm Optimization (PSO) with Reinforcement Learning (RL) to improve cooperative interception performance in dynamic environments.

The framework models a **3-vs-2 UAV interception scenario**, incorporating cooperative target assignment, adaptive guidance, evasive target manoeuvres, and flare-based deception. A Proximal Policy Optimization (PPO) agent dynamically controls PSO parameters, enabling adaptive optimization during the interception process.

The implementation includes:

- **UAV Simulation:** Multi-agent pursuit-evasion dynamics with drone-target interactions and cooperative interception.
- **Adaptive Optimization:** PPO-driven PSO parameter control for dynamically adjusting optimization behaviour.
- **Benchmarking:** Comparative evaluation against Vanilla PSO, Adaptive PSO (APSO), Differential Evolution (DE), CMA-ES, and other PSO variants.
- **Performance Analysis:** Evaluation of interception time, optimization convergence, episode rewards, and scenario-wise performance.
- **Visualization:** UAV trajectory plots, convergence curves, reward distributions, and comparative performance charts.
- **Policy Evaluation:** Analysis of the trained PPO policy and its effectiveness in controlling the optimization process.

The primary objective is to investigate whether reinforcement learning can improve the adaptability and interception performance of evolutionary optimization algorithms in multi-agent UAV pursuit-evasion problems.



fig1.a: UAV pursuit-evasion trajectories showing three drones intercepting two targets, with flare deployment and interception points.
fig1.b: Alternative UAV pursuit-evasion scenario illustrating coordinated drone trajectories and target interception attempts.

fig2: Relationship between mean interception time and episode reward across training episodes, showing reward trends as interception time decreases.

fig3.a: Distribution of a measured parameter across simulation runs, with a mean value of 0.88.
fig3.b: Distribution of a measured parameter concentrated near zero, with a mean value of 0.00.
fig3.c: Distribution of a measured parameter across simulation runs, with a mean value of 0.77.

fig4: Convergence comparison of PPO-PSO against conventional and adaptive optimization algorithms across generations.
fig5: Comparison of median best interception times achieved by different optimization algorithms across five simulation scenarios.
