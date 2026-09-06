# Weather Search (Juillet 2026)

Application météo à deux pages : un écran d'accueil menant à une page de
recherche de ville, affichant la météo actuelle en temps réel — avec un
thème clair/sombre qui s'adapte automatiquement selon qu'il fait jour ou
nuit dans la ville recherchée.

Démo en ligne : https://weather-search-app-beta.vercel.app/

## Documentation

- LICENSE : licence du projet

## Aperçu

![Page d'accueil](screenshots/welcome.png)
![Résultats météo - mode clair](screenshots/weather-light.png)
![Résultats météo - mode sombre](screenshots/weather-dark.png)

## Fonctionnalités

- **Recherche de ville avec autocomplétion** — suggestions de villes en
  temps réel avec debounce (évite de solliciter l'API à chaque frappe ;
  requête envoyée ~300ms après l'arrêt de la saisie).
- **Thème jour/nuit automatique** — le champ `is_day` renvoyé par l'API
  détermine si le thème de la page passe en mode clair ou sombre, reflétant
  les conditions réelles dans la ville recherchée.
- **Affichage météo** — température, vitesse et direction du vent, icône
  météo générée à partir du code météo de l'API.
- **Navigation côté client** — page d'accueil et page de recherche via
  React Router, sans rechargement complet.
- **Gestion des erreurs** — distinction entre "ville introuvable" et échec
  réseau, avec un message adapté à chaque cas.
- **Animation d'entrée** — apparition en fondu et décalage du titre et du
  bouton sur la page d'accueil.

## Stack technique

- React + Vite
- React Router
- Open-Meteo (API météo et géocodage, gratuite, sans clé)
- CSS avec variables personnalisées (thème clair/sombre)

## Lancer le projet en local

Prérequis : Node 20+.

```bash
npm install
npm run dev
```

Aucune variable d'environnement n'est nécessaire — l'application est
entièrement côté client, sans backend.

## Build

```bash
npm run build
```

## Lint

```bash
npm run lint
```
