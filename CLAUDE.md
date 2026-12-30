# TopTroc (dépôt `montroc`)

Échange d'objets sans prix ni monnaie. Le produit s'appelle TopTroc, sur **toptroc.com**. `toptroc.fr` appartient à quelqu'un d'autre. Documentation : `docs/README.md`.

## Git : lire `docs/05-git-et-branches.md` avant de créer une branche

- Partir de `preprod`, jamais de `prod`, et ouvrir la PR vers `preprod`.
- Nom de la branche : `python3 scripts/version.py branche feature mon-sujet` le donne (types : `feature`, `fix`, `docs`, `chore`, `db`, `mobile`). Une branche `claude/…` est refusée par le contrôle.
- Ajouter une ligne dans `changelog.d/<sujet>.md`. Ne pas toucher à `CHANGELOG.md`, ni à `VERSION` dans `web/site.js`, ni aux étiquettes Git.
- Remplir le modèle de PR. Pas de fusion sans « GO MERGE » de Ben. Les livraisons `preprod → prod` sont décidées par lui.

## Avant d'envoyer

| Partie touchée | Commande |
|---|---|
| Moteur ou API | `make tests` et `make lint` (d'abord `make installer` et `make base`) |
| Site | `npm ci`, `npm test`, `npm run build` |
| App mobile | `cd mobile && npm ci && npx tsc --noEmit` |

## Règles à ne pas casser

- **Base** : tout changement de `models.py` a sa migration Alembic (`make migration m="…"`).
- **Langues** : le français est la source. Tout texte ajouté au site a ses versions `en` et `es` dans `web/i18n/messages.json`. `web/english/` et `web/espanol/` sont générés : ne pas les modifier.
- **Annonces des membres** : jamais traduites ni réécrites.
- **Pré-production** : c'est une copie de la vraie base. Ne pas y activer les SMS ni changer la redirection des e-mails.

## Documentation

Toute PR qui change le fonctionnement met à jour `docs/`.
