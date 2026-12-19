---
title: "Research"
permalink: /research/
description: "Research directions of Qian-Rui Lee in many-body physics, machine learning for physics, geometric physics, and scientific computing."
---
# Research

My work sits at the interface of theoretical physics, computational physics, and machine learning. A recurring theme is to use structure—symmetry, geometry, locality, constraints, and scaling—to make difficult physical problems more interpretable or computationally tractable.

## Quantum many-body physics

I use exactly solvable models and numerical simulations to study how individual excitations contribute to a response and how currents balance in a stationary state.

**Which excitations carry the response at a critical point?** In [Channel concentration of critical quantum geometry]({{ '/publications/2026-channel-concentration/' | relative_url }}), we compare two responses with the same leading scaling of the quantum metric. Resolving the response into momentum blocks gives a limiting concentration of 2/3 for the field response of the critical Ising chain and 1/3 for the pairing response of the half-filled XX chain.

**Can probability circulate when every population is constant?** In [Quantum Undercurrents]({{ '/publications/2026-quantum-undercurrents/' | relative_url }}), we compare stationary states with the same Hamiltonian and identical reduced states. They can carry opposite currents between the same two eigenspaces of a reduced density matrix. After a phase flip on one eigenspace, the initial rise or fall of the other’s population reveals the original direction of flow.

Related work: [Flow Matching–based Monte Carlo initialization]({{ '/publications/2026-flow-matching/' | relative_url }}) · [Solvable Quantum Many-Body Models](https://github.com/ToelUl/solvable-quantum-many-body-models) · [quantum-simulation](https://github.com/ToelUl/quantum-simulation)

## Machine learning for physical systems

I develop and study generative and equivariant learning methods for physics, including Flow Matching and lattice-gauge-equivariant neural networks. The emphasis is on models whose inductive biases reflect physical structure rather than treating physical data as generic high-dimensional arrays.

Related work: [Flow-to-Field](https://github.com/ToelUl/Flow-to-Field) · [Lattice-gauge-equivariant-CNN](https://github.com/ToelUl/Lattice-gauge-equivariant-CNN) · [Fluxonium parameter characterization]({{ '/publications/2025-fluxonium/' | relative_url }})

## Geometric and mathematical physics

I am interested in geometric formulations of field theory and gravity, including constrained Hamiltonian systems, ADM geometrodynamics, connection variables, gauge structure, and related differential-geometric ideas.

Related work: [From ADM Geometrodynamics to Ashtekar Connection Dynamics]({{ '/publications/2026-adm-ashtekar/' | relative_url }}) · [Einstein-tensor-calculator](https://github.com/ToelUl/Einstein-tensor-calculator)

## Scientific computation

My computational work includes GPU-accelerated Monte Carlo, numerical simulation of lattice systems, tensor and linear-algebra utilities, and reproducible PyTorch-based research workflows.

Related work: [Lattice-Field-MCMC-GPU](https://github.com/ToelUl/Lattice-Field-MCMC-GPU) · [EfficientSVD](https://github.com/ToelUl/EfficientSVD) · [ncon-torch](https://github.com/ToelUl/ncon-torch)
