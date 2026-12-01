# Six-region ROI set (LEARN RSA manuscript)

| Label | Region | Definition | Voxels (1 mm) | Voxels (3-mm grid, analyzed) |
|---|---|---|---|---|
| 1 | Rostral anterior cingulate cortex (rACC) | Schaefer-400 (7-network) parcels whose most frequent AAL3 label is ACC_pre: LH_Default_PFC_9, RH_Default_PFCdPFCm_3 | 8,171 | 302 |
| 2 | Anterior insula | Parcels whose most frequent AAL3 label is Insula, in the SalVentAttn (FrOperIns) or Cont (PFCv) networks: LH_SalVentAttn_FrOperIns_2–7, LH_Cont_PFCv_1, RH_SalVentAttn_FrOperIns_1–6, RH_Cont_PFCv_1 | 27,227 | 1,016 |
| 3 | Amygdala | Melbourne Subcortex Atlas scale 1 (Tian S1) AMY, left and right | 6,200 | 229 |
| 4 | Ventral striatum | Melbourne Subcortex Atlas scale 1 (Tian S1) NAc, left and right | 4,288 | 166 |
| 5 | Dorsal anterior cingulate cortex (dACC) | Schaefer-400 (7-network) parcels whose most frequent AAL3 label is ACC_sup: LH_Cont_Cing_1, LH_Default_PFC_12, RH_Cont_PFCmp_1, RH_Default_PFCdPFCm_6 | 9,607 | 340 |
| 6 | Posterior insula | Parcels whose most frequent AAL3 label is Insula, in the SomMot network: LH_SomMot_4, RH_SomMot_4, RH_SomMot_5, RH_SomMot_6 | 5,008 | 180 |

## Files

- `six_regions_mni152_1mm.nii.gz`: labels 1–6 on the 1-mm MNI152 grid of the Schaefer atlas (182 × 218 × 182).
- `six_regions_learn_grid_3mm.nii.gz`: the same labels as analyzed, on the 3-mm functional grid (64 × 76 × 64), restricted to voxels inside the functional brain mask of at least 90% of participants.
- `labels.tsv`: the table above.

Hemispheres are combined in every region.

## Atlases

- Schaefer, A., et al. (2018). Local-global parcellation of the human cerebral cortex from intrinsic functional connectivity MRI. *Cerebral Cortex, 28*(9), 3095–3114.
- Rolls, E. T., et al. (2020). Automated anatomical labelling atlas 3. *NeuroImage, 206*, 116189.
- Tian, Y., et al. (2020). Topographic organization of the human subcortex unveiled with functional connectivity gradients. *Nature Neuroscience, 23*(11), 1421–1432.
