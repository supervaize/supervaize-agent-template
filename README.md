# Supervaize-ready agent template

[Version française](README.fr.md) · [Supervaize Studio](https://studio.supervaize.com) · [Starter guide](https://docs.runwaize.com/docs/guides/starter-template) · [Changelog](CHANGELOG.md)

A working Supervaize agent for **Python 3.12+** and **Supervaizer 2.0**. The demo processes one case per item in the background, supports idempotent starts, sync and stop, and ends with human review. Each Studio workspace sees its own jobs.

Jobs start and stop through **`POST /a2a`** (action `job.start`, `job.stop`, and related actions). The agent card is served at **`/.well-known/agents/{slug}_agent.json`**. Use the local **Workbench** to inspect jobs only — Start/Stop controls were removed in Supervaizer 2.0.

| File | Role |
|---|---|
| `agent.py` | Your logic in `list_items()` and `process_item()` |
| `controller.py` | Start form, worker, job state and review |
| `supervaizer_control.py` | SDK registration and action handlers |
| `verify_agent.py` | Studio connection checks that keep secret values out of their output |
| `tests/` | Controller behavior and SDK contract checks |
| `.env.example` | Studio and deployment settings |
| `requirements.txt` | Dependencies for hosts that install from a requirements file |

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
supervaizer start --local
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. Start in a fresh checkout or shell without Studio workspace authorization settings for local testing. The tests exercise the v2 actions and forms. To call the running controller directly, use its `/a2a` endpoint.

## Connect to Studio

1. Run `supervaizer login` in the template folder to write the Studio settings to `.env`. On production Studio (`SUPERVAIZE_API_URL=https://app.supervaize.com`), **Supervaizer 2.0.1+** enables workspace authorization by default (issuer `https://studio.supervaize.com`, JWKS per workspace). Set `SUPERVAIZER_WORKSPACE_AUTH_*` only to override those defaults, or on another Studio deployment (see `.env.example`). If you set `SUPERVAIZER_WORKSPACE_AUTH_ISSUER`, `_JWKS_URL` or `_PUBLIC_KEY` yourself, the SDK derives none of them. Set the issuer and either the JWKS URL or the public key.
2. Add a stable `SUPERVAIZER_SERVER_ID` and give the controller a publicly reachable HTTPS URL. Use the [connection guide](https://docs.runwaize.com/docs/guides/make-your-agent-supervaize-ready) for tunnel and workspace access setup.
3. Run `supervaizer start --env-file .env --public-url https://your-controller.example.com`. In another terminal, run `python verify_agent.py --url https://your-controller.example.com`.
4. In Studio, open the agent, accept workspace access, and start a job from a mission.

On Render, use a Python Web Service with build command `pip install -r requirements.txt` and start command `SUPERVAIZER_PORT=$PORT python supervaizer_control.py`. Set the Studio variables and `SUPERVAIZER_PUBLIC_URL` in the host settings. Point `DATA_DIR` to persistent storage if jobs must survive restarts.

**Studio:** This template targets **Supervaizer 2.0**, which needs **Studio 1.23.0 or later**. **Supervaizer 1.x remains supported** and is not deprecated in the next Studio release — you can keep running 1.x controllers until you choose to migrate.

## Upgrading from Supervaizer 1.x

From your agent project directory:

```bash
supervaizer migrate .            # dry-run diff
supervaizer migrate --write .    # apply renames
```

Fix any `REMOVED` hits (`AgentMethod`, `methods=`, or `POST .../jobs`) by moving to `Agent(registration=...)` with `@server.action` / `@server.surface`. See the [upgrade to Supervaizer 2.0 guide](https://docs.runwaize.com/docs/supervaizer-controller/upgrade-to-2-0).

## Customize

1. In `supervaizer_control.py`, set `AGENT_NAME`, its matching `AGENT_SLUG`, and the agent presentation. Bump `CATALOG` when a form changes.
2. In `controller.py`, update `start_fields()` and `read_inputs()` to define and validate the form.
3. In `agent.py`, replace the demo logic. Return the actual USD cost from `process_item()`. The controller records that charge on the item step and sums the steps for the job total. The Run summary step costs zero.

### Workspace secrets in job workers

The demo runs without a provider key. To use a workspace's own key, declare it in `ParametersSetup`, enable `encrypted_job_parameters=True` in the registration, and read `request.agent_parameters` in the `job.start` handler. Pass the value directly to the worker or provider client for that job. Keep it out of form input, job state, and logs.

Supply a persistent RSA private key as `SUPERVAIZER_PRIVATE_KEY` through your host's secret manager. Re-register the controller after enabling encrypted parameters or changing the key. The [Agent parameters guide](https://docs.runwaize.com/docs/supervaizer-controller/parameters) shows the complete flow.

Built against **Supervaizer 2.0.1** (December 2026).

## License

[Mozilla Public License 2.0](LICENSE.md), the same license as the Supervaizer SDK.