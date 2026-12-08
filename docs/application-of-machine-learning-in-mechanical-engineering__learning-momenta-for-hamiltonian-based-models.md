# Learning momenta for Hamiltonian-based models

**Authors:** Ignacio Puiggros T., A. Srikantha Phani
**Year:** 2026  |  **Source:** arxiv  |  **Citations:** n/a
**Link:** https://arxiv.org/abs/2611.01269  |  **PDF:** https://arxiv.org/pdf/2611.01269v1
**Topic:** Application of Machine Learning in Mechanical Engineering  |  **Relevance:** 8/10 - The work directly applies machine‑learning techniques to model mechanical engineering systems, aligning closely with the researcher’s interest.

## Summary
The paper introduces a neural network architecture that can learn a system's generalized momenta, Hamiltonian, and dynamics directly from state and derivative data, removing the need for known analytical momentum expressions. It extends Hamiltonian neural networks to handle cases where momentum information is unavailable, using examples like a damped mass‑spring, double pendulum, and a rolling disk with nonholonomic constraints. Experiments show the model accurately captures the dynamics of these mechanical systems. This approach broadens the applicability of physics‑informed machine learning in engineering contexts.

## Key findings
- The proposed model successfully infers generalized momenta without prior analytical forms.
- It accurately predicts dynamics for both holonomic and nonholonomic mechanical systems.
- Learning both the Hamiltonian and momenta improves performance over standard HNNs when momentum data is missing.

## Methodology
A physics‑informed neural network jointly learns generalized momenta, the Hamiltonian function, and system dynamics from state and derivative observations.

## Keywords
machine learning, hamiltonian neural networks, generalized momenta, mechanical systems, dynamics, physics-informed, nonholonomic constraints

## Related searches
- physics-informed neural networks for robotics
- learning nonholonomic dynamics with deep learning
- data-driven Hamiltonian modeling of mechanical structures

## Abstract
There has been increasing interest in methodologies that incorporate physics priors into neural network architectures to enhance their modeling capabilities. Among these methodologies, Hamiltonian neural networks (HNNs) and their variants have gained considerable attention. These architectures explicitly encode Hamiltonian mechanics both in their structure and loss function, resulting in desirable properties and additional modeled information. A crucial limitation of HNNs is their reliance on data on the target system's generalized momenta. This severely hampers their applicability when the analytical form of the generalized momenta is unknown, which frequently is the case in real-world applications. The goal of the present work is to develop a general extension of Hamiltonian-based architectures that addresses this issue by simultaneously learning the system's generalized momenta, Hamiltonian structure, and dynamics from data. The proposed architecture learns the generalized momenta when their analytical form is unknown, and only (potentially non-sequential) data on the state and its derivatives is available. A dissipative mass-spring system, a double pendulum, and a rolling disk under nonholonomic constraints are considered as canonical examples to assess the performance of the proposed architecture.
