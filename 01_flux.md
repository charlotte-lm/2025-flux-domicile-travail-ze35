1. Mobilité domicile-travail : flux inter-zones d’emploi
================

- [Objectifs, périmètres et sources](#objectifs-périmètres-et-sources)
- [Configuration](#configuration)
- [Import et préparation des
  données](#import-et-préparation-des-données)
- [Jointure codes ZE et export rds](#jointure-codes-ze-et-export-rds)
- [Agrégation des flux](#agrégation-des-flux)
- [Sélection ZE 35 et export csv](#sélection-ze-35-et-export-csv)

## Objectifs, périmètres et sources

L’objectif est de mesurer, pour chaque zone d’emploi d’Ille-et-Vilaine,
les flux entrants de travailleurs habitant dans une autre zone d’emploi.

Il mobilise deux jeux de données de l’Insee, téléchargés depuis son site
Internet :\
- la base flux de Mobilité 2020
(<https://www.insee.fr/fr/statistiques/7630376>) ; - le référentiel zone
d’emplois 2020 (<https://www.insee.fr/fr/information/4652957>).

Les fichiers sources sont enregistrés dans le dossier `data/` :\
- zones_emploi.csv - base-flux-mobilite-domicile-lieu-travail-2020.csv

Le script 2 (`distances.Rmd`) complète ce traitement par un calcul des
distances moyennes et médianes parcourues par les actifs travaillant
dans une autre zone d’emploi que celle de leur commune de résidence,
pour chaque zone d’emploi sélectionnée

## Configuration

### Packages

``` r
library(dplyr)
library(tidyr)
```

### Variables

Zones d’emplois 2020 comprenant une commune d’Ille-et-Vilaine ont été
sélectionnées : Rennes (5315), Saint-Malo (5317), Vitré (5319), Redon
(0062), Fougères (5305) et Ploërmel (5311).

``` r
ze_35_select <- c("5315", "5317", "5319", "0062", "5305", "5311")
```

## Import et préparation des données

### Zones d’emploi

Table d’appartenance des communes aux zones d’emploi 2020.

``` r
zones_emploi <- read.csv(
  "data/zones_emploi.csv", 
  sep=";", 
  colClasses = c(
    CODGEO = "character",
    ZE2020 = "character"
    )
  )

head(zones_emploi)
```

    ##   CODGEO                  LIBGEO ZE2020              LIBZE2020 ZE_PARTIE_REG
    ## 1  01001 L'Abergement-Clémenciat   8405        Bourg en Bresse              
    ## 2  01002   L'Abergement-de-Varey   8405        Bourg en Bresse              
    ## 3  01004       Ambérieu-en-Bugey   8405        Bourg en Bresse              
    ## 4  01005     Ambérieux-en-Dombes   8434 Villefranche-sur-Saône              
    ## 5  01006                 Ambléon   8404                 Belley              
    ## 6  01007                Ambronay   8405        Bourg en Bresse              
    ##   DEP REG
    ## 1  01  84
    ## 2  01  84
    ## 3  01  84
    ## 4  01  84
    ## 5  01  84
    ## 6  01  84

### Mobilité domicile-travail (`mobilite-domicile-lieu-travail.csv`)

Flux de commune à commune

``` r
mobilite <- read.csv(
  "data/base-flux-mobilite-domicile-lieu-travail-2020.csv",
  sep = ";",
  colClasses = c(
    CODGEO = "character",
    DCLT = "character"
  )
)

head(mobilite)
```

    ##   CODGEO                  LIBGEO  DCLT                   L_DCLT
    ## 1  01001 L'Abergement-Clémenciat 01001  L'Abergement-Clémenciat
    ## 2  01001 L'Abergement-Clémenciat 01004        Ambérieu-en-Bugey
    ## 3  01001 L'Abergement-Clémenciat 01053          Bourg-en-Bresse
    ## 4  01001 L'Abergement-Clémenciat 01088          Charnoz-sur-Ain
    ## 5  01001 L'Abergement-Clémenciat 01093 Châtillon-sur-Chalaronne
    ## 6  01001 L'Abergement-Clémenciat 01134                  Crottet
    ##   NBFLUX_C20_ACTOCC15P
    ## 1            51.797254
    ## 2             9.384544
    ## 3            46.767829
    ## 4             4.608727
    ## 5            84.480804
    ## 6             4.777331

``` r
summary(mobilite)
```

    ##     CODGEO             LIBGEO              DCLT              L_DCLT         
    ##  Length:977682      Length:977682      Length:977682      Length:977682     
    ##  Class :character   Class :character   Class :character   Class :character  
    ##  Mode  :character   Mode  :character   Mode  :character   Mode  :character  
    ##                                                                             
    ##                                                                             
    ##                                                                             
    ##  NBFLUX_C20_ACTOCC15P
    ##  Min.   :     0.00   
    ##  1st Qu.:     4.97   
    ##  Median :     5.14   
    ##  Mean   :    28.12   
    ##  3rd Qu.:    13.77   
    ##  Max.   :166284.56

``` r
# traitements des codes arrondissements de Marseille, Paris, et Lyon
paris_arr <- sprintf("751%02d", 1:20)
lyon_arr <- sprintf("693%02d", 81:89)
marseille_arr <- sprintf("132%02d", 1:16)

mobilite <- mobilite %>%
  mutate(
    CODGEO = case_when(
      CODGEO %in% paris_arr ~ "75056",
      CODGEO %in% lyon_arr ~ "69123",
      CODGEO %in% marseille_arr ~ "13055",
      TRUE ~ CODGEO
    ),
    DCLT = case_when(
      DCLT %in% paris_arr ~ "75056",
      DCLT %in% lyon_arr ~ "69123",
      DCLT %in% marseille_arr  ~ "13055",
      TRUE ~ DCLT
    )
  )

# traitement Fleurigné (35112), commune fusionnée dans La Chapelle-Fleurigné (35062)
mobilite$CODGEO[mobilite$CODGEO == "35112"] <- "35062"
mobilite$DCLT[mobilite$DCLT == "35112"] <- "35062"
```

#### Suppression des espaces superflus (spéciaux, multiples et extrémités)

``` r
mobilite <- mobilite %>%
  dplyr::mutate(
    LIBGEO = trimws(gsub("\\s+", " ", gsub("[\u00A0\u200B\uFEFF]", " ", LIBGEO))),
    L_DCLT = trimws(gsub("\\s+", " ", gsub("[\u00A0\u200B\uFEFF]", " ", L_DCLT)))
  )
```

## Jointure codes ZE et export rds

### Codes ZE ajoutés à la table Mobilité

``` r
mobilite_ze <- mobilite %>%
  left_join(
    zones_emploi %>%
      select(
        DCLT = CODGEO,
        ZE_travail = ZE2020,
        ZElib_travail = LIBZE2020
      ),
    by = "DCLT"
  ) %>%
  left_join(
    zones_emploi %>%
      select(
        CODGEO = CODGEO,
        ZE_domicile = ZE2020,
        ZElib_domicile = LIBZE2020
      ),
    by = "CODGEO"
  )
```

### Verif

``` r
mobilite_ze_35_NA <- mobilite_ze %>%
  filter(
    substr(DCLT, 1, 2) == "35",
    is.na(ZE_domicile)
  )


cat("Total actifs", "\n",
    "- avant jointure :", sum(mobilite$NBFLUX_C20_ACTOCC15P, na.rm = TRUE), "\n",
    "- après jointure :", sum(mobilite_ze$NBFLUX_C20_ACTOCC15P, na.rm = TRUE), "\n",
    "-- Diff. : ", sum(mobilite$NBFLUX_C20_ACTOCC15P, na.rm = TRUE)-sum(mobilite_ze$NBFLUX_C20_ACTOCC15P, na.rm = TRUE),"\n\n",
    "Actifs travaillant dans le 35 avec ZE_domicile manquante :", sum(mobilite_ze_35_NA$NBFLUX_C20_ACTOCC15P, na.rm = TRUE), "\n",
    "Nombre de communes ou secteurs concernés :", nrow(mobilite_ze_35_NA), "\n")
```

    ## Total actifs 
    ##  - avant jointure : 27494891 
    ##  - après jointure : 27494891 
    ##  -- Diff. :  0 
    ## 
    ##  Actifs travaillant dans le 35 avec ZE_domicile manquante : 0 
    ##  Nombre de communes ou secteurs concernés : 0

``` r
rm(mobilite_ze_35_NA)
```

### Export rds pour script distance

``` r
dir.create("res", showWarnings = FALSE, recursive = TRUE)
saveRDS(mobilite_ze, file = "res/mobilite-ze.rds")
```

## Agrégation des flux

Afin d’observer les Mobilité d’une zone d’emploi vers une autre, les
déplacements intra-zone (`ZE_travail == ZE_domicile`) sont exclus lors
du calcul des flux inter-ZE.

### Calcul actifs autre ze par ze de travail

``` r
mobilite_ze_ag <- mobilite_ze %>% 
  filter(
    !is.na(ZE_travail), 
    !is.na(ZE_domicile), 
    ZE_travail != ZE_domicile
  ) %>% 
  group_by(ZE_travail, ZE_domicile) %>% 
  summarise(
    flux_autre_ze = sum(NBFLUX_C20_ACTOCC15P, na.rm = TRUE),
    .groups = "drop"
  ) %>% 
  left_join(
    mobilite_ze %>%
      filter(!is.na(ZE_travail)) %>%
      distinct(ZE_travail, .keep_all = TRUE) %>%
      select(ZE_travail, ZElib_travail),
    by = "ZE_travail"
  ) %>%
  left_join(
    mobilite_ze %>%
      filter(!is.na(ZE_domicile)) %>%
      distinct(ZE_domicile, .keep_all = TRUE) %>%
      select(ZE_domicile, ZElib_domicile),
    by = "ZE_domicile"
  )
```

### Verif

``` r
mobilite_ze_NA_exclus <- mobilite_ze %>%
  filter(
    !is.na(ZE_domicile),
    !is.na(ZE_travail),
    ZE_travail != ZE_domicile
  )

cat("Actifs avec ZE travail et domicile renseignées, hors intra-ZE  :", "\n",
    "- avant agrégation :", sum(mobilite_ze_NA_exclus$NBFLUX_C20_ACTOCC15P, na.rm = TRUE), "\n",
    "- après agrégation :", sum(mobilite_ze_ag$flux_autre_ze, na.rm = TRUE), "\n",
    "-- Diff. : ", sum(mobilite_ze_NA_exclus$NBFLUX_C20_ACTOCC15P, na.rm = TRUE)-sum(mobilite_ze_ag$flux_autre_ze, na.rm = TRUE))
```

    ## Actifs avec ZE travail et domicile renseignées, hors intra-ZE  : 
    ##  - avant agrégation : 5508593 
    ##  - après agrégation : 5508593 
    ##  -- Diff. :  0

``` r
rm(mobilite_ze_NA_exclus)
```

## Sélection ZE 35 et export csv

### Filtre sur ze_35_select

``` r
mobilite_ze_ag_35 <- mobilite_ze_ag[mobilite_ze_ag$ZE_travail %in% ze_35_select,]
```

### Verif

``` r
mobilite_ze_35 <- mobilite_ze %>% 
  filter(
    ZE_travail %in% ze_35_select, 
    ZE_travail != ZE_domicile)

cat("Actifs travaillant dans une ZE 35 :", "\n",
    "- mobilite_ze :", sum(mobilite_ze_35$NBFLUX_C20_ACTOCC15P, na.rm = TRUE), "\n",
    "- mobilite_ze_ag final :", sum(mobilite_ze_ag_35$flux_autre_ze, na.rm = TRUE), "\n",
    "-- Diff. : ", sum(mobilite_ze_35$NBFLUX_C20_ACTOCC15P, na.rm = TRUE)-sum(mobilite_ze_ag_35$flux_autre_ze, na.rm = TRUE)) 
```

    ## Actifs travaillant dans une ZE 35 : 
    ##  - mobilite_ze : 94977.82 
    ##  - mobilite_ze_ag final : 94977.82 
    ##  -- Diff. :  0

``` r
rm(mobilite_ze_35)
```

### Export csv

``` r
dir.create("res", showWarnings = FALSE, recursive = TRUE)

write.csv(
  mobilite_ze_ag_35,
  file = "res/mobilite-ze-ag-35.csv",
  row.names = FALSE,
  fileEncoding = "UTF-8"
)
```
