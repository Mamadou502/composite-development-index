# Indice composite de développement pour 127 pays : ACP, classification et analyse discriminante

**Français** | [English](README.md)

Projet d'Analyse des Données Multidimensionnelles (R), 2e année Analyste Statisticien, ENSAE Pierre Ndiaye de Dakar, mars 2026.
Auteur : **Ahamed MAMADOU ABDOUL-KARIM**. Encadrement : M. Thierno Ibrahima BARRY.

## Objectif

Résumer 14 indicateurs économiques et démographiques (croissance, structure du PIB, accès à l'eau, téléphonie, Internet, mortalité infantile, structure par âge, population rurale…) en **un seul indice**, l'IDES (Indice de Développement Économique et Social), pour 127 pays, puis vérifier que cet indice sépare bien des groupes de pays cohérents.

## Démarche

**1. ACP normée** (FactoMineR). Critère de Kaiser, inertie cumulée et règle du coude : 2 axes retenus, qui résument **65,5 %** de l'information.

| Axe | Valeur propre | Variance | Lecture |
|---|---|---|---|
| Axe 1 | $\lambda_1$ | 52,9 % | niveau de développement socio-économique |
| Axe 2 | $\lambda_2$ | 12,6 % | structure économique (industrie et exportations contre services) |

**2. Construction de l'indice** en 4 étapes, pour chaque pays $i$ et chaque variable $k$ :

Normalisation min-max (le sens des variables négatives est inversé) :

$$I_{ik} = \frac{x_{ik} - \min_i x_{ik}}{\max_i x_{ik} - \min_i x_{ik}} \in [0, 1]$$

Indice par axe $\alpha \in \lbrace 1, 2 \rbrace$, pondéré par les contributions des variables à l'axe :

$$I_{i\alpha} = \sum_{k=1}^{14} \omega_{\alpha k}  I_{ik} \qquad \text{avec} \qquad \omega_{\alpha k} = \frac{\text{contrib}(\alpha, k)}{\sum_{l=1}^{14} \text{contrib}(\alpha, l)}$$

Agrégation pondérée par les valeurs propres :

$$IC_i = \frac{\lambda_1}{\lambda_1 + \lambda_2}  I_{i1} + \frac{\lambda_2}{\lambda_1 + \lambda_2}  I_{i2} = 0{,}808  I_{i1} + 0{,}192  I_{i2}$$

Normalisation finale :

$$\text{IDES}_i = \frac{IC_i - \min_j IC_j}{\max_j IC_j - \min_j IC_j} \in [0, 1]$$

**3. Classification** des pays : CAH (Ward) sur les coordonnées factorielles. Le nombre de classes est choisi par les indices de niveau, les sauts d'inertie et le **coefficient de silhouette** :

$$s(i) = \frac{b(i) - a(i)}{\max\lbrace a(i),  b(i) \rbrace}$$

où $a(i)$ est la distance moyenne de $i$ aux pays de sa classe et $b(i)$ la distance moyenne à la classe voisine la plus proche. Consolidation par **K-means** (25 initialisations), table de concordance CAH / K-means et parangon de chaque classe.

**4. Validation par analyse discriminante linéaire** (MASS) : échantillon d'apprentissage 80 % / test 20 % stratifié, puis validation croisée leave-one-out.

## Principaux résultats

- Classement cohérent avec la réalité : Suède, Luxembourg, Suisse et Danemark en tête ; Niger, Éthiopie, Centrafrique et Mali en bas.
- **3 classes** de pays : économie agricole et faible développement (37 pays), en développement à économie tertiaire (61 pays), développés à économie de services (29 pays).
- L'analyse discriminante retrouve les classes avec **91,7 %** de bien classés sur l'échantillon test et **95,3 %** en validation croisée.

## Contenu du dépôt

```
code/indice_composite_ACP.Rmd   code R Markdown complet (ACP, indice, CAH, K-means, AFD)
rapport/                        rapport final (PDF)
```

En haut du fichier `.Rmd`, `afficher <- TRUE` produit le rapport complet avec tous les tableaux et graphiques ; `afficher <- FALSE` produit la version courte (5 pages) demandée pour le cours.

## Données

Le fichier `Projet_AS2_2026.xlsx` (feuille `TP1_ACP_F`) a été fourni dans le cadre du cours et n'est pas inclus ici. Pour reproduire, placez-le à côté du fichier `.Rmd`.

Packages : `readxl`, `dplyr`, `tibble`, `ggplot2`, `knitr`, `FactoMineR`, `factoextra`, `corrplot`, `RColorBrewer`, `cluster`, `dendextend`, `MASS`, `caret`.
