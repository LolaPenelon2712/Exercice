# Arbre des relations entre les philoi et les rois séleucides

Arbre établi à partir de la prosopographie fournie. Chaque encadré réunit un roi (ou deux rois successifs) et les philoi et personnages de cour qui lui sont liés dans le corpus ; les flèches en pointillés indiquent des relations qui traversent plusieurs règnes ou des rapports d'auteur à personnage.

```mermaid
flowchart TD
  classDef roi fill:#f5d76e,stroke:#7d6608,stroke-width:2px
  classDef philos fill:#aed6f1,stroke:#1a5276
  classDef autre fill:#d5d8dc,stroke:#566573
  classDef ministre fill:#f1948a,stroke:#922b21
  classDef source fill:#e8daef,stroke:#6c3483

  subgraph C1["Séleucos Ier Nikator, r. 312-281 av. J.-C."]
    SK1["Séleucos Ier"]:::roi
    MEG["Mégasthène<br>historien"]:::philos
    ERS["Érasistrate de Céos<br>médecin"]:::philos
    PAT["Patrocle<br>général et géographe"]:::autre
    DEM["Démodamas de Milet<br>général et historien"]:::autre
    BRY["Bryaxis<br>sculpteur"]:::autre
    EUT["Eutychidès de Sicyone<br>sculpteur, élève de Lysippe"]:::autre
    SK1 -->|"envoie en ambassade auprès de Chandragupta"| MEG
    SK1 -->|"médecin du roi"| ERS
    SK1 -->|"responsabilités militaires dans les provinces"| PAT
    SK1 -->|"service des premiers Séleucides"| DEM
    SK1 -->|"commande des statues, dont une du roi"| BRY
    SK1 -->|"statue de Tyché pour Antioche"| EUT
  end

  subgraph C2["Antiochos Ier Sôter, r. 281-261 av. J.-C."]
    AK1["Antiochos Ier"]:::roi
    DIM["Déimachos de Platées<br>historien"]:::philos
    MNR["Ménécratès, fils de Timarchos<br>médecin, nom incertain"]:::philos
    BER["Bérose de Babylone<br>prêtre chaldéen, astronome, historien"]:::philos
    SIM["Simonide de Magnésie<br>poète"]:::philos
    SOP["Sopatros, nom incertain<br>artiste favori"]:::autre
    AK1 -->|"ambassadeur à Pataliputra, cour maurya"| DIM
    AK1 -->|"guérit le roi blessé contre les Galates, OGIS 220"| MNR
    AK1 -->|"dédicace de son œuvre au roi"| BER
    AK1 -->|"poème commémorant la victoire sur les Galates"| SIM
    AK1 -->|"favori, classé parmi les parasites"| SOP
  end

  subgraph C3["Antiochos III le Grand, r. 223-187 av. J.-C."]
    AK3["Antiochos III"]:::roi
    HER["Hermias<br>haut ministre carien"]:::ministre
    APO["Apollophanes de Séleucie<br>médecin"]:::philos
    EUP["Euphorion de Chalcis<br>poète"]:::philos
    HEG["Hégésianax, fils de Diogénès, d'Antioche<br>historien, grammairien"]:::philos
    MYN["« Meningotiennes », fils de Callanchès, de Cymé<br>historien, nom incertain"]:::philos
    AK3 -->|"principal conseiller, puis éliminé en 220"| HER
    AK3 -->|"médecin du roi, ami très intime"| APO
    AK3 -->|"directeur de la Bibliothèque d'Antioche"| EUP
    AK3 -->|"philos, ambassades à Rome en 196 et 193"| HEG
    AK3 -->|"en grande faveur auprès du roi"| MYN
    APO -.->|"mise en garde contre lui, plan d'élimination"| HER
  end

  subgraph C4["Séleucos IV, r. 187-175, et Antiochos IV, r. 175-164 av. J.-C."]
    SK4["Séleucos IV"]:::roi
    AK4["Antiochos IV"]:::roi
    HEL["Héliodoros, fils d'Aischylos, d'Antioche<br>préposé aux affaires"]:::philos
    PHI["Philonidès de Laodicée-sur-Mer<br>mathématicien épicurien"]:::philos
    ART["Artémon<br>peintre"]:::autre
    KLE["Clésicule<br>peintre"]:::autre
    SK4 -->|"syntrophos du roi, élevé à la cour"| HEL
    AK4 -->|"en faveur à la cour"| PHI
    AK4 -->|"travail valorisé à la procession de Daphné, vers 167"| ART
    AK4 -->|"travail valorisé à la procession de Daphné, vers 167"| KLE
    ART -.-|"liés à la reine Stratonice"| KLE
  end

  subgraph C5["Antiochos VII Sidétès, r. 138-129, et Antiochos IX Cyzicène, r. 114/113-95 av. J.-C."]
    AK7["Antiochos VII"]:::roi
    AK9["Antiochos IX"]:::roi
    CRA["Cratère d'Antioche<br>archiatre et chambellan"]:::philos
    AK7 -->|"Premier Ami du roi, contrôle de l'accès"| CRA
    CRA -->|"trophée et précepteur du futur roi"| AK9
  end

  subgraph C6["Démétrios Ier, r. 162-150, et Alexandre Balas, r. 150-145 av. J.-C."]
    DM1["Démétrios Ier"]:::roi
    BAL["Alexandre Balas"]:::roi
    DSE["Diogène de Séleucie du Tigre<br>philosophe stoïcien"]:::philos
    BAL -->|"philosophe en faveur à sa cour"| DSE
  end

  subgraph C7["Cour séleucide tardive, IIe-Ier s. av. J.-C."]
    DIB["Diogène de Babylone<br>philosophe stoïcien, 240-150"]:::philos
    CLB["Cléombrote de Céos<br>médecin de la cour"]:::philos
    POS["Poséidonios d'Apamée<br>philosophe stoïcien, savant"]:::philos
  end

  ARI["Aristodemos<br>auteur de Mémoires plaisants ?"]:::source
  ARI -.->|"classe parmi les parasites d'Antiochos Ier"| SOP

  ERS -.->|"soigne le mal d'amour d'Antiochos Ier"| AK1
  DEM -.->|"ambassade en Bactriane vers 263, avec Antiochos Ier"| AK1
  PAT -.->|"service des premiers Séleucides"| AK1
  APO -.->|"médecin d'Antiochos IV, persuade le roi d'épargner Séleucie"| AK4
  PHI -.->|"reste en faveur sous Démétrios Ier"| DM1
  SK4 -.- AK4
  DM1 -.- BAL
  AK7 -.- AK9
```

## Légende

- Orangé : rois séleucides.
- Bleu : philoi du corpus (médecins, poètes, historiens, philosophes, savants).
- Gris : autres personnages de cour (artistes, généraux, géographes).
- Rouge : ministre hors du corps des philoi (Hermias).
- Violet : auteur-source du corpus (Aristodemos).
- Flèches pleines : relation au sein d'un même règne. Flèches en pointillés : relation s'étendant sur plusieurs règnes, ou rapport d'auteur à personnage.

## Notes de lecture

La prosopographie fournie est le résultat d'une OCRisation imparfaite ; les noms suivants ont été rétablis d'après l'état des connaissances standard, avec prudence :

- « Délimaque de Poésie » → Déimachos de Platées, envoyé en ambassade à Pataliputra auprès d'Amitrochate (Bindusara), fils de Chandragupta.
- « Osmodemos de Milot » → Démodamas de Milet.
- « Enseuliste de Céos » → Érasistrate de Céos.
- « Euphérion, Chabridion d'Eulide » → Euphorion, fils de Polymnestos, Chalcidien d'Eubée.
- « Hégésianes » → Hégésianax ; le roi concerné est vraisemblablement Antiochos III (ambassades de 196 et 193 av. J.-C.), et non « Antochos XI ».
- « Bérone de Babylone » → Bérose de Babylone.
- « Bryssis » → Bryaxis.
- « Eutychiète de Sicien » → Eutychidès de Sicyone.
- « Poseidonios d'Apame » → Poséidonios d'Apamée.
- Deux fiches « Sénistrates / Sustratos » semblent désigner un seul personnage, artiste favori d'Antiochos Ier ; le nom usuel est Sopatros, d'où l'étiquette « nom incertain ».
- « Mémoitines, fils de Timaléle » et « Meningotiennes, fils de Callanches » : noms non identifiables avec certitude, laissés entre guillemets avec la mention « nom incertain ».
- La fiche « Lycien d'Alexandrie » est vide dans le document : elle n'a donc pas été intégrée à l'arbre.
- Le document qualifie Diogène de Babylone d'« épicurien » ; la tradition le donne généralement pour stoïcien. L'ambassade à Rome est datée à 155 av. J.-C. dans la tradition, contre « 150 » dans le document.

## Points à vérifier

- L'attribution exacte des peintres Artémon et Clésicule à une reine Stratonice précise (Antiochos Ier ou milieu d'Antiochos IV) mérite une vérification dans Pline, HN, XXXIV, 139-140.
- La datation de Cléombrote de Céos (« 1er siècle av. J.-C., voire début du Ier siècle » selon la fiche) reste flottante ; il est classé dans la cour tardive par commodité.
- Pour Simonide de Magnésie, la fiche hésite entre Antiochos III et Antiochos Ier ; l'arbre retient Antiochos Ier, commémorateur de la victoire sur les Galates, comme l'indique la fiche elle-même.