# FeCoMn ORR structures

Selected ORR background and intermediate structures for the FeCo/Mn–NC / FeCo–NC / Mn–NC manuscript.

## Contents

36 relaxed structures in total. Twelve are ORR structures: the background and OOH, O and OH reaction states for each of three model families. The other 24 belong to the 3d M–N4 generality set described below. Files are in VASP POSCAR format. Coordinates and selective-dynamics flags are preserved from the source files; each file can also be read as a VASP CONTCAR geometry.

- FeCo/Mn–NC (folder `structures/FeCo_Mn-NC/`): Fe27Co32 particle with eight adsorbed oxygen atoms and an axial Mn–OH background; added intermediates occupy the opposite Mn side.
- FeCo–NC: oxygen-covered Fe27Co32 particle background with eight oxygen atoms; added intermediates bind on the particle.
- Mn–NC: Mn–N4 model with an axial oxygen background; intermediates bind on the opposite side.

The state `OH` in FeCo/Mn–NC therefore contains the retained axial hydroxyl plus the reaction hydroxyl; it is the final adsorbed intermediate in that ORR path.

`structure_manifest.json` identifies composition, atom count, state and SHA-256 checksum. The independent FeCo(110) coverage library and additional recovery structures are not included in this deposit. No experimental datasets, manuscript files, licensed PAW potentials or charge/wavefunction files are included.

## Figure 6: 3d M–N4 generality set

`structures/Figure6/` adds 24 relaxed structures used for Figure 6 and Table S11: M = V, Mn, Fe, Co, Ni, Cu; without (`noP`) and with (`P`) an adjacent 8O*-covered Fe27Co32 particle; axial OH* and O* states. For each structure the lower-energy spin state was taken. The final DFT energies (σ → 0, eV) are listed in `structure_manifest.json`.
