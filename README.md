# PRELIA Simulateurs

Application de simulation de crédit de PRELIA, courtier en prêts :
capacité d'emprunt, prêt immobilier avec analyse du dossier, regroupement de crédits,
prêt consommation jusqu'à 100 000 €, prêt auto, actualités du crédit, équipe et lexique bancaire.

C'est un site statique : il suffit de servir les fichiers tels quels (GitHub Pages).

## Mettre en ligne avec GitHub Pages

1. Sur GitHub, ouvrez **Settings > Pages**.
2. Dans **Build and deployment**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une ou deux minutes, le site est en ligne à l'adresse
   `https://simoesmicael.github.io/prelia-simulateurs/`.

## Modifier les données

Les données sont dans trois fichiers, modifiables directement sur GitHub (icône crayon, puis **Commit changes**).
Le site est mis à jour une à deux minutes après l'enregistrement.

| Fichier | Contenu |
| --- | --- |
| `bareme.json` | Taux du mois : `immo` (marché) et `prelia` par durée, `rac` (regroupement), `conso` (par tranche de montant), `auto`, et `maj` (mois affiché). |
| `equipe.json` | Membres de l'équipe : `n` nom, `r` rôle, `s` spécialité, `t` téléphone, `e` e-mail, `o` ordre d'affichage. Mettez `x` à `false` pour retirer la mention « Équipe d'exemple ». |
| `actualites.json` | Actualités : `date` (AAAA-MM-JJ), `cat`, `titre`, `resume`, `source`, `url`. |

Les taux s'écrivent avec un point : `3.55` pour 3,55 %.

Simulations indicatives et non contractuelles.
