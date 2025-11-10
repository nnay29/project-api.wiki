<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">📚 Documentation Wiki du Projet (v1.0.0)</h1><p>Bienvenue sur la documentation de l'API de gestion de projets. Cette API RESTful est construite avec FastAPI et gère le cycle de vie des projets (CRUD).</p><p>Le projet utilise le modèle <strong>Git Flow</strong>, renforcé par un pipeline d'intégration continue (CI) et une revue de code automatisée par IA.</p><h2>I. Démarrage et Installation Rapide</h2><p>Ce guide vous aidera à configurer et à lancer l'application localement.</p><h3>1. Prérequis</h3><ul><li><p><strong>Python 3.11+</strong></p></li><li><p><strong>Git</strong></p></li></ul><h3>2. Clonage du Dépôt</h3><p>Clonez le projet et accédez au répertoire :</p><pre><code>git clone https://github.com/nnay29/project-api.git
cd project-api
</code></pre><h3>3. Environnement et Dépendances</h3><p>Il est fortement recommandé d'utiliser un environnement virtuel.</p><pre><code># Crée et active l'environnement virtuel (selon votre OS)
python -m venv venv
source venv/bin/activate  # Sous Linux/macOS
# ou .\venv\Scripts\activate.ps1 # Sous Windows PowerShell

# Installe les dépendances
pip install -r requirements.txt
</code></pre><h3>4. Lancement du Serveur</h3><p>Lancez l'API en mode développement avec Uvicorn.</p><pre><code>uvicorn main:app --reload
</code></pre><p>L'API est maintenant disponible à l'adresse : <code>http://127.0.0.1:8000</code>.</p><h2>II. Modèle de Données (Project)</h2><p>L'API manipule des objets <code>Project</code> (Projets).</p>
Champ | Type | Description
-- | -- | --
id | int | ID unique du projet.
title | str | Titre du projet.
course | str | Nom du cours associé (ex: B3 Informatique).
members | list[str] | Liste des noms des membres de l'équipe.
status | str | Statut du projet (ex: Terminé, En Cours, Abandonné).

<h3>B. Création de Données (POST)</h3><ul><li><p><strong>Route :</strong> <code>POST /projects</code></p></li><li><p><strong>Description :</strong> Crée un nouveau projet.</p></li><li><p><strong>Corps de la Requête (JSON) :</strong></p></li></ul><pre><code>{
"studentName": "string",
  "course": "string",
  "githubUrl": "string"
}
</code></pre><ul><li><p><strong>Exemple de Réponse (201 Created) :</strong> Retourne l'objet créé avec son nouvel <code>id</code>.</p></li></ul><h3>C. Mise à Jour de Données (PUT)</h3><ul><li><p><strong>Route :</strong> <code>PUT /projects/{project_id}</code></p></li><li><p><strong>Description :</strong> Met à jour tous les champs d'un projet existant par son ID.</p></li><li><p><strong>Corps de la Requête (JSON) :</strong> Doit contenir tous les champs requis.</p></li></ul><h3>D. Suppression de Données (DELETE)</h3><ul><li><p><strong>Route :</strong> <code>DELETE /projects/{project_id}</code></p></li><li><p><strong>Description :</strong> Supprime un projet par son ID.</p></li><li><p><strong>Exemple de Réponse (204 No Content) :</strong> Réponse vide après suppression.</p></li></ul><h2>IV. Qualité du Code et Automatisation (Phase 3)</h2><p>Le projet utilise un pipeline de développement sécurisé et automatisé.</p><h3>1. Contrôle de Qualité Local (Pre-commit Hooks)</h3><p>Les développeurs utilisent les hooks <code>pre-commit</code> suivants, qui s'exécutent localement :</p><ul><li><p><strong>Black :</strong> Formatage de code.</p></li><li><p><strong>Flake8 :</strong> Vérification de style (PEP8).</p></li></ul><h3>2. Intégration Continue (CI - GitHub Actions)</h3><p>Un workflow <strong><code>ci.yml</code></strong> s'exécute automatiquement sur chaque Pull Request vers la branche <code>develop</code>.</p><ul><li><p><strong>Setup Python :</strong> Configure l'environnement Python.</p></li><li><p><strong>Linting &amp; Formatage :</strong> Relance Black et Flake8.</p></li><li><p><strong>Type Check (MyPy) :</strong> Vérifie la cohérence des types de données.</p></li></ul><h3>3. Revue de Code par IA et Notification</h3><p>Un workflow <strong><code>llm-review.yml</code></strong> est actif sur chaque PR :</p><ul><li><p><strong>Modèle :</strong> L'IA <strong>DeepSeek</strong> (via OpenRouter) est utilisée pour analyser le code.</p></li><li><p><strong>Revue :</strong> L'IA poste un <strong>commentaire</strong> directement sur la PR avec des suggestions.</p></li><li><p><strong>Notification :</strong> Un <strong>email de notification</strong> est envoyé à l'équipe après chaque revue.</p></li></ul><h2>V. Versioning et Maintenance</h2><p>Le projet suit le modèle <strong>Git Flow</strong>. Les versions finales sont marquées par des <strong>Tags</strong> (ex: <code>v1.0.0</code>) et publiées en tant que <strong>GitHub Releases</strong>.</p><!--EndFragment-->
</body>
</html>