# Résumé - Metric Learning & Contrastive Learning
**Master ID3D - Julie Digne (LIRIS-CNRS)**

## 🎯 Objectif Principal

**Apprendre une distance** entre objets en les plongeant dans un espace de haute dimension, particulièrement quand :
- La distance réelle est trop coûteuse à calculer (ex: transport optimal)
- La distance ne peut pas être calculée directement (ex: style, similarité perceptuelle)

---

## 🏗️ Architecture de Base : Réseau Siamois

**Principe** : Réseau qui traite plusieurs entrées en parallèle avec des poids partagés
- Permet de comparer des objets dans un espace latent
- Produit des embeddings qui capturent les similarités/différences

---

## 📊 Fonctions de Perte

### 1. **Distance Loss** (Distance Connue)
Quand on connaît la distance exacte entre paires (pi, qi) :

```
l(θ,(xi, yi)) = Σ |fθ(xi) − fθ(yi)| − di
```

**Usage** : Quand les distances sont disponibles mais coûteuses à recalculer

---

### 2. **Pairwise Siamese Loss** (Exemples Positifs/Négatifs)

Quand on ne peut pas calculer la distance, mais on a des exemples similaires (+) et différents (-) :

**Perte positive** (rapprocher les similaires) :
```
L+(x, x+) = ∥fθ(x) − fθ(x+)∥²
```

**Perte négative** (éloigner les différents) :
```
L−(x, x−) = max(0, m − ∥fθ(x) − fθ(x−)∥²)
```
où **m** = marge (seuil minimal de séparation)

**Perte totale** :
```
L(X) = Σ L+(xi, xi+) + Σ L−(xj, xj−)
```

---

### 3. **Triplet Loss** (Apprentissage par Triplets)

Apprend avec des triplets (x, x+, x−) :
- **x** = ancre (point de référence)
- **x+** = exemple positif (similaire)
- **x−** = exemple négatif (différent)

**Formule** :
```
D+(x, x+) = ∥T(x) − T(x+)∥²
D−(x, x−) = ∥T(x) − T(x−)∥²

L(x, x+, x−) = max(0, m + D+(x, x+) − D−(x, x−))
```

**Intuition** : Forcer D+(x, x+) < D−(x, x−) avec une marge m

**Perte finale** :
```
L(X) = (1/n) Σ L(xi, xi+, xi−)
```

**Avantage** : Plus efficace que pairwise, compare directement positif vs négatif

---

### 4. **Contrastive Loss** (Avec Labels)

Quand on a des données xi avec labels yi :

```
Lθ(x, y) = 1[yi=yj] ∥fθ(xi) − fθ(xj)∥²₂ 
          + 1[yi≠yj] max(0, ε − ∥fθ(xi) − fθ(xj)∥²)
```

**Principe** :
- Minimiser la distance pour **mêmes labels**
- Maximiser la distance pour **labels différents** (avec seuil ε)

---

## 🔬 Applications Pratiques

### **1. Transport Optimal [Courty 2018]**

**Problème** : Distances de Wasserstein trop coûteuses à calculer

**Solution** : Apprendre ces distances avec un réseau neuronal
- **Gain de temps considérable** (voir comparaison temporelle dans le cours)
- Permet d'utiliser ces distances dans des applications temps réel

**Résultats** : Approximation fidèle avec réduction massive du temps de calcul

---

### **2. Comparaison de Style [Lim 2016]**

**Objectif** : Convertir la similarité de style perceptuel en mesure de distance

**Données** : 
- Formes 3D avec métadonnées (similaires ou non)
- Utilise des rendus multi-vues (multiview CNN)

**Approche** : Triplet loss pour apprendre quelles formes se ressemblent stylistiquement

---

### **3. CLIP [Radford et al. 2021]** ⭐ Important!

**Concept révolutionnaire** : Apprentissage vision-langage

**Architecture** :
- Encodeur d'images
- Encodeur de texte
- Apprentissage contrastif pour associer images et descriptions

**Objectif** : Apprendre quelle légende correspond à quelle image

**Impact** : 
- **Crucial pour les méthodes text-to-image** (Stable Diffusion, DALL-E, etc.)
- Permet la génération d'images à partir de descriptions textuelles
- Base des modèles de diffusion modernes

**Principe** : Maximiser la similarité entre image et texte correspondant, minimiser pour les paires incorrectes

---

## 🎓 Points Clés à Retenir pour l'Examen

### Concepts Fondamentaux
1. **Metric learning** = apprendre une distance plutôt que de la calculer
2. **Réseaux siamois** = poids partagés, traitement parallèle
3. **Embeddings** = représentations dans espace latent où distance = similarité

### Progression des Méthodes
1. **Distance loss** → quand distance connue
2. **Pairwise loss** → exemples positifs/négatifs séparés
3. **Triplet loss** → comparaison directe ancre/positif/négatif
4. **Contrastive loss** → avec labels supervisés

### Différences Importantes

| Méthode | Input | Avantage | Usage |
|---------|-------|----------|-------|
| Distance Loss | Paires + distance | Précis si distance connue | Approximation de distances coûteuses |
| Pairwise | Paires (+/-) | Simple | Similarité binaire |
| Triplet | Triplets | Comparaison relative | Ranking, style |
| Contrastive | Labels | Supervision forte | Classification, CLIP |

### Formules à Maîtriser
- **Triplet loss** : max(0, m + D+ - D-)
- **Marge m/ε** : seuil de séparation minimal
- **max(0, ...)** : ne pénalise que si contrainte violée

### Applications Clés
1. **Transport optimal** → gain computationnel
2. **Comparaison de style** → perception humaine
3. **CLIP** → révolution vision-langage pour génération d'images

---

## 💡 Conseils pour l'Examen

- Comprendre **pourquoi** on utilise chaque loss (pas juste les formules)
- Savoir expliquer la **différence pairwise vs triplet**
- Connaître les **applications pratiques** (surtout CLIP!)
- Comprendre le rôle de la **marge** dans les losses
- Savoir quand utiliser quelle méthode selon le problème

**Bon courage pour votre examen ! 📚✨**
