# Modèle d’agent prêt pour Supervaize

[English version](README.md) · [Supervaize Studio](https://studio.supervaize.com) · [Guide du modèle](https://docs.runwaize.com/fr/docs/guides/starter-template) · [Historique des changements](CHANGELOG.md)

Un agent Supervaize qui fonctionne avec **Python 3.12 ou ultérieur** et **Supervaizer 2.0**. La démo traite un case par élément en arrière-plan, accepte les lancements idempotents, la synchronisation et l’arrêt, et se termine par une validation humaine. Chaque espace Studio voit ses propres jobs.

Les jobs démarrent et s’arrêtent via **`POST /a2a`** (actions `job.start`, `job.stop`, etc.). La fiche agent est servie à **`/.well-known/agents/{slug}_agent.json`**. Le **Workbench** local sert uniquement à inspecter les jobs ; les contrôles Démarrer/Arrêter ont été retirés dans Supervaizer&nbsp;2.0.

| Fichier | Rôle |
|---|---|
| `agent.py` | Votre logique dans `list_items()` et `process_item()` |
| `controller.py` | Formulaire de lancement, traitement, état du job et validation |
| `supervaizer_control.py` | Enregistrement auprès du SDK et gestionnaires d’actions |
| `verify_agent.py` | Vérification de la connexion à Studio sans afficher les secrets |
| `tests/` | Tests du contrôleur et du contrat du SDK |
| `.env.example` | Réglages de Studio et du déploiement |
| `requirements.txt` | Dépendances pour les hébergeurs qui installent depuis ce fichier |

## Exécuter en local

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
supervaizer start --local
```

Sous Windows PowerShell, activez l’environnement avec `.\.venv\Scripts\Activate.ps1`. Pour les essais locaux, partez d’une copie neuve du modèle ou d’un terminal sans les réglages d’autorisation de Studio. Les tests couvrent les actions et les formulaires v2. Pour appeler directement le contrôleur en cours d’exécution, utilisez son point d’accès `/a2a`.

## Connecter l’agent à Studio

1. Exécutez `supervaizer login` dans le dossier du modèle pour écrire les réglages Studio dans `.env`. Sur Studio de production (`SUPERVAIZE_API_URL=https://app.supervaize.com`), **Supervaizer&nbsp;2.0.1+** active par défaut l’autorisation par espace de travail (issuer `https://studio.supervaize.com`, JWKS par espace). Ne renseignez `SUPERVAIZER_WORKSPACE_AUTH_*` que pour outrepasser ces valeurs, ou sur un autre déploiement de Studio (voir `.env.example`). Si vous définissez vous-même `SUPERVAIZER_WORKSPACE_AUTH_ISSUER`, `_JWKS_URL` ou `_PUBLIC_KEY`, le SDK n'en dérive aucune. Définissez l'émetteur ainsi que l'URL JWKS ou la clé publique.
2. Ajoutez un `SUPERVAIZER_SERVER_ID` stable et donnez au contrôleur une URL HTTPS accessible publiquement. Suivez le [guide de connexion](https://docs.runwaize.com/fr/docs/guides/make-your-agent-supervaize-ready) pour le tunnel et l’accès à l’espace de travail.
3. Exécutez `supervaizer start --env-file .env --public-url https://votre-controleur.example.com`. Dans un autre terminal, lancez `python verify_agent.py --url https://votre-controleur.example.com`.
4. Dans Studio, ouvrez l’agent, acceptez l’accès à l’espace de travail, puis lancez un job depuis une mission.

Sur Render, utilisez un Web Service Python avec `pip install -r requirements.txt` pour la construction et `SUPERVAIZER_PORT=$PORT python supervaizer_control.py` pour le démarrage. Renseignez les variables Studio et `SUPERVAIZER_PUBLIC_URL` dans les réglages de l’hébergeur. Pour conserver les jobs après un redémarrage, configurez `DATA_DIR` sur un stockage persistant.

**Studio :** Ce modèle cible **Supervaizer&nbsp;2.0**, qui exige **Studio&nbsp;1.23.0 ou plus récent**. **Supervaizer&nbsp;1.x reste pris en charge** et n’est pas déprécié dans la prochaine version de Studio — vous pouvez continuer à faire tourner des contrôleurs&nbsp;1.x jusqu’à ce que vous décidiez de migrer.

## Mise à niveau depuis Supervaizer&nbsp;1.x

Depuis le dossier de votre agent :

```bash
supervaizer migrate .            # aperçu des changements
supervaizer migrate --write .    # applique les renommages
```

Corrigez chaque message `REMOVED` (`AgentMethod`, `methods=`, ou `POST .../jobs`) en passant à `Agent(registration=...)` avec `@server.action` / `@server.surface`. Voir le [guide de mise à niveau vers Supervaizer&nbsp;2.0](https://docs.runwaize.com/fr/docs/supervaizer-controller/upgrade-to-2-0).

## Personnaliser

1. Dans `supervaizer_control.py`, définissez `AGENT_NAME`, le `AGENT_SLUG` correspondant et la présentation de l’agent. Augmentez `CATALOG` à chaque modification d’un formulaire.
2. Dans `controller.py`, adaptez `start_fields()` et `read_inputs()` pour définir et valider le formulaire.
3. Dans `agent.py`, remplacez la logique de la démo. Renvoyez le coût réel en dollars américains depuis `process_item()`. Le contrôleur déclare ce coût sur l’étape de l’élément et additionne les étapes pour obtenir le total du job. L’étape récapitulative du case Run a un coût nul.

### Secrets par espace de travail dans les workers

La démo fonctionne sans clé de fournisseur. Pour utiliser une clé propre à chaque espace, déclarez-la dans `ParametersSetup`, activez `encrypted_job_parameters=True` dans l’enregistrement, puis lisez `request.agent_parameters` dans le gestionnaire `job.start`. Transmettez la valeur directement au traitement ou au client du fournisseur pour ce job. Gardez-la hors du formulaire, de l’état du job et des journaux.

Fournissez une clé privée RSA persistante dans `SUPERVAIZER_PRIVATE_KEY` via le gestionnaire de secrets de l’hébergeur. Réenregistrez le contrôleur après l’activation des paramètres chiffrés ou le changement de clé. Le [guide des paramètres](https://docs.runwaize.com/fr/docs/supervaizer-controller/parameters) donne la procédure complète.

Écrit pour **Supervaizer&nbsp;2.0.1** (décembre&nbsp;2026).

## Licence

[Mozilla Public License 2.0](LICENSE.md), la même licence que le SDK Supervaizer.