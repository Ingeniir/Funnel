# Funnel

Funnel est un serveur MCP écrit en Rust qui permettra à une IA en ligne de retrouver un projet par son nom et d’en lire les fichiers.

## Limites

Dans sa première version, Funnel fonctionnera en lecture seule et refusera de lire tout fichier situé en dehors de `$HOME/Programming/projects`, même si un lien symbolique y mène.
