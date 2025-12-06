# 📚 KeyDetect - Documentation Technique Complète

**Auteurs** : Nicolas HOEDENAEKEN, Théo MERTENS, Baris OZCELIK, Khassan AKTAMIROV

---

## 🎯 Vue d'ensemble du projet

### Objectif
Développer un système intelligent capable d'**analyser une photo de clavier** et de déterminer automatiquement son layout (AZERTY, QWERTY, QWERTZ) avec un taux de précision élevé, indépendamment :
- De l'angle de prise de vue
- Des conditions d'éclairage
- Des reflets sur les touches
- Des couleurs de clavier (noir/blanc/RGB)

### Technologies principales
- **OpenCV** : Traitement et prétraitement d'image
- **EasyOCR** : Reconnaissance optique de caractères
- **scikit-learn** : Algorithme K-Means pour le clustering
- **NumPy** : Calculs numériques et matriciels
- **CustomTkinter** : Interface graphique moderne

### Architecture globale

```
📸 Image du clavier
    ↓
🖼️ Prétraitement (4 méthodes)
    ↓
🔍 OCR multi-passes (EasyOCR)
    ↓
✓ Validation & moyennage positions Y
    ↓
📊 Clustering K-Means (3 rangées)
    ↓
🎯 Scoring pondéré (règles + bonus/malus)
    ↓
✨ Résultat : AZERTY/QWERTY/QWERTZ + Confiance %
```

---

## 🖼️ Module PREPROCESSING.PY

### Pourquoi 4 méthodes différentes ?

Les claviers présentent des défis variés :
- **Reflets** sur touches brillantes
- **Ombres** créant des zones sombres
- **Texte blanc sur fond noir** (ou inversement)
- **Éclairage inégal** (lampe directionnelle)

**Solution** : Appliquer 4 méthodes complémentaires et fusionner les résultats. Au moins une méthode produira une image exploitable.

---

### Fonction principale : `get_processed_images(img)`

```python
def get_processed_images(img):
    """
    Entrée : Image OpenCV (BGR)
    Sortie : Liste de 4 tuples (nom_méthode, image_traitée)
    """
    return [
        ("Adaptive", method_adaptive_threshold(img)),
        ("LAB", method_lab_channel(img)),
        ("Inverted", method_simple_inversion(img)),
        ("CLAHE", method_clahe_contrast(img))
    ]
```

Chaque méthode retourne une image binaire (noir/blanc) optimisée pour l'OCR.

---

### Méthode 1 : `method_adaptive_threshold(img)`

**Principe** : Seuillage adaptatif local pour gérer les variations d'éclairage.

```python
def method_adaptive_threshold(img):
    # Étape 1 : Upscale 3x (améliore la précision OCR)
    img_upscaled = cv2.resize(img, None, fx=3, fy=3, interpolation=cv2.INTER_CUBIC)
    
    # Étape 2 : Conversion en niveaux de gris
    gray = cv2.cvtColor(img_upscaled, cv2.COLOR_BGR2GRAY)
    
    # Étape 3 : Réduction du bruit (denoising)
    gray = cv2.fastNlMeansDenoising(gray, h=10)
    
    # Étape 4 : Inversion (pour avoir texte noir sur fond blanc)
    gray = cv2.bitwise_not(gray)
    
    # Étape 5 : Seuillage adaptatif avec fenêtre glissante de 31x31 pixels
    binary = cv2.adaptiveThreshold(
        gray, 255,
        cv2.ADAPTIVE_THRESH_GAUSSIAN_C,  # Moyenne pondérée gaussienne
        cv2.THRESH_BINARY,
        blockSize=31,  # Taille de la fenêtre locale
        C=10           # Constante soustraite à la moyenne
    )
    return binary
```

**Avantages** :
- ✅ Excellent pour les reflets et surfaces brillantes
- ✅ S'adapte localement aux variations d'éclairage
- ✅ Préserve les détails fins

**Limites** :
- ❌ Peut créer du bruit si blockSize mal choisi
- ❌ Plus coûteux en calcul

---

### Méthode 2 : `method_lab_channel(img)`

**Principe** : Utilise le canal de luminance (L) de l'espace colorimétrique LAB, plus robuste aux variations de couleur.

```python
def method_lab_channel(img):
    img_upscaled = cv2.resize(img, None, fx=3, fy=3, interpolation=cv2.INTER_CUBIC)
    
    # Conversion BGR → LAB (Luminance, A, B)
    lab = cv2.cvtColor(img_upscaled, cv2.COLOR_BGR2LAB)
    l_channel, _, _ = cv2.split(lab)  # On garde seulement L (luminosité)
    
    # Seuillage automatique avec méthode d'Otsu
    # (Otsu calcule automatiquement le meilleur seuil)
    _, binary = cv2.threshold(l_channel, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
    
    # Heuristique : Si l'image est majoritairement noire, on inverse
    if np.sum(binary == 0) > np.sum(binary == 255):
        binary = cv2.bitwise_not(binary)
        
    return binary
```

**Avantages** :
- ✅ Robuste aux claviers colorés (RGB, rétroéclairé)
- ✅ Otsu trouve automatiquement le meilleur seuil
- ✅ Séparation luminance/couleur efficace

**Limites** :
- ❌ Moins performant avec des reflets intenses
- ❌ Peut perdre des détails fins

---

### Méthode 3 : `method_simple_inversion(img)`

**Principe** : Méthode de fallback simple sans traitement avancé.

```python
def method_simple_inversion(img):
    img_upscaled = cv2.resize(img, None, fx=3, fy=3, interpolation=cv2.INTER_CUBIC)
    gray = cv2.cvtColor(img_upscaled, cv2.COLOR_BGR2GRAY)
    return cv2.bitwise_not(gray)  # Inversion directe
```

**Avantages** :
- ✅ Ultra rapide
- ✅ Aucun paramètre à régler
- ✅ Fonctionne bien sur images déjà propres

**Limites** :
- ❌ Pas de traitement du bruit
- ❌ Pas de gestion des reflets

---

### Méthode 4 : `method_clahe_contrast(img)`

**Principe** : CLAHE (Contrast Limited Adaptive Histogram Equalization) normalise l'éclairage de manière locale.

```python
def method_clahe_contrast(img):
    img_upscaled = cv2.resize(img, None, fx=3, fy=3, interpolation=cv2.INTER_CUBIC)
    gray = cv2.cvtColor(img_upscaled, cv2.COLOR_BGR2GRAY)
    
    # Application du CLAHE (égalisation d'histogramme limitée)
    clahe = cv2.createCLAHE(
        clipLimit=2.0,      # Limite le contraste pour éviter le bruit
        tileGridSize=(8, 8) # Taille des tuiles (8x8 pixels)
    )
    enhanced = clahe.apply(gray)
    
    # Binarisation après rehaussement de contraste
    _, binary = cv2.threshold(enhanced, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
    
    # Heuristique d'inversion
    if np.sum(binary == 0) > np.sum(binary == 255):
        binary = cv2.bitwise_not(binary)
        
    return binary
```

**Avantages** :
- ✅ Normalise l'éclairage hétérogène
- ✅ Révèle des détails dans les zones sombres
- ✅ Excellent pour les photos avec ombres

**Limites** :
- ❌ Peut amplifier le bruit si clipLimit trop élevé
- ❌ Légèrement plus lent

---

### 🔍 Point technique : L'upscaling 3x

**Pourquoi ?**
```python
img_upscaled = cv2.resize(img, None, fx=3, fy=3, interpolation=cv2.INTER_CUBIC)
```

- EasyOCR fonctionne **beaucoup mieux** sur des images haute résolution
- Les lettres de clavier sont souvent **petites** (20-30 pixels) dans la photo originale
- En triplant la taille, les lettres font 60-90 pixels → OCR plus précis
- `INTER_CUBIC` : Interpolation bicubique qui préserve les détails mieux que `INTER_LINEAR`

---

## 🔍 Module ENGINE.PY - Pipeline OCR

### Objectif du pipeline

Extraire **2 informations** pour chaque lettre détectée :
1. Le caractère lui-même (A, B, C...)
2. Sa **position verticale Y** (en pixels)

La position Y est cruciale car elle permet de savoir sur quelle **rangée physique** se trouve la lettre.

---

### Fonction principale : `run_ocr_pipeline(reader, processed_images)`

```python
def run_ocr_pipeline(reader, processed_images):
    """
    Entrée :
        - reader : Instance EasyOCR (préalablement chargée)
        - processed_images : Liste de tuples (nom, image_traitée)
    
    Sortie :
        - dict {lettre: position_y_moyenne}
        - Exemple : {'A': 199.75, 'Q': 150.2, 'Z': 248.5}
    """
    
    char_data = {}  # Accumulateur temporaire
    
    # ÉTAPE 1 : OCR sur chaque version de l'image
    for method_name, img in processed_images:
        try:
            # allowlist = autorise seulement lettres + chiffres
            # (au cas où OCR confondrait des symboles avec des lettres)
            results = reader.readtext(
                img, 
                allowlist='ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'
            )
        except Exception:
            continue  # Si une méthode échoue, on passe à la suivante
        
        # ÉTAPE 2 : Traitement des résultats
        for (bbox, text, conf) in results:
            # bbox : 4 coins de la boîte englobante
            # text : texte détecté (peut être multi-caractères)
            # conf : confiance de 0 à 1
            
            if conf < 0.3:  # Seuil de confiance (30%)
                continue
            
            # Nettoyage du caractère
            char = clean_char(text)
            if not char or not char.isalpha():
                continue
            
            # Calcul du centre Y de la bounding box
            # bbox[0] = coin haut-gauche, bbox[2] = coin bas-droit
            y_center = (bbox[0][1] + bbox[2][1]) / 2
            
            # ÉTAPE 3 : Accumulation (somme + compteur)
            if char not in char_data:
                char_data[char] = {'y_sum': 0, 'count': 0}
            
            char_data[char]['y_sum'] += y_center
            char_data[char]['count'] += 1
    
    # ÉTAPE 4 : Calcul de la moyenne pour chaque lettre
    validated_chars = {}
    for char, data in char_data.items():
        avg_y = data['y_sum'] / data['count']
        validated_chars[char] = avg_y
    
    return validated_chars
```

### Exemple concret

**Scénario** : La lettre 'A' est détectée sur les 4 images traitées

| Image       | Position Y détectée | Confiance |
|-------------|---------------------|-----------|
| Adaptive    | 200 px              | 0.85      |
| LAB         | 198 px              | 0.78      |
| Inverted    | 202 px              | 0.92      |
| CLAHE       | 199 px              | 0.81      |

**Calcul** :
```
y_sum = 200 + 198 + 202 + 199 = 799
count = 4
avg_y = 799 / 4 = 199.75 px
```

**Résultat** : `{'A': 199.75, ...}`

---

### Fonction auxiliaire : `clean_char(text)`

**Problème** : EasyOCR fait parfois des confusions visuelles :
- `0` (zéro) ↔ `O` (lettre o)
- `1` (un) ↔ `I` (lettre i)
- `5` ↔ `S`
- `|` (pipe) ↔ `I`

```python
OCR_CORRECTIONS = {
    '0': 'O', '1': 'I', '5': 'S', '2': 'Z', 
    '4': 'A', '8': 'B', '|': 'I', '$': 'S'
}

def clean_char(text):
    text = text.upper().strip()
    
    # Garde seulement les caractères alphanumériques
    text = ''.join(filter(str.isalnum, text))
    
    # On veut UN SEUL caractère
    if len(text) != 1:
        return ""
    
    # Application des corrections
    return OCR_CORRECTIONS.get(text, text)
```

**Exemple** :
- Input : `"0"` → Output : `"O"`
- Input : `"ABC"` → Output : `""` (trop long, rejeté)
- Input : `"Q"` → Output : `"Q"` (pas de correction)

---

## 📊 Module ENGINE.PY - Clustering K-Means

### Pourquoi du clustering ?

**Problème** : Les claviers ont 3 rangées de lettres, mais on ne peut pas utiliser de seuils Y fixes.

❌ **Approche naïve** (ne fonctionne pas) :
```python
if y < 150:
    rangée = "HAUT"
elif y < 250:
    rangée = "MILIEU"
else:
    rangée = "BAS"
```

**Pourquoi ça échoue ?**
- Si la photo est prise de loin, les Y seront tous entre 100-180
- Si la photo est prise en angle, les proportions changent
- Si le clavier est incliné, les seuils ne correspondent à rien

✅ **Solution : K-Means**
- Trouve automatiquement 3 groupes de positions Y
- S'adapte à chaque image
- Indépendant de l'échelle et de l'angle

---

### Fonction : `cluster_rows(validated_chars)`

```python
def cluster_rows(validated_chars):
    """
    Entrée : {'A': 199.75, 'Q': 150.2, 'Z': 248.5, ...}
    Sortie : {'A': 1, 'Q': 0, 'Z': 2, ...}
             où 0=Haut, 1=Milieu, 2=Bas
    """
    
    if len(validated_chars) < 4:
        return None  # Pas assez de lettres
    
    # ÉTAPE 1 : Préparer les données pour sklearn
    y_coords = np.array(list(validated_chars.values())).reshape(-1, 1)
    # Exemple : [[150.2], [199.75], [248.5], ...]
    
    # ÉTAPE 2 : Appliquer K-Means avec k=3
    n_clusters = 3
    if len(y_coords) < 3:
        n_clusters = len(y_coords)  # Fallback si trop peu de données
    
    kmeans = KMeans(
        n_clusters=n_clusters,
        random_state=42,    # Reproductibilité des résultats
        n_init=10           # 10 initialisations pour trouver le meilleur
    )
    labels = kmeans.fit_predict(y_coords)
    centers = kmeans.cluster_centers_.flatten()
    
    # ÉTAPE 3 : Trier les centres (petit Y = haut)
    sorted_indices = np.argsort(centers)
    # Si centers = [249, 150, 199] → sorted_indices = [1, 2, 0]
    
    # ÉTAPE 4 : Remapper les clusters vers des IDs ordonnés
    map_cluster = {
        old_idx: new_idx 
        for new_idx, old_idx in enumerate(sorted_indices)
    }
    # map_cluster = {1: 0, 2: 1, 0: 2}
    # Signifie : cluster 1 → rangée 0 (haut)
    #            cluster 2 → rangée 1 (milieu)
    #            cluster 0 → rangée 2 (bas)
    
    # ÉTAPE 5 : Assigner chaque lettre à sa rangée
    char_rows = {}
    chars_list = list(validated_chars.keys())
    for i, char in enumerate(chars_list):
        original_label = labels[i]
        row_id = map_cluster[original_label]
        char_rows[char] = row_id
    
    return char_rows
```

---

### Exemple visuel du clustering

**Entrée** (positions Y) :
```
Q: 150 px
W: 155 px
E: 148 px
A: 200 px
S: 198 px
D: 202 px
Z: 250 px
X: 248 px
C: 252 px
```

**K-Means détecte 3 centres** :
- Centre 1 : ~151 px
- Centre 2 : ~200 px
- Centre 3 : ~250 px

**Assignation** :
```
Rangée 0 (Haut) : Q (150), W (155), E (148)
Rangée 1 (Milieu) : A (200), S (198), D (202)
Rangée 2 (Bas) : Z (250), X (248), C (252)
```

**Résultat final** :
```python
{
    'Q': 0, 'W': 0, 'E': 0,  # Rangée haute
    'A': 1, 'S': 1, 'D': 1,  # Rangée milieu
    'Z': 2, 'X': 2, 'C': 2   # Rangée basse
}
```

---

## 🎯 Module ENGINE.PY - Scoring pondéré

### Philosophie du scoring

**Approche intelligente** : Au lieu de chercher une correspondance parfaite ligne par ligne, on utilise des **marqueurs forts** (lettres caractéristiques) avec un système de **bonus/malus**.

---

### Définition des layouts

```python
LAYOUT_RULES = {
    "AZERTY": {
        "TOP":  {'A', 'Z', 'E', 'R', 'T'},     # Lettres typiques en HAUT
        "MID":  {'Q', 'S', 'D', 'F', 'G', 'M'}, # Lettres au MILIEU
        "BOT":  {'W', 'X', 'C', 'V'}            # Lettres en BAS
    },
    "QWERTY": {
        "TOP":  {'Q', 'W', 'E', 'R', 'T', 'Y'},
        "MID":  {'A', 'S', 'D', 'F', 'G'},
        "BOT":  {'Z', 'X', 'C', 'V'}
    },
    "QWERTZ": {
        "TOP":  {'Q', 'W', 'E', 'R', 'T', 'Z'},  # Z en haut !
        "MID":  {'A', 'S', 'D', 'F', 'G'},
        "BOT":  {'Y', 'X', 'C', 'V'}             # Y en bas !
    }
}
```

**Lettres clés pour discriminer** :
- **A vs Q en position haute** → Différencie AZERTY de QWERTY/QWERTZ
- **Z en haut** → Indicateur de AZERTY ou QWERTZ
- **Y en bas** → Signe quasi-certain de QWERTZ
- **W en bas** → Typique AZERTY

---

### Fonction : `score_layout(char_to_row_map)`

```python
def score_layout(char_to_row_map):
    """
    Entrée : {'Q': 0, 'A': 1, 'Z': 2, ...}
    Sortie : (meilleur_layout, confiance, détails_scores)
    """
    
    scores = {'AZERTY': 0, 'QWERTY': 0, 'QWERTZ': 0}
    
    for char, detected_row in char_to_row_map.items():
        # detected_row : 0=Haut, 1=Milieu, 2=Bas
        
        for layout_name, rules in LAYOUT_RULES.items():
            
            # === RÈGLES POSITIVES (Bonus) ===
            
            # Si lettre détectée en haut ET qu'elle est dans TOP du layout
            if detected_row == 0 and char in rules["TOP"]:
                scores[layout_name] += 10
                # Bonus spécial pour lettres discriminantes
                if char in ['A', 'Q', 'Z', 'W']:
                    scores[layout_name] += 15

            # Si lettre détectée au milieu ET qu'elle est dans MID du layout
            elif detected_row == 1 and char in rules["MID"]:
                scores[layout_name] += 10
                if char in ['A', 'Q', 'M']:
                    scores[layout_name] += 15

            # Si lettre détectée en bas ET qu'elle est dans BOT du layout
            elif detected_row == 2 and char in rules["BOT"]:
                scores[layout_name] += 10
                if char in ['W', 'Z', 'Y', 'M']:
                    scores[layout_name] += 15
            
            # === RÈGLES NÉGATIVES (Malus / Contradictions) ===
            
            # Si Q en haut → PAS AZERTY (Q est au milieu en AZERTY)
            if detected_row == 0 and char == 'Q':
                scores['AZERTY'] -= 50
            
            # Si A en haut → PAS QWERTY/QWERTZ (A est au milieu)
            if detected_row == 0 and char == 'A':
                scores['QWERTY'] -= 50
                scores['QWERTZ'] -= 50
            
            # Si Z en haut → PAS QWERTY (Z est en bas en QWERTY)
            if detected_row == 0 and char == 'Z':
                scores['QWERTY'] -= 50
            
            # Si Y en bas → Probablement QWERTZ (Y en haut en QWERTY)
            if detected_row == 2 and char == 'Y':
                scores['QWERTZ'] += 40
                scores['QWERTY'] -= 20
    
    # === DÉCISION FINALE ===
    best_layout = max(scores, key=scores.get)
    max_score = scores[best_layout]
    
    # Calcul de la confiance (basé sur la marge avec le 2ème)
    sorted_scores = sorted(scores.values(), reverse=True)
    if len(sorted_scores) > 1:
        margin = sorted_scores[0] - sorted_scores[1]
        # Plus la marge est grande, plus on est confiant
        confidence = min(100, max(0, 50 + margin))
    else:
        confidence = 0
    
    # Si le score est négatif, c'est incertain
    if max_score <= 0:
        return "INCERTAIN", 0, scores
    
    return best_layout, confidence, scores
```

---

### Exemple de scoring complet

**Données d'entrée** :
```python
char_to_row_map = {
    'Q': 0,  # Q détecté en haut
    'W': 0,  # W détecté en haut
    'A': 1,  # A détecté au milieu
    'Z': 2,  # Z détecté en bas
    'Y': 0   # Y détecté en haut
}
```

**Calcul des scores** :

| Lettre | Rangée | Impact AZERTY | Impact QWERTY | Impact QWERTZ |
|--------|--------|---------------|---------------|---------------|
| **Q**  | 0      | -50 ❌ (Q pas en haut) | +25 ✅ (Q en TOP) | +25 ✅ (Q en TOP) |
| **W**  | 0      | +0 (W pas marqueur haut AZERTY) | +25 ✅ (W en TOP) | +25 ✅ (W en TOP) |
| **A**  | 1      | +25 ⚠️ (A milieu mais aussi en haut) | +25 ✅ (A en MID) | +25 ✅ (A en MID) |
| **Z**  | 2      | +10 (Z pas marqueur fort bas) | +25 ✅ (Z en BOT) | +0 (Z pas en bas) |
| **Y**  | 0      | +0 | +10 ✅ (Y en TOP) | -20 ❌ (Y pas en haut) |

**Scores finaux** :
- AZERTY : -15 points
- QWERTY : **135 points** ⭐
- QWERTZ : 55 points

**Marge** : 135 - 55 = 80 points  
**Confiance** : min(100, max(0, 50 + 80)) = **100%**

**Résultat** : `("QWERTY", 100, {...})`

---

## 💻 Module GUI_BENCHMARK.PY

### Objectif de l'interface

Créer une application graphique pour :
1. **Charger le modèle EasyOCR** (opération longue)
2. **Lancer un benchmark** sur un dossier d'images
3. **Comparer automatiquement** le résultat détecté avec la vérité terrain (nom du fichier)
4. **Afficher les statistiques** en temps réel (taux de réussite)

---

### Architecture de la classe `BenchmarkApp`

```python
class BenchmarkApp(ctk.CTk):
    def __init__(self):
        super().__init__()
        
        # Configuration CustomTkinter
        self.title("Benchmark Clavier - Auto Validation")
        self.geometry("1100x700")
        
        # Variables d'état
        self.folder_path = "data/inputs"  # Dossier par défaut
        self.is_running = False
        self.ocr_reader = None  # Instance EasyOCR (None au départ)
        
        # Statistiques
        self.total_processed = 0
        self.success_count = 0
        self.fail_count = 0
        
        # Création de l'interface
        self.create_sidebar()
        self.create_result_table()
```

---

### Composants de l'interface

#### 1. Sidebar (Panneau latéral)

```python
# Bouton de chargement OCR
self.btn_load = ctk.CTkButton(
    self.sidebar, 
    text="Charger l'OCR", 
    command=self.load_model,
    fg_color="#E59F2F"  # Orange
)

# Bouton de lancement (désactivé au départ)
self.btn_run = ctk.CTkButton(
    self.sidebar, 
    text="LANCER L'ANALYSE", 
    command=self.start_benchmark,
    state="disabled",  # Activé seulement après chargement OCR
    fg_color="#2CC985"  # Vert
)

# Labels de statistiques
self.lbl_total = ctk.CTkLabel(self.sidebar, text="Total: 0")
self.lbl_success = ctk.CTkLabel(self.sidebar, text="Succès: 0", text_color="#2CC985")
self.lbl_fail = ctk.CTkLabel(self.sidebar, text="Échecs: 0", text_color="#FF4444")
self.lbl_accuracy = ctk.CTkLabel(self.sidebar, text="Précision: 0.0%", font=("Roboto", 24, "bold"))

# Barre de progression
self.progress_bar = ctk.CTkProgressBar(self.sidebar)
self.progress_bar.set(0)
```

#### 2. Zone de résultats (ScrollableFrame)

Tableau dynamique avec 5 colonnes :
1. **Fichier** : Nom de l'image
2. **Attendu** : Layout extrait du nom de fichier
3. **Détecté** : Layout trouvé par l'algorithme
4. **Confiance** : Pourcentage de confiance
5. **Résultat** : ✅ ou ❌

---

### Chargement asynchrone de l'OCR

**Problème** : EasyOCR prend 5-10 secondes à charger → L'interface se fige

**Solution** : Thread séparé

```python
def load_model(self):
    """Charge EasyO