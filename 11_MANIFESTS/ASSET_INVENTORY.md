# Asset inventory — Chapter 1: Heart
Updated: 2026-12-02

This inventory records project assets identified in the working Library. It is not a claim that the files have already been uploaded to this repository.

## Authoritative and reference models

| Role | Asset | Size | SHA-256 / note | Repository status |
|---|---|---:|---|---|
| Authoritative current model | `ATLAS3D_CAP01_MODEL_COMPLET_CANDIDAT_V1_2_25_OBIECTE.glb` | 10,774,828 bytes | `1421ebb3a45977a8a3310949c630da6569bb53312c403f307f4379ab0de77cb9`; 25 geometries | Not uploaded |
| Original reference | `ATLAS3D_Capitolul_01_V4_2.glb` | 10,127,824 bytes | V4.2 original, preserved separately | Not uploaded |
| Papillary muscles V1.1 | `ATLAS3D_CAP01_CEI_5_MUSCHI_PAPILARI_V1_1.glb` | — | 5 geometries; verified transfer record SHA-256 `a4715dd0232d97b82241378a0be9627f0d729a69d37c80d8e14c0ddaca64779a` | Not uploaded |
| Diagnostic V1.1 | `ATLAS3D_CAP01_MODEL_DIAGNOSTIC_25_OBIECTE_PLUS_52_AUXILIARE_V1_1.glb` | — | 77 geometries; SHA-256 `70637fa672f43b0abbf7d3d79caa11ed8fb584a05712148c594bbcdae0ce53c6` | Not uploaded |
| Trabeculae/septomarginal V1.2 extract | `ATLAS3D_CAP01_16_TRABECULE_SI_COMPONENTE_SEPTOMARGINALE_V1_2_EXTRASE.glb` | — | 16 geometries; SHA-256 `d94ed10d7f77fb21f82c856b45628e469b9033078e21354720d09f9ed1b0c245`; subset extracted from complete candidate | Not uploaded |
| Septal papillary isolated candidate V1.2 | `ATLAS3D_CAP01_PAPILAR_SEPTAL_CANDIDAT_V1_2.glb` | — | 1 geometry; SHA-256 `7df474e3bb554c466dd532de7ad7884623707bcbac44f144bc5e49b4e47ac8a2` | Not uploaded |

## Stage 07 archives identified

- `ATLAS3D_QA_STAGE_07A_BASELINE_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07B_AABB_INTERFETE_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07C_TRIANGLE_PAIR_INTERSECTIONS_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07F_ANATOMICAL_REVIEW_REGISTER_55_INTERFACES.zip`
- `ATLAS3D_QA_STAGE_07AP_P2_FULL_RECONCILIATION_27.zip`

Stage 07BU is reported in the working conversation as 64/64 reconciled comparisons across P1–P3. Its complete report, raw tables and attachments still need to be identified and uploaded. Do not treat 07AP and 07BU as interchangeable.

## Stage 06 archive families identified

The Library contains multiple QA archives for:
- 06A–06C1: baseline, local visual review, intersection localization and endocardial curve coordinates
- 06D–06I: Cluster 35, Cluster 25, Cluster 2, Cluster 183 and Cluster 55
- 06J1–06J4: Cluster 30, terminal protrusions and consolidation
- 06O1: inter-object interface scan
- 06P14A–06P14D and 06P15–06P31: successive cluster and interface audits
- 06P49: master audit of 277 clusters

Exact archive versions and SHA-256 sidecars must be preserved; duplicate uploads are not to be silently substituted for the latest verified package.

## Consolidated transfer packages identified

- `ATLAS3D_TRANSFER_CAPITOLUL_1.zip` and checksum sidecar
- `ATLAS3D_PACHET_COMPLET_PENTRU_CEALALTA_CONVERSATIE.zip` and checksum sidecar
- Chapter 1 QA transfer archives for images, GLB models and documentation
- Stage 259-edge audit archives and final manifests

## Missing / unconfirmed
- Native Blender `.blend` file: not confirmed in earlier transfer verification.
- Stage 07BU full archive and complete source tables: not yet located in the current inventory.
- Any asset not listed in this file: do not infer its existence or status.
