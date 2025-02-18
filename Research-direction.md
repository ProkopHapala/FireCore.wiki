# Computational Design of Photosensitive Polymer Templates for Nanofabrication of Molecular Computers

## Overview

Molecular electronics holds the potential for the ultimate miniaturization of computing and other machines. However, its widespread application is hindered by the lack of scalable nanofabrication methods. Our goal is to develop **scalable bottom-up fabrication methods** for molecular electronics and nanotechnology that bridge bio-mimetic bottom-up approaches like **DNA origami** with state-of-the-art **top-down photolithography**. A central focus of the project is the design of **programmable polymer templates** that function similarly to DNA but, unlike DNA, are **photosensitive** and operate in anhydrous environment of the surface of ionic crystals. These polymers encode structural information that drive deterministic assembly of molecular components, while **photo-chemical reactions** ensure the covalent bonding of these pre-assembled structures.

Ultimately, such **nanofabrication method** should allow atomically precise assembly of molecular electronic and photonic components **below the resolution limits of photolithography**, while also enabling mass-fabrication of large-scale structures with billions of components, paving the way for **molecular nano-chips and computers**.

## Key Publication

![images_large_nn3c10575_0008](https://github.com/user-attachments/assets/1828dfec-85a4-44d0-a9fa-c66fae7bbb0c)

- *[Computational Design of Photosensitive Polymer Templates To Drive Molecular Nanofabrication, ACS Nano, 2024](https://pubs.acs.org/doi/full/10.1021/acsnano.3c10575)*
  - This paper introduces the **foundational principles** of a new nanofabrication method utilizing photosensitive polymers for molecular component assembly, integrating seamlessly with UV photolithography. The study primarily focuses on selecting **highly selective complementary hydrogen-bonding end-groups** through computational screening.

- *[Real Space Visualization of Entangled Excitonic States in Charged Molecular Assemblies, ACS Nano, 2021](https://pubs.acs.org/doi/10.1021/acsnano.1c08816)*
  - In collaboration with the [Scanning Probe Luminescence Microscopy Lab of FZU](https://splm.fzu.cz/people.php), we experimentally observed **entangled excitonic states** in **molecular assemblies of PTCDA molecules** on a NaCl substrate with sub-molecular resolution. This work may lay a foundation for **future molecular photonics** and even **quantum computing circuits**, where individual molecular dyes could function as **quantum circuit elements**. During this research, we also developed software for simulating **resonant coupling** and **imaging of molecular aggregates** using **near-field spectromicroscopy and AFM**.

## Software Development

### [[FireCore](https://github.com/ProkopHapala/FireCore)](https://github.com/ProkopHapala/FireCore): Integrated Simulation for On-Surface Chemistry

![Software_Schematic](https://github.com/user-attachments/assets/f59415c8-b977-48de-ba85-b6657af083ea)

To support the development of on-surface molecular design, we are developing **FireCore**, an advanced **multi-scale simulation platform** for exploring self-assembly and templated synthesis pathways. The main advantages of FireCore over other software include:

- **Efficient molecular-substrate interaction modeling** using fast **grid-projected force-fields (GridFF)**, which significantly outperform traditional **pairwise classical force fields** in speed (and under some conditions can also improve accuracy).
- **GPU-accelerated classical force fields**, optimized for handling large molecular systems (>1000 molecular replicas) on a **single GPU**, allowing high-throughput configuration sampling, including **global optimization** and **free-energy sampling**.
- Integration with **density-functional (tight-binding) (DFT/DFTB) methods** through **Fireball**, enabling efficient QM/MM modeling of chemical reactions.
- **High-resolution AFM simulation modules** that allow for **experimental image interpretation** by exploring molecular configurations.