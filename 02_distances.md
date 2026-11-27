Mobilité domicile-travail - 2. Distances moyennes et médianes des flux
inter-zones d’emploi
================

- [Objectifs, périmètres et sources](#objectifs-périmètres-et-sources)
- [Configuration](#configuration)
- [Import des données et préparation des
  données](#import-des-données-et-préparation-des-données)
- [Jointure géométries](#jointure-géométries)
- [Calcul des distances](#calcul-des-distances)
- [Calcul des moyennes et médianes par
  ZE](#calcul-des-moyennes-et-médianes-par-ze)

## Objectifs, périmètres et sources

Ce document vise à estimer les distances moyennes et médianes parcourues
par les actifs travaillant dans une autre zone d’emploi que celle de
leur commune de résidence.

Il mobilise deux jeux de données :\
- la table des flux inter-ZE (hors intra-ZE) produite dans le script 1
(`flux.Rmd`) - le référentiel de l’IGN [Centroïdes des communes 2020
avec Droms
rapprochés](https://www.data.gouv.fr/datasets/contours-des-communes-de-france-simplifie-avec-regions-et-departement-doutre-mer-rapproches?resource_id=656259f2-7e5c-4517-9da0-c004b7de7052)

Les fichiers sources sont enregistrés dans les dossier `data/` et
`res/`:\
- data/p-com2020.zip/p_com2020.shp - res/mobilite-ze.rds

## Configuration

### Packages

``` r
library(sf)
library(dplyr)
library(spatstat.geom)
```

### Variables

Zones d’emplois 2020 comprenant une commune d’Ille-et-Vilaine ont été
sélectionnées : Rennes (5315), Saint-Malo (5317), Vitré (5319), Redon
(0062), Fougères (5305) et Ploërmel (5311).

``` r
ze_35_select <- c("5315", "5317", "5319", "0062", "5305", "5311")
```

## Import des données et préparation des données

### Flux inter-ZE

#### Import rds

``` r
mobilite_ze <- readRDS("res/mobilite-ze.rds")
head(mobilite_ze)
```

    ##   CODGEO                  LIBGEO  DCLT                   L_DCLT
    ## 1  01001 L'Abergement-Clémenciat 01001  L'Abergement-Clémenciat
    ## 2  01001 L'Abergement-Clémenciat 01004        Ambérieu-en-Bugey
    ## 3  01001 L'Abergement-Clémenciat 01053          Bourg-en-Bresse
    ## 4  01001 L'Abergement-Clémenciat 01088          Charnoz-sur-Ain
    ## 5  01001 L'Abergement-Clémenciat 01093 Châtillon-sur-Chalaronne
    ## 6  01001 L'Abergement-Clémenciat 01134                  Crottet
    ##   NBFLUX_C20_ACTOCC15P ZE_travail   ZElib_travail ZE_domicile  ZElib_domicile
    ## 1            51.797254       8405 Bourg en Bresse        8405 Bourg en Bresse
    ## 2             9.384544       8405 Bourg en Bresse        8405 Bourg en Bresse
    ## 3            46.767829       8405 Bourg en Bresse        8405 Bourg en Bresse
    ## 4             4.608727       8405 Bourg en Bresse        8405 Bourg en Bresse
    ## 5            84.480804       8405 Bourg en Bresse        8405 Bourg en Bresse
    ## 6             4.777331       0059           Mâcon        8405 Bourg en Bresse

#### Sélection ZE

Sélection des ZE cibles, hors flux intra-ZE.

``` r
mobilite_ze_35 <- mobilite_ze %>% 
  filter(
    ZE_travail %in% ze_35_select, 
    ZE_travail != ZE_domicile)
```

### Centroïdes des communes

#### Import via vsizip

``` r
communes_centroides <- st_read("/vsizip/data/p-com2020.zip/p_com2020.shp")
```

    ## Reading layer `p_com2020' from data source 
    ##   `/vsizip/data/p-com2020.zip/p_com2020.shp' using driver `ESRI Shapefile'
    ## Simple feature collection with 34962 features and 10 fields
    ## Geometry type: POINT
    ## Dimension:     XY
    ## Bounding box:  xmin: -567448 ymin: 5069643 xmax: 1061905 ymax: 6633907
    ## Projected CRS: WGS 84 / Pseudo-Mercator

``` r
head(communes_centroides)
```

    ## Simple feature collection with 6 features and 10 fields
    ## Geometry type: POINT
    ## Dimension:     XY
    ## Bounding box:  xmin: 545802 ymin: 5740017 xmax: 623510 ymax: 5804545
    ## Projected CRS: WGS 84 / Pseudo-Mercator
    ##   xcl3857 ycl3857 codgeo  xcl4326  ycl4326 reg dep                  libgeo
    ## 1  547791 5804545  01001 4.920890 46.15078  84  01 L'Abergement-Clémenciat
    ## 2  603724 5781505  01002 5.423345 46.00721  84  01   L'Abergement-de-Varey
    ## 3  596624 5773684  01004 5.359565 45.95839  84  01       Ambérieu-en-Bugey
    ## 4  545802 5779690  01005 4.903023 45.99589  84  01     Ambérieux-en-Dombes
    ## 5  623510 5740017  01006 5.601086 45.74775  84  01                 Ambléon
    ## 6  596799 5781594  01007 5.361137 46.00777  84  01                Ambronay
    ##                             NOM_CHF         STATUT               geometry
    ## 1 Mairie de l'Abergement-Clémenciat Commune simple POINT (547791 5804545)
    ## 2   Mairie de l'Abergement-de-Varey Commune simple POINT (603724 5781505)
    ## 3        Mairie d'Ambérieu-en-Bugey Commune simple POINT (596624 5773684)
    ## 4      Mairie d'Ambérieux-en-Dombes Commune simple POINT (545802 5779690)
    ## 5                  Mairie d'Ambléon Commune simple POINT (623510 5740017)
    ## 6                 Mairie d'Ambronay Commune simple POINT (596799 5781594)

#### Reprojection 2154

``` r
communes_centroides <- st_transform(communes_centroides, 2154)
```

#### Suppression des espaces superflus (spéciaux, multiples et extrémités)

``` r
communes_centroides <- communes_centroides %>%
  dplyr::mutate(
    libgeo = trimws(gsub("\\s+", " ", gsub("[\u00A0\u200B\uFEFF]", " ", libgeo)))
  )
```

## Jointure géométries

### Ajout centroides sur mobilite_ze_35

``` r
mobilite_ze_35_centroides <- mobilite_ze_35 %>%
  left_join(
    communes_centroides %>%
      select(codgeo, geometry) %>% 
      distinct(codgeo, .keep_all = TRUE), 
    by = c("CODGEO" = "codgeo")
    ) %>%
  rename(geom_depart = geometry) %>%
  left_join(
    communes_centroides %>% 
      select(codgeo, geometry) %>% 
      distinct(codgeo, .keep_all = TRUE), 
    by = c("DCLT" = "codgeo")
    ) %>%
  rename(geom_arrivee = geometry)
```

### Verif

``` r
nb_geom_manquantes <- sum(
  lengths(mobilite_ze_35_centroides$geom_depart) == 0 |
    lengths(mobilite_ze_35_centroides$geom_arrivee) == 0
)

cat("Nombre d'entités sans géométries : ", nb_geom_manquantes)
```

    ## Nombre d'entités sans géométries :  0

``` r
rm(nb_geom_manquantes)
```

## Calcul des distances

La distance prise en compte est la distance euclidienne de centroïde à
centroïde, elle ne reflète donc pas correctement la distance réelle
parcourue par les actifs.

### Distance euclidienne de commune à commune (centroïdes IGN), en mètres

``` r
mobilite_ze_35_centroides_dist <- mobilite_ze_35_centroides %>%
    mutate(distance = as.numeric(
      st_distance(
        st_sfc(geom_depart, crs = 2154), 
        st_sfc(geom_arrivee, crs = 2154), 
        by_element = TRUE)))
```

### Verif

``` r
nb_dist_manquantes <- sum(lengths(mobilite_ze_35_centroides_dist$distance) == 0 | is.na(mobilite_ze_35_centroides_dist$distance))

cat("Nombre d'entités sans distance : ", nb_dist_manquantes)
```

    ## Nombre d'entités sans distance :  0

``` r
rm(nb_dist_manquantes)
```

## Calcul des moyennes et médianes par ZE

``` r
mobilite_ze_35_ag_dist <- mobilite_ze_35_centroides_dist %>%
  filter(!is.na(distance), !is.na(NBFLUX_C20_ACTOCC15P), NBFLUX_C20_ACTOCC15P > 0) %>%
  group_by(ZE_travail) %>%
  summarise(
    moyenne_ponderee = sum(distance * NBFLUX_C20_ACTOCC15P) / sum(NBFLUX_C20_ACTOCC15P),
    mediane_ponderee = weighted.median(distance, NBFLUX_C20_ACTOCC15P),
    flux_autre_ze = sum(NBFLUX_C20_ACTOCC15P)
  ) %>%
  ungroup()

knitr::kable(
  mobilite_ze_35_ag_dist, 
  digits = 0,
  col.names = c("ZE travail", "Dist. moyenne", "Dist. médiane", "Nb actifs autre ZE")
  )
```

| ZE travail | Dist. moyenne | Dist. médiane | Nb actifs autre ZE |
|:-----------|--------------:|--------------:|-------------------:|
| 0062       |         55305 |         27876 |               7395 |
| 5305       |         44867 |         26616 |               7626 |
| 5311       |         41489 |         24989 |               8166 |
| 5315       |         71502 |         39040 |              48473 |
| 5317       |         52707 |         22464 |              11279 |
| 5319       |         39483 |         23731 |              12038 |
