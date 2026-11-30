# Cap Prépa

Planning pour classe prépa : tâches priorisées, calendrier, colles et DS, assistant IA.
Un seul fichier (`index.html`), sans serveur ni compte Claude.

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt GitHub (public ou privé) et ajoute `index.html` à la racine.
2. Dépôt > Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Après une minute, l'app est sur `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.

## Activer l'assistant IA

Onglet Assistant > « Réglages de l'IA » > choisis un fournisseur et colle ta clé.

- **Google Gemini (gratuit)** : clé sur https://aistudio.google.com/apikey. Palier gratuit suffisant pour cet usage.
- **Claude (clé API)** : console.anthropic.com, payant à l'usage, séparé de l'abonnement Claude.
- **OpenAI ou compatible** : change l'adresse de l'API pour Groq, OpenRouter, etc.

La clé est stockée dans le navigateur (localStorage), jamais dans le code : ne la mets pas dans le dépôt.
Les noms de modèles par défaut peuvent évoluer ; si un fournisseur renvoie une erreur de modèle, remplace-le dans le champ « Modèle ».

## Données

Tout est enregistré dans le navigateur de l'appareil utilisé. Pour changer d'appareil ou sauvegarder :
« Exporter mes données » puis « Importer une sauvegarde » (même panneau de réglages).
