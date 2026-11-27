# Flux domicile-travail et distances inter-zones d'emploi (Ille-et-Vilaine)

Traitements sous R des flux domicile-travail entrants et des distances parcourues par les actifs travaillant dans une zone d'emploi d'Ille-et-Vilaine sans y résider (recensement Insee 2020), en amont d'une représentation cartographique sous QGIS.

## Contenu du dépôt

- [`01_flux.Rmd`](01_flux.Rmd) / [`01_flux.md`](01_flux.md) : préparation des données Insee et agrégation des flux entrants inter-ZE.
- [`02_distances.Rmd`](02_distances.Rmd) / [`02_distances.md`](02_distances.md) : calcul des distances moyennes et médianes pondérées par zone d'emploi à partir des centroïdes communaux IGN (EPSG:2154).
- `data/` *(non versionné)* : données sources brutes (Insee, IGN).
- `res/` *(non versionné)* : tables intermédiaires et exports générés.

## Configuration

### Sources des données

Les données brutes ne sont pas hébergées sur ce dépôt et doivent être placées dans le dossier `data/` avant exécution :

- **Insee, Mobilités professionnelles en 2020 : déplacements domicile - lieu de travail**  
source : https://www.insee.fr/fr/statistiques/7630376
fichier : `data/base-flux-mobilite-domicile-lieu-travail-2020.csv`  

- **Insee, Zonage en zones d'emploi 2020** 
source : https://www.insee.fr/fr/information/4652957
fichier : `data/zones_emploi.csv`  

- **IGN, Centroïdes des communes 2020 (avec DROM rapprochés)**  
source : https://www.data.gouv.fr/datasets/contours-des-communes-de-france-simplifie-avec-regions-et-departement-doutre-mer-rapproches?resource_id=656259f2-7e5c-4517-9da0-c004b7de7052
fichier : `data/p-com2020.zip`

### Packages

**Packages R à installer au préalable :**
- **`dplyr`**
- **`tidyr`**
- **`sf`**
- **`spatstat.geom`**
- **`knitr`**
- **`rmarkdown`**

## Limites méthodologiques

La distance prise en compte est la distance euclidienne de centroïde à centroïde, elle ne reflète donc pas la distance routière réelle parcourue par les actifs.