# Organiser un déménagement de bibliothèque dans Obsidian sans perdre les séries

Une série de douze tomes part dans deux cartons. À l’arrivée, vous retrouvez les deux cartons, mais le tome 7 manque. Comment repérer le problème avant de fermer les cartons ?

Décompressez [Obsidian LifeOS en français](https://github.com/quanru/obsidian-example-lifeos/releases/download/1.21.0/LifeOS_FR.zip) dans un dossier séparé. Ouvrez `LifeOS Blank Vault` comme coffre. Les titres et les numéros de cet exercice sont fictifs.

## Noter les volumes, pas seulement le nombre de livres

Créez `1. Projets/Transport des livres.md` et copiez ce bordereau.

```markdown
# Transport des livres
Série Les Îles, tomes attendus de 1 à 12.
| Carton | Tomes relevés sur les couvertures |
| --- | --- |
| C1 | 1, 2, 3, 4, 5, 6 |
| C2 | 6, 8, 9, 10, 11, 12 |

- [ ] Vérifier les deux exemplaires marqués 6
- [ ] Retrouver le tome manquant avant de fermer C2
```

Chaque carton contient six livres. Le total de douze est juste, mais la liste ne contient que onze numéros différents. Le 6 apparaît deux fois. On ignore encore si le second 6 est une erreur de saisie ou un véritable doublon.

## Consulter le registre des prêts

Placez cette fiche dans `2. Domaines/Bibliothèque familiale.md`.

```markdown
# Bibliothèque familiale
Les Îles, tome 7, prêté au club de lecture le 3 mars.
Retour à confirmer. Voir [[Transport des livres]] avant le départ.
```

Dans le **Journal quotidien**, notez « Tome 7 repéré dans le registre des prêts, retour non confirmé ». Ne cochez la seconde tâche qu’une fois le volume retrouvé.

## À la réception

Relevez les numéros sans regarder le bordereau, puis comparez les deux listes. Si le tome 7 est encore au club, indiquez-le séparément. Un carton peut être conforme à son bordereau alors que la série reste incomplète.

---

[Obsidian LifeOS](https://github.com/quanru/obsidian-example-lifeos/releases/tag/1.21.0) · [LifeOS Blank Vault](LifeOS%20Blank%20Vault/) · [LifeOS Vault](LifeOS%20Vault/)
