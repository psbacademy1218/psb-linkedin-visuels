# Relais Instagram et Facebook PSB Partners

Une tâche cloud passe chaque jour à 07 h 00 et à 19 h 00 (heure de Zurich). Elle lit `calendrier.json` et regarde ce qui est déjà programmé dans Buffer sur les deux canaux. Elle programme ensuite les posts à venir qui manquent, dans l'ordre des dates. Le plan gratuit de Buffer accepte au plus 10 posts programmés par canal, donc chaque post publié libère une place pour le suivant.

- Canal Facebook (page PSB Partners) : `6ae1e7e72f1f5ed648fb3a94`
- Canal Instagram (@psb_partners) : `6ae1e6f52f1f5ed648fb2f76`
- Suivi : `programmes.json` (id Buffer, date, statut de chaque post et canal)

Règles :

- Un post dont la date est passée n'est jamais programmé. La tâche le signale.
- Pour décaler un post, changez `date`, `heure_zurich` et `due_at` dans `calendrier.json`.
- Pour une nouvelle campagne, ajoutez les posts à `calendrier.json`, avec les mêmes champs et des images publiques dans ce dépôt.
- Veto : un post supprimé dans Buffer avant sa date n'est jamais recréé. La tâche le note « supprimé (veto) » dans `programmes.json`. Pour bloquer un post à l'avance, ajoutez `"veto": true` à ce post dans `calendrier.json`.
- Les vidéos ne passent pas par ce relais tant que leurs montages ne sont pas déposés dans ce dépôt.

Changement du 15.12.2026 : le post 16 passe du 08.12 au 16.12 à 18 h 30, et le post 18 du 12.12 au 17.12 à 18 h 30. Ces posts n'avaient pas été programmés à cause de la limite du plan gratuit.
