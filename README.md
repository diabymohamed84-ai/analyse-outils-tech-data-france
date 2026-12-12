# Analyse des outils Tech & Data demandés en France (Python & Power BI)

Projet d'analyse de données portant sur la demande des outils Tech, Data et IA en France. L'objectif est d'identifier les technologies les plus recherchées par métier à travers un pipeline de préparation sous **Python** et une restitution interactive sous **Power BI**.

![<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b8c27713-0788-4f07-804a-7029c2f517e5" />
(assets/rapport_powerbi.png)

---

## 🎯 Objectifs du projet

* **Nettoyer et structurer** un jeu de données d'offres d'emploi filtré sur le marché français (`France`).
* **Dédupliquer le périmètre** sur le couple `(role, tool)` afin d'obtenir une base analytique cohérente de **174 lignes uniques** représentant **666 offres** au total.
* **Modéliser des indicateurs DAX** dynamiques (volumes d'offres, parts en pourcentage, comptages distincts d'outils et de métiers).
* **Concevoir un rapport Power BI** lisible en un coup d'œil (mise en page en *Z-Pattern* sur format 16:9) destiné à une présentation métier ou un entretien.

---

## 📊 Principaux résultats

* **Volume analysé :** **666 offres** réparties sur **174 couples uniques** `(Métier × Outil)`.
* **Outil leader :** **`mistral`** arrive en tête en volume d'offres sur le périmètre dédupliqué, illustrant la forte demande autour des technologies d'IA générative en France.
* **Exploration par métier :** les intitulés de postes sont volontairement conservés en anglais (*Data Analyst*, *Data Engineer*, etc.) afin de respecter les standards du marché et faciliter le filtrage interactif.

---

## 🛠️ Stack technique & Architecture

* **Préparation des données :** Python (`pandas`)
* **Modélisation & Visualisation :** Microsoft Power BI Desktop (`DAX`)

### Structure du dépôt

```text
analyse-outils-tech-data-france/
├── assets/
│   └── rapport_powerbi.png                 # Capture d'écran du rapport final
├── data/
│   └── role_tool_fr_clean.csv              # Jeu de données nettoyé (174 lignes)
├── scripts/
│   └── clean_data.py                       # Script Python de filtrage et déduplication
├── analyse_outils_tech_data_france.pbix    # Rapport Power BI complet
└── README.md

⚙️ Méthodologie

1. Préparation des données (Python)
Filtrage géographique : conservation des lignes correspondant au marché français.

Déduplication : suppression des doublons sur la clé (role, tool) pour aboutir à 174 entrées uniques.

Standardisation : renommage des colonnes en français pour la couche de présentation tout en conservant les intitulés de métiers en anglais.

2. Modélisation & Mesures DAX (Power BI)
Total des offres :

Extrait de code
Total Offres = SUM('role_tool_fr_clean'[nb_offres])
Part des offres (%) par rapport au total global :

Extrait de code
Part Offres % = 
DIVIDE(
    [Total Offres],
    CALCULATE(
        [Total Offres],
        ALL('role_tool_fr_clean')
    )
)
Nombre d'outils distincts :

Extrait de code
Nombre Outils = DISTINCTCOUNT('role_tool_fr_clean'[outil])
Nombre de métiers distincts :

Extrait de code
Nombre Métiers = DISTINCTCOUNT('role_tool_fr_clean'[role])
3. Design & Ergonomie du rapport
Grille en Z (Z-Pattern) : titre et segment de filtrage métier en haut, cartes KPI au centre (Total Offres, Nombre Outils, Nombre Métiers), graphique à barres horizontales (Top Outils) et matrice détaillée en bas.

Sobriété visuelle : palette restreinte, suppression des axes redondants et étiquettes de données directes.

🚀 Comment consulter le projet
En ligne : consultez l'aperçu visuel directement en haut de ce README.md (ou le fichier PDF exporté si inclus).

En local (interactif) :

Clonez ou téléchargez ce dépôt.

Ouvrez analyse_outils_tech_data_france.pbix avec Power BI Desktop.

Utilisez le segment métier en haut à droite pour filtrer dynamiquement les indicateurs et le classement des outils.
