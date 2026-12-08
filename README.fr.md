# Modèle d'agent prêt pour Supervaize

[English version](README.md) · [Supervaize Studio](https://studio.supervaize.com) · [Documentation](https://doc.supervaize.com)

Un agent qui fonctionne et respecte déjà les huit exigences de Supervaize&nbsp;: un point d'entrée unique, un formulaire de lancement simple, un case par élément avec un coût par étape, aucun secret dans le code ni dans le formulaire (paramètres de l'agent), un lancement idempotent, le travail en arrière-plan avec `job.sync` et `job.stop`, une validation humaine avant la fin, et l'isolation entre espaces Studio. Remplacez la logique de démonstration dans `agent.py` par la vôtre&nbsp;; vous ne devriez pas avoir à toucher `controller.py`.

Les jobs démarrent et s'arrêtent via **`POST /a2a`** (actions `job.start`, `job.stop`, etc.). La fiche agent est servie à **`/.well-known/agents/{slug}_agent.json`**. Le **Workbench** local sert uniquement à inspecter les jobs&nbsp;; les contrôles Démarrer/Arrêter ont été retirés dans Supervaizer&nbsp;2.0.

| Fichier | Ce que c'est |
|---|---|
| `agent.py` | **Votre logique** : `list_items()` et `process_item()` |
| `controller.py` | Contrôleur générique, sans SDK, testé |
| `supervaizer_control.py` | Branchement au SDK : nom, formulaire, paramètres, `registration` |
| `verify_agent.py` | Vérification avant branchement, n'affiche jamais de secret |
| `tests/` | `python -m pytest -q` |
| `.env.example` | Variables à renseigner |
| `requirements.txt` | Paquets installés par l'hébergeur (Render : `pip install -r requirements.txt`) |

## Démarrage

```bash
python3 -m venv .venv
source .venv/bin/activate              # Windows PowerShell : .\.venv\Scripts\Activate.ps1
pip install 'supervaizer>=2.0,<3' pytest
python -m pytest -q
supervaizer start --local              # essai sans Studio
supervaizer login                      # écrit les variables Studio dans .env
python verify_agent.py                 # indique ce qui manque
```

Puis suivez le guide «&nbsp;J'ai déjà un agent&nbsp;», à partir de l'étape 5.

**Studio&nbsp;:** Ce modèle cible **Supervaizer&nbsp;2.0**, qui exige **Studio&nbsp;1.23.0 ou plus récent**. **Supervaizer&nbsp;1.x reste pris en charge** et n'est pas déprécié dans la prochaine version de Studio — vous pouvez continuer à faire tourner des contrôleurs&nbsp;1.x jusqu'à ce que vous décidiez de migrer.

## Mise à niveau depuis Supervaizer&nbsp;1.x

Depuis le dossier de votre agent&nbsp;:

```bash
supervaizer migrate .            # aperçu des changements
supervaizer migrate --write .    # applique les renommages
```

Corrigez chaque message `REMOVED` (`AgentMethod`, `methods=`, ou `POST .../jobs`) en passant à `Agent(registration=...)` avec `@server.action` / `@server.surface`. Voir les [notes de version Supervaizer&nbsp;2.0](https://github.com/supervaize/supervaizer/blob/v2.0.0/docs/release_notes_v2_0_0.md).

## Personnaliser

1. `supervaizer_control.py` : `AGENT_NAME`, `AGENT_SLUG` (nom en minuscules avec tirets), `CATALOG` (à augmenter à chaque changement de formulaire), `introduction`, `full_description`, paramètres.
2. `controller.py` → `start_fields()` / `read_inputs()` : votre formulaire de lancement et sa vérification côté serveur.
3. `agent.py` : votre logique.

Héberger sur Render : Web Service, Python 3, commande de démarrage `SUPERVAIZER_PORT=$PORT python supervaizer_control.py`, variables de `.env` plus `SUPERVAIZER_PUBLIC_URL`, instance payante (la gratuite se met en veille).

Écrit pour **Supervaizer&nbsp;2.0** (décembre&nbsp;2026).

## Licence

[Mozilla Public License 2.0](LICENSE.md), la même licence que le SDK Supervaizer.