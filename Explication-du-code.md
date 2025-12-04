# Vue d'ensemble du projet : KeyDetect

Le projet vise a determiner automatiquement le type de clavier (AZERTY, QWERTY, QWERTZ, etc.) sur une photo. Pour ce faire, il extrait les lettres des touches, les organise en rangees et utilise des regles de scoring pour identifier le layout le plus probable.

| Fichier | Role principal |
| --- | --- |
| **engine.py** | Le coeur logique. Il gere l'OCR multi-methodes, le clustering des touches en rangees (Haut/Milieu/Bas) et le scoring du layout. |
| **preprocessing.py** | Le traitement d'image. Il prepare l'image d'entree avec plusieurs techniques pour optimiser l'OCR. |
| **main.py** | Le point d'entree en ligne de commande. Il parcourt un dossier d'images et analyse chaque image. |
| **gui_benchmark.py** | L'interface graphique. Elle permet de lancer une analyse de masse avec statistiques de precision. |

---

## 1. engine.py (Le Moteur d'Analyse)

Ce fichier est le cerveau du systeme et est responsable de trois etapes majeures :

### A. Pipeline OCR Multi-Images (run_ocr_pipeline)
- Traite plusieurs versions pretraitees d'une image.
- Utilise EasyOCR pour extraire le texte et leur position.
- Agrege les resultats en calculant une position Y moyenne pour chaque caractere.
- Inclut un systeme de corrections OCR pour ajuster les erreurs frequentes.

### B. Algorithme de Clustering (cluster_rows)
- Utilise K-Means 1D sur les coordonnees verticales pour separer les lettres en trois rangees.
- Trie les clusters pour correspondre a Haut, Milieu, Bas.

### C. Systeme de Scoring (score_layout)
- Compare les lettres detectees aux regles de chaque layout.
- Ajoute des bonus et malus pour departager AZERTY, QWERTY et QWERTZ.
- Calcule une confiance basee sur l'ecart entre les meilleurs scores.

---

## 2. preprocessing.py (Le Pre-traitement d'Image)

Ce module produit plusieurs versions optimisee d'une image :
- `method_adaptive_threshold` : seuil adaptatif local.
- `method_lab_channel` : extraction du canal L de l'espace LAB.
- `method_simple_inversion` : inversion noir/blanc.
- `method_clahe_contrast` : amelioration locale du contraste avec CLAHE.
- Toutes les methodes appliquent un agrandissement de l'image pour ameliorer l'OCR.

---

## 3. main.py (Point d'entree CLI)
- Charge le modele EasyOCR.
- Parcourt les images du dossier.
- Execute le pipeline complet : pretraitement, OCR, clustering, scoring.
- Affiche le resultat dans la console.

---

## 4. gui_benchmark.py (Interface Graphique)
- Utilise CustomTkinter.
- Charge EasyOCR en arriere-plan.
- Affiche en temps reel : total, succes, echecs, precision.
- Determine le layout attendu selon le nom du fichier.
- Traite les images dans un thread pour garder l'interface fluide.

---

## 5. __init__.py
Fichier indiquant que le dossier est un package Python. Permet d'importer normalement preprocessing et engine.
