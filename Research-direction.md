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

### [FireCore](https://github.com/ProkopHapala/FireCore): Integrated Simulation for On-Surface Chemistry

![Software_Schematic](https://github.com/user-attachments/assets/f59415c8-b977-48de-ba85-b6657af083ea)

To support the development of on-surface molecular design, we are developing **FireCore**, an advanced **multi-scale simulation platform** for exploring self-assembly and templated synthesis pathways. The main advantages of FireCore over other software include:

- **Efficient molecular-substrate interaction modeling** using fast **grid-projected force-fields (GridFF)**, which significantly outperform traditional **pairwise classical force fields** in speed (and under some conditions can also improve accuracy).
- **GPU-accelerated classical force fields**, optimized for handling large molecular systems (>1000 molecular replicas) on a **single GPU**, allowing high-throughput configuration sampling, including **global optimization** and **free-energy sampling**.
- Integration with **density-functional (tight-binding) (DFT/DFTB) methods** through **Fireball**, enabling efficient QM/MM modeling of chemical reactions.
- **High-resolution AFM simulation modules** that allow for **experimental image interpretation** by exploring molecular configurations.


---


# Počítačový návrh fotosenzitivních polymerních šablon pro nanovýrobu molekulárních počítačů

## Přehled

Molekulární elektronika slibuje maximální miniaturizaci výpočetních a jiných strojů. Její široké uplatnění je však omezeno nedostatkem škálovatelných metod nanovýroby. Naším cílem je vyvinout **metody masové nanovýroby** pro molekulární elektroniku a fotoniku, které propojují bio-mimetické bottom-up přístupy, jako je **DNA origami**, s nejmodernějšími **top-down fotolitografickými metodami**. Klíčovým zaměřením projektu je návrh **programovatelných polymerních šablon**, které fungují podobně jako DNA, ale na rozdíl od ní jsou **fotosenzitivní** a operují v bezvodém prostředí na povrchu iontových krystalů. Tyto polymery kódují strukturní informace, které řídí deterministickou montáž molekulárních komponent, zatímco **fotochemické reakce** zajišťují kovalentní spojování těchto předem samo-uspořádaných struktur.

Tato **nanovýrobní metoda** by měla umožnit atomárně přesnou montáž molekulárních elektronických a fotonických komponent **pod rozlišovací schopností fotolitografie**, a zároveň umožnit hromadnou výrobu velkoplošných struktur s miliardami součástek, čímž se otevírá cesta k **molekulárním nanočipům a počítačům**.

## Klíčové publikace

![images_large_nn3c10575_0008](https://github.com/user-attachments/assets/1828dfec-85a4-44d0-a9fa-c66fae7bbb0c)

- *[Computational Design of Photosensitive Polymer Templates To Drive Molecular Nanofabrication, ACS Nano, 2024](https://pubs.acs.org/doi/full/10.1021/acsnano.3c10575)*
  - Tento článek představuje **základní principy** nové metody nanovýroby využívající fotosenzitivní polymery pro sestavování molekulárních komponent a jejich integraci s UV fotolitografií. Studie se primárně zaměřuje na výběr **vysoce selektivních komplementárních koncových skupin tvořených vodíkovými vazbami** pomocí výpočetního screeningu.

- *[Real Space Visualization of Entangled Excitonic States in Charged Molecular Assemblies, ACS Nano, 2021](https://pubs.acs.org/doi/10.1021/acsnano.1c08816)*
  - Ve spolupráci s [Laboratoří skenovací sondové luminiscenční mikroskopie FZU](https://splm.fzu.cz/people.php) jsme experimentálně pozorovali **propletené excitonové stavy** v **molekulárních shlucích molekul PTCDA** na substrátu NaCl s sub-molekulárním rozlišením. Tato práce může vytvořit základ pro **budoucí molekulární fotoniku** a dokonce i **kvantové výpočetní obvody**, kde by jednotlivá molekulární barviva mohla fungovat jako **kvantové obvodové prvky**. Během tohoto výzkumu jsme také vyvinuli software pro simulaci **rezonančního spřažení** a **zobrazování molekulárních agregátů** pomocí **blízkopolí spektromikroskopie a AFM**.

## Vývoj softwaru

### [FireCore](https://github.com/ProkopHapala/FireCore): Integrovaná simulace chemie na povrchu

![Software_Schematic](https://github.com/user-attachments/assets/f59415c8-b977-48de-ba85-b6657af083ea)

Pro podporu vývoje návrhu molekul na povrchu vyvíjíme **FireCore**, pokročilou **multiměřítkovou simulační platformu** pro zkoumání samouspořádání a šablonové syntézy. Hlavní výhody FireCore oproti jiným softwarům zahrnují:

- **Efektivní modelování interakce molekula-substrát** pomocí rychlých **silových polí projektovaných na mřížku (GridFF)**, která výrazně překonávají rychlost výpočtu **klasických párových potenciálů** (a v některých případech jsou i přesnější).
- **GPU-akcelerovaná klasická silová pole**, optimalizovaná pro práci s velkým množstvím kopií malých molekul (>1000 molekulárních replik) na **jednom GPU**, umožňující **rapidní vzorkování konfigurací**, včetně **globální optimalizace** a **výpočtu volné energie**.
- Integrace s **hustotně-funkcionální (tight-binding) (DFT/DFTB) metodami** prostřednictvím **Fireball**, což umožňuje efektivní QM/MM modelování chemických reakcí.
- **Moduly pro simulaci AFM se sub-molekularním rozlišením**, které umožňují snadnou **interpretaci experimentálních obrázků**  a jejich přiřazení různým molekulárním konfiguracím.

