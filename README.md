# Vérifier un secteur commercial par code postal

Une commune peut relever de plusieurs codes postaux. Avant de proposer une zone ou de la transférer, vérifiez quelles populations vous pouvez attribuer à un seul secteur et lesquelles restent à préciser.

## Télécharger un classeur Excel (.xlsx)

Chaque classeur contient les données nécessaires et un exemple à Metz. Un seul fichier suffit. Ouvrez-le dans un tableur, enregistrez une copie et travaillez localement. Les calculs et les décisions d’affectation sont manuels.

- [Consulter les correspondances entre communes et codes postaux](https://github.com/asmisha/secteurs-postaux-fr/releases/download/v1.0.0/codes-postaux-metropole-2027.xlsx) · Retrouvez les communes d’un code et les autres codes associés à chacune.
- [Préparer une proposition pour un candidat](https://github.com/asmisha/secteurs-postaux-fr/releases/download/v1.0.0/zone-candidat-2027.xlsx) · Comparez la zone envisagée aux secteurs existants et relevez les points à clarifier avant transmission.
- [Réaffecter un secteur entre commerciaux](https://github.com/asmisha/secteurs-postaux-fr/releases/download/v1.0.0/repartition-commerciaux-2027.xlsx) · Si vos priorités changent ou si un commercial reprend un portefeuille, comparez les affectations avant et après le transfert, à périmètre constant.

## Exemple : à qui attribuer Metz ?

Dans cet exemple fictif, le secteur A couvre les codes 57000, 57050 et 57070. Le projet transfère le 57070 au secteur B. Les trois codes desservent au total dix communes. Seule Metz est liée aux trois codes. Ses 122 495 habitants comptent une seule fois dans le total initial. Le transfert laisse leur répartition en suspens.

| Ligne du registre | Population municipale | Avant | Projet |
|---|---:|---|---|
| 57000 · aucune commune à code unique | 0 | A | A |
| 57050 · quatre communes à code unique | 12 672 | A | A |
| 57070 · cinq communes à code unique | 5 575 | A | B |
| M57463 · Metz | 122 495 | A | Attente |

Le total reste de 140 742 habitants. Le projet en attribue 12 672 à A et 5 575 à B. Avant de répartir les 122 495 restants, vérifiez les limites retenues par le réseau. Les codes postaux seuls ne permettent pas de répartir la population communale entre les deux secteurs.

## Périmètre et sources

France métropolitaine, 34 746 communes et 6 051 codes postaux. La jointure par code commune de l’Insee donne 35 211 couples commune–code postal. Le registre regroupe les communes à code unique par code postal et réserve une ligne distincte à chaque commune desservie par plusieurs codes. Les correspondances ne définissent ni les limites de distribution du courrier ni celles d’un contrat.

- Source : Insee, [Populations de référence](https://www.data.gouv.fr/datasets/populations-de-reference) · [Publication du 17 décembre 2026](https://www.insee.fr/fr/statistiques/9180920), fichier mis à jour le 18 décembre 2026. Population municipale au 1er janvier 2025, limites communales au 1er janvier 2026, en vigueur à partir du 1er janvier 2027.
- Source : data.gouv.fr, [Découpage administratif](https://www.data.gouv.fr/datasets/decoupage-administratif-1) · `@etalab/decoupage-administratif` 6.1.0 du 23 novembre 2026. Communes actuelles du Code officiel géographique de l’Insee et correspondances postales issues de La Poste.

Données consultées le 29 décembre 2026 et réutilisées sous [Licence Ouverte 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0). Textes et modèles originaux : [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr), dans la limite des droits détenus par l’auteur. Attribution : asmisha, *Vérifier un secteur commercial par code postal*, version 1.0. Préparation avec l’aide de l’intelligence artificielle. Travail indépendant.

## Signaler une erreur

[Ouvrir un signalement public](https://github.com/asmisha/secteurs-postaux-fr/issues) en précisant le fichier, l’onglet et une situation fictive. Gardez vos documents de travail, coordonnées, listes de clients et informations contractuelles confidentiels.
