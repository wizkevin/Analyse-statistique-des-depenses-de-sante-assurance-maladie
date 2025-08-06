# 📊 Analyse des dépenses de santé à partir des données DAMIR – Assurance Maladie

## 🎯 Objectif

Ce projet traite de la réalisation d’une étude statistique et exploratoire approfondie sur le jeu de données DAMIR (Dépenses d’Assurance Maladie Inter-Régimes) : traitement, visualisation et modélisation des dépenses de santé inter-régimes.

## Source de données

- URL: https://open-data-assurance-maladie.ameli.fr/depenses/download.php?Dir_Rep=Open_DAMIR&Annee=2024

- Fichiers utilisés

```

├── A202401.csv.gz
├── A202402.csv.gz
├── A202403.csv.gz
├── A202404.csv.gz
├── A202405.csv.gz
├── A202406.csv.gz
├── A202407.csv.gz
├── A202408.csv.gz
├── A202409.csv.gz
├── A202410.csv.gz
├── A202411.csv.gz
└── A202412.csv.gz

```

###  Réalisation

- Structuration et nettoyage de plus de 2 millions de lignes mensuelles de remboursements
- Agrégation spatio-temporelle et création d’indicateurs personnalisés (dépense/habitant, remboursement, dépassements)
- Visualisation des disparités régionales: Histogrammes, evolution temporelle, heatmaps
- Restitution claire via tableaux de bord interactifs 
- Prédiction des tendances de dépenses de santé avec des modèles ML (Prophet, XGBoost)

---

**NB :** Cette version du code est amenée à évoluer dans le temps.

