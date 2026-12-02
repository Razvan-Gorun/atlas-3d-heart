# Atlas 3D — Heart

Repository separat pentru modelarea, documentarea și auditarea inimii — Capitolul 1 din Atlas 3D.

**Visibility:** Public  
**Owner:** Razvan-Gorun  
**Scope:** modele 3D, versiuni de referință, arhive QA, rapoarte, date, diagnostice vizuale și proveniență.

## Sursa autoritară

Modelul complet candidat V1.2, cu 25 de obiecte anatomice, rămâne sursa autoritară curentă:

- Fișier: `ATLAS3D_CAP01_MODEL_COMPLET_CANDIDAT_V1_2_25_OBIECTE.glb`
- SHA-256: `1421ebb3a45977a8a3310949c630da6569bb53312c403f307f4379ab0de77cb9`

**Nu modifica acest GLB, nu îl suprascrie și nu crea V1.3 fără autorizare explicită.** Păstrează separat modelul original V4.2, modelele diagnostice, modelele de referință și toate versiunile experimentale.

## Structura repository-ului

- `01_MASTER_MODELS/` — modele autoritare și livrabile curate
- `02_ORIGINAL_REFERENCE_MODELS/` — originale V4.x și surse istorice
- `03_DIAGNOSTIC_MODELS/` — modele cu obiecte auxiliare/diagnostice
- `04_QA_STAGE_01_05/` — arhive QA etape 01–05
- `05_QA_STAGE_06/` — arhive QA etape 06A–06P
- `06_QA_STAGE_07/` — auditul integrat al celor 25 de mesh-uri și interfețe
- `07_REPORTS_METADATA/` — rapoarte tehnice și metadata
- `08_DATA_CSV_JSON/` — date brute, tabele, coordonate și rezultate
- `09_VISUAL_DIAGNOSTICS/` — imagini, capturi și comparații
- `10_PROVENANCE_LICENSES/` — proveniență, dependențe și licențe
- `11_MANIFESTS/` — inventare și SHA-256
- `12_HISTORICAL_VERSIONS/` — copii istorice și variante păstrate distinct

## Reguli de lucru

1. Un singur ZIP QA pentru fiecare etapă, cu imagini, rapoarte, CSV/JSON, scripturi relevante, proveniență, dependențe/licențe și manifest SHA-256.
2. GLB/BLEND/PLY se livrează separat de ZIP-ul QA.
3. Nu modifica geometria sursei autoritare în timpul diagnosticării.
4. Nu inventa anatomie pentru a închide volume: fără plane caps, convex hull sau suprafețe artificiale.
5. Păstrează toate versiunile și hash-urile; nu șterge istoricul.
6. Diferențiază defectele geometrice demonstrate de contactele anatomice intenționate și de incertitudini.
7. Testele software nu reprezintă, singure, validare medicală.

## Starea transferului

Structura și documentația inițială sunt pregătite. Fișierele binare și arhivele QA trebuie încărcate și verificate individual; consultă `11_MANIFESTS/TRANSFER_STATUS.md`. Nu considera un fișier transferat până când apare efectiv în repository și hash-ul său a fost verificat.
