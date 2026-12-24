# Système de détection d'intrusions (IDS) multi-classes sur CIC-IDS2017

Projet de TP - Module *Machine Learning pour la sécurité des réseaux* - Master 1 ASR, Université A. Mira de Béjaïa (2026/2027).

- **Binôme :** HOCINA Sarah, MAKHLOUF Yasmine
- **Encadrante :** CHERIFI Feriel
- **Sujet :** Sujet 1 - IDS multi-classes (trafic normal et 14 familles d'attaques)

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `ASR_PROJ_final.ipynb` | Notebook complet : exploration, prétraitement, sélection de variables, comparaison des modèles, évaluation, analyse critique |
| `Rapport_Projet_IDS.pdf` | Rapport du projet (14 pages) |
| `generer_rapport.py` | Script qui génère le rapport PDF et ses figures |
| `requirements.txt` | Bibliothèques Python nécessaires |
| `comparaison_modeles.csv`, `features_top25.json` | Résultats de la validation croisée et variables retenues |
| `*.png` | Figures produites par le notebook |

## Données

Jeu de données **CIC-IDS2017** (Canadian Institute for Cybersecurity, Université du Nouveau-Brunswick) : https://www.unb.ca/cic/datasets/ids-2017.html

Télécharger l'archive `MachineLearningCSV.zip` et placer les **8 fichiers CSV** dans le même dossier que le notebook. Les CSV ne sont pas versionnés (environ 850 Mo).

## Reproduire les résultats

```
pip install -r requirements.txt
jupyter notebook
```

Ouvrir `ASR_PROJ_final.ipynb`, puis **Kernel > Restart & Run All**. La graine aléatoire est fixée à 42. La validation croisée est la partie la plus longue.

Pour régénérer le rapport PDF : `python generer_rapport.py` (placer le logo et `confusion_LightGBM.png` dans le même dossier, facultatif).

## Méthode en bref

1. Nettoyage : suppression des valeurs infinies ou manquantes, des doublons (avant le découpage), des colonnes constantes.
2. Échantillonnage : plafond de 100 000 flux par classe, classes rares conservées en entier.
3. Découpage 80/20 stratifié, normalisation ajustée sur l'apprentissage seul.
4. Sélection de 25 variables sur 70 (corrélation, importance Random Forest, information mutuelle).
5. Comparaison de Random Forest, LightGBM et de la régression logistique en validation croisée à 5 plis.
6. Évaluation orientée sécurité et analyse critique (fuite de données, généralisation, faux positifs).

Les résultats chiffrés et leur interprétation sont dans le rapport.

## Sources

- I. Sharafaldin, A. Habibi Lashkari, A. A. Ghorbani, *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*, ICISSP 2018.
- G. Engelen, V. Rimmer, W. Joosen, *Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study*, IEEE Security and Privacy Workshops, 2021.
- Bibliothèques : pandas, NumPy, scikit-learn, LightGBM, matplotlib, seaborn, ReportLab.

## Aide à la rédaction

Un assistant d'IA (Claude, Anthropic) a été utilisé comme aide pour structurer le code et la rédaction du rapport. Les résultats proviennent de l'exécution du notebook par les auteurs.
