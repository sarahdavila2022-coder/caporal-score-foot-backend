# Backend CAPORAL SCORE FOOT

Serveur qui relie l'application à API-Football, fournit les données aux écrans
et envoie les alertes de buts aux téléphones qui suivent une équipe.

## Installation

```bash
cd backend
cp .env.example .env     # puis renseignez API_FOOTBALL_KEY
npm install
npm run dev              # démarre sur http://localhost:3000
```

## Routes

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/fixtures?date=AAAA-MM-JJ` | Programme d'une journée, tous championnats |
| GET | `/fixtures/:id` | Score, événements et compositions d'un match |
| GET | `/leagues` | Championnats en cours |
| GET | `/standings/:leagueId` | Classement |
| POST | `/devices` | Enregistre un téléphone et ses équipes favorites |
| GET | `/health` | Vérification que le serveur tourne |

## Alertes de buts

Toutes les `LIVE_POLL_SECONDS` secondes, le serveur interroge `/fixtures?live=all`.
Quand le score d'un match change, il envoie une notification à chaque appareil
qui suit l'une des deux équipes. Au premier passage sur un match, le score est
seulement mémorisé pour éviter les fausses alertes.

## Points d'attention

- **Quota** : chaque interrogation consomme des requêtes de votre forfait API-Football.
  Vérifiez le nombre inclus dans votre forfait avant de choisir l'intervalle.
- **Stockage** : les appareils sont enregistrés dans `data/devices.json`. Sur un hébergement
  sans disque persistant, passez à une base de données (Supabase par exemple).
- **Hébergement** : le serveur doit tourner en permanence pour que les alertes partent.
  Render, Railway ou Fly.io conviennent pour un premier essai.
- **Vérification des formats** : les formats de réponse ont été écrits d'après la documentation
  d'API-Football ; comparez-les à une vraie réponse lors du premier test.
