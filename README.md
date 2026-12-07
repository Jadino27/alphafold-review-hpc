# AlphaFold: architecture, applications and installation on an HPC cluster

Project documentation for the *Advanced Topics in Machine Learning* exam, written by Jad Mahmoud during an
Erasmus semester at Østfold University College, Norway (May 2025).

**[Read the document (PDF, 42 pages)](alphafold-review.pdf)**

## Contents

1. **Literature review**: the protein folding problem, AlphaFold and the state of the art, applications and
   extensions.
2. **Architecture**: multiple sequence alignment (MSA) and why it matters, how AlphaFold works end to end, and a
   component-level breakdown of the model.
3. **Installation on an HPC cluster**: the cluster environment, the setup procedure without Docker (which was not
   available on the cluster), and the issues met and how they were solved.
4. **Prediction experiment**: how to read AlphaFold's output and the results of a test prediction.
5. **Conclusion**: limitations (runtime, resource allocation and I/O, dependency management) and possible
   extensions of the architecture.

AlphaFold itself is developed by Google DeepMind:
[google-deepmind/alphafold](https://github.com/google-deepmind/alphafold).
