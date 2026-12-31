# Peut-on truquer une élection avec des chiffres ?

Code et données de la vidéo hors-série de la chaîne **[Le griot du Congo](https://www.youtube.com/@LeGriotduCongo)**.

Ce dépôt accompagne notre série sur les élections congolaises :

| | Titre | Date |
|---|---|---|
| Partie 1 | Élections au Congo 1960-1965 : le choix sous surveillance | 1er mars 2027 |
| Partie 2 | Élections au Congo-Zaïre : 40 ans à voter sans choisir | 4 mars 2027 |
| Partie 3 | Élections au Congo 2006 : Kabila contre Bemba | 8 mars 2027 |
| Partie 4 | Élections au Congo 2011 : Kabila ou Tshisekedi, qui a gagné ? | 11 mars 2027 |
| Partie 5 | Élections au Congo 2018 : la nuit des résultats | 15 mars 2027 |
| Partie 6 | Élections au Congo 2018 : Fayulu a-t-il gagné ? | 18 mars 2027 |
| Partie 7 | Élections au Congo : un accord secret Kabila-Tshisekedi ? | 22 mars 2027 |
| Partie 8 | Élections au Congo : a-t-on déjà voté librement ? La réponse | 25 mars 2027 |
| **Hors-série** | **Peut-on truquer une élection avec des chiffres ? Le test de 2018** | **3 avril 2027** |

Le hors-série prend les vrais nombres de la présidentielle congolaise de 2018, les vérifie étape par étape, et fabrique un faux fichier de résultats pour montrer ce qui le trahit.

**Le code et les données seront publiés ici à la sortie de la vidéo hors-série.**

## Ce que contiendra ce dépôt

- Un générateur de faux résultats bureau par bureau (méthode du plus fort reste), qui retombe exactement sur les totaux officiels proclamés par la CENI le 10 janvier 2019
- Deux versions du faux : une version **uniforme** (chaque bureau garde la même part des voix de Fayulu) et une version **bruitée** (la part gardée varie aléatoirement, ce qui rend le faux plus réaliste)
- Les tests de détection : signature statistique, test du dernier chiffre, confrontation avec de vrais procès-verbaux, comparaison avec les chiffres attribués à la CENCO par province
- Le résultat : même avec du bruit, une vingtaine de vrais procès-verbaux suffisent à démasquer le faux
- Les données d'entrée (fichier attribué à la CENI, chiffres attribués à la CENCO par province)
- Aucune dépendance externe (bibliothèque standard Python uniquement)

**⚠️ Les fichiers générés ne sont PAS des données réelles. Ce sont des exemples fabriqués à des fins pédagogiques.**

## Sources

- CENI, résultats proclamés le 10 janvier 2019
- Groupe d'étude sur le Congo, « Who Really Won the Congolese Elections? », 15 janvier 2019
- B. Beber et A. Scacco, « What the Numbers Say: A Digit-Based Test for Election Fraud », *Political Analysis*, 2012

## Citer ce dépôt

Si vous utilisez ce code ou ces données dans un travail de recherche, merci de citer :

```bibtex
@misc{griotducongo2027faux,
  author       = {{Le griot du Congo}},
  title        = {Peut-on truquer une élection avec des chiffres ? Générateur de faux résultats électoraux (exemple pédagogique)},
  year         = {2027},
  howpublished = {YouTube et GitHub},
  note         = {Code et données de la vidéo hors-série sur les élections congolaises de 2018},
  url          = {https://github.com/legriotducongo/faux-resultats-electoraux}
}
```

Format texte :

> Le griot du Congo, « Peut-on truquer une élection avec des chiffres ? Générateur de faux résultats électoraux (exemple pédagogique) », 2027. Disponible sur https://github.com/legriotducongo/faux-resultats-electoraux

## Licence

Ce code est publié sous licence [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Les données d'entrée proviennent de sources publiques citées ci-dessus.
