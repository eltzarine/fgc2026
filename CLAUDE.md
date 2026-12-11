# Consignes

## Aucune mention de Claude

Rien sur GitHub ne doit mentionner Claude :
- **Branches** : jamais de préfixe `claude/`. Nommer la branche d'après son sujet, en minuscules avec des tirets (ex. `accueil-phrase`).
- **Commits** : au nom d'eltzarine uniquement (`eltzarine <eltzarine@users.noreply.github.com>`), sans ligne « Co-Authored-By », sans lien ni mention de session, et sans le mot « Claude » dans le message.
- **Pull requests** : ni dans le titre, ni dans la description (pas de « Generated with Claude Code »).
- **Fichiers** : ni dans les commentaires, ni dans la documentation, ni dans les textes affichés.

Seule exception : le code qui appelle une API ou un nom technique qui contient ce mot (ex. `window.claude`, un nom de modèle) reste tel quel.
