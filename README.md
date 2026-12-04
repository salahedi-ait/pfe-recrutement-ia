# AI-Powered Recruitment and Job Matching Platform

Projet de fin d'études — Bachelor 3 Développeur Data & IA, ECE Lyon (RNCP 37827, Bloc 1, épreuve E1).
Auteur : Salah Eddine AIT ELBARAKA

Plateforme qui collecte des offres d'emploi et des profils (données publiques ou anonymisées),
extrait les compétences et calcule un score de correspondance offre ↔ profil.

## Arborescence

| Dossier | Contenu | Critères E1 |
|---|---|---|
| `extraction/` | Script d'extraction des 5 sources (API REST, fichier, scraping, base de données, big data) | C1.4 → C1.7, C2 |
| `aggregation/` | Agrégation, nettoyage, normalisation en un jeu final | C3 |
| `database/` | MCD/MLD (Merise), MPD SQL, script d'import, RGPD | C4 |
| `api/` | API REST FastAPI protégée par JWT, doc OpenAPI | C5 |
| `docs/` | Rapport E1 et documentation technique | tous |

## Installation

_À compléter : prérequis, `pip install -r requirements.txt`, création de la base, lancement de l'API._

Les secrets se configurent dans un fichier `.env` (modèle : `.env.example`). Aucune clé n'est écrite dans ce dépôt.
