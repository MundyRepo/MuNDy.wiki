# Out of many, one

![e pluribus unum](https://github.com/MundyRepo/MuNDy/blob/main/doc/mundy_trilinos_wheel.png)


# What is MuNDy?

MuNDy, short for Multibody Nonlocal Dynamics, is a performance-portable C++ library for simulating generalized multibody systems with nonlocal interactions. Designed to serve as a centralized, extensible, and reusable software platform, MuNDy supports heterogeneous particles and constraints, dynamic creation and deletion of entities, and memory-local execution, all while minimizing memory copying and data shuffling. It is implemented using a flow-based programming model for modularity and scalability, and built atop the reusable scientific infrastructure provided by Trilinos. In particular, we owe much of MuNDy’s flexibility and performance to the Sierra Toolkit Mesh (STK), a runtime-extensible, heterogeneous, distributed-memory mesh system. STK’s modern entity-component architecture—organized as a bucketed structure-of-arrays—supports polymorphism and adheres to the Liskov substitution principle, enabling MuNDy to manage complex, dynamic topologies while maintaining locality and dispatch efficiency. Alongside STK, we employ Kokkos for portability across CPU and GPU backends, Tpetra and Belos for scalable sparse linear algebra, ArborX for neighbor searches, and other Trilinos components for I/O, load balancing, and parameter management. Unlike existing domain-specific libraries, MuNDy unifies a broad range of simulation needs—spanning colloidal suspensions, bacterial colonies, cytoskeletal networks, and ciliated surfaces—into a single platform that scales across architectures. To date, we have not encountered another HPC library that matches STK’s combination of generality, extensibility, and performance; MuNDy would not be possible without it.

## Primers:
- [Utils](1.-MundyUtils)
- [Math](2.-MundyMath)
- [Geom](3.-MundyGeom)
- [Mesh](4.-MundyMesh)
