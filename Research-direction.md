# Computational design of photosensitive polymer templates for nanofabrication of molecular computers

## Overview

Molecular electronics holds the potential for ultimate miniaturization of computing and other machines, but its widespread application is hindered by the lack of scalable nanofabrication methods. Our goal is to develop **scalable bottom-up fabrication methods** for molecular electronics and nanotechnology which connect bio-mimetic bottom-up nanofabrication approaches like DNA origami, and state-off the art top-down photolithographic methods. Central part of the project is to design programmable polymer templates functionally similar to DNA, which, however, unlike DNA are photo-senstitive. These polymers encode structural information that enables deterministic assembly of molecular components, while the photo-chemical reactions ensure covalent welding of pre-assembled structures. 

Ultimately such  nanofabrication methods should allow to achieve atomically precise assembling of molecular electronics and photonics components, bellow resolution of photolithographic methods, and at the same time capable to build large scale structures with billions of components, paving the way for **molecular circuits and nanomachines**. 

## Key Publication

![images_large_nn3c10575_0008](https://github.com/user-attachments/assets/1828dfec-85a4-44d0-a9fa-c66fae7bbb0c)

  - *Computational Design of Photosensitive Polymer Templates To Drive Molecular Nanofabrication*, ACS Nano, 2024 ([[Link](https://pubs.acs.org/doi/full/10.1021/acsnano.3c10575)](https://pubs.acs.org/doi/full/10.1021/acsnano.3c10575))
    - this paper proposes a basic principles of the new nanofabrication method using photosensitive polymers that can drive molecular component assembly, integrating seamlessly with UV photolithography. The paper focuses mainly on choice of highly selective complementary hydrogen bodning end-groups by means of computational screening.

  - *Real Space Visualization of Entangled Excitonic States in Charged Molecular Assemblies*, ACS Nano, 2021 ([[Link](https://pubs.acs.org/doi/10.1021/acsnano.1c08816)](https://pubs.acs.org/doi/10.1021/acsnano.1c08816))
    - In collaboration with [Scanning Probe Luminescence Microscopy Lab of FZU](https://splm.fzu.cz/people.php) we experimentally observed  **entangled excitonic states** in molecular assemblies of PTCDA molecules on NaCl substrate with sub-molecule resolution. This work may be potentially a base for development of future molecular photonics and or even quantum computing circuits, where individual molecular dyes could serve as **quantum circuit elements**. During the work we developed software for simulation of resonant coupling and imaging of  molecular agregates using **near-field spectromicroscopy and AFM**.

## Software Development

## [FireCore](https://github.com/ProkopHapala/FireCore): Integrated Simulation for On-Surface Chemistry

![Software_Schematic](https://github.com/user-attachments/assets/f59415c8-b977-48de-ba85-b6657af083ea)

To support the development of on-surface molecular design, we are developing **FireCore**, an advanced **multi-scale simulation platform** for exploring self-assembly and templated synthesis pathways. The main advantage of FireCore with respect to other software is 
  - Efficient desctiption of interaction between molecule and substrate by fast grid-projected force-fields which is significantly faster and in some situation even more accurate than evaluationg traditional pair-wise interaction of classical forcefields.
  - The software has specialized implementation of **GPU-accelerated classical force fields** optimized for simulation of large number (>1000) of molecular replicas on single GPU, allowing high-throughput configuration sampling (e.g. global optimization, or free-energy sampling) of small systems.  
  - The software is also integrated with **density-functional (tight bindgin)** (DFT/DFTB) program Fireball to efficiently model chemical reactions in QM/MM manner.
  - There are also modules for high-resolution AFM simulation integrated in the program which allows efficiently rationalize experimentally observed images by exploring molecular configurations.  

  **Abstract Summary:** Exciton entanglement in molecular assemblies is crucial for quantum technologies. We utilized tip-enhanced spectromicroscopy combined with AFM to map excitonic eigenstates in charged perylenetetracarboxylic dianhydride (PTCDA) assemblies. Our findings demonstrate how assembly charge states control excitonic coupling, revealing new possibilities for tailoring organic dye aggregates for quantum applications.
