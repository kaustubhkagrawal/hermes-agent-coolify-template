# Hermes Agent Coolify Template

A clean Coolify one-click service template for [Hermes Agent](https://github.com/NousResearch/hermes-agent).

This repository is intended as a staging area for a future pull request to the official Coolify templates. It contains no deployment-specific domains, resource IDs, API keys, or personal configuration.

## Files

- `templates/compose/hermes-agent.yaml` - Coolify service template compose file.
- `SECURITY.md` - basic handling notes for provider credentials.

## What It Deploys

The template runs the official `nousresearch/hermes-agent:latest` image with:

- Hermes dashboard enabled on port `9119`.
- `hermes gateway run` as the long-lived process.
- A persistent named volume at `/opt/data` for `config.yaml`, `.env`, sessions, logs, plugins, and kanban data.
- Optional in-browser TUI chat at `/chat`.
- Environment variables for OpenAI-compatible and common hosted model providers.

## Coolify Usage

In Coolify, create a new service from this compose template and set a public domain for `SERVICE_URL_HERMESAGENT_9119`.

Required after deployment:

- Set at least one provider API key as a Coolify secret.
- Set `HERMES_MODEL` and, when needed, `HERMES_INFERENCE_MODEL`.
- For OpenAI-compatible endpoints, set `HERMES_INFERENCE_PROVIDER=custom`, `HERMES_TUI_PROVIDER=custom`, `OPENAI_BASE_URL`, and `OPENAI_API_KEY`.

Optional:

- Set `HERMES_DASHBOARD_TUI=1` to expose the browser chat UI at `/chat`.
- Set `HERMES_UID` and `HERMES_GID` if your host volume permissions require a specific runtime user.

## Notes For A Coolify PR

The template belongs at:

```text
templates/compose/hermes-agent.yaml
```

In the Coolify repository, regenerate the service template JSON after adding the compose file:

```bash
php artisan generate:services
```

If dependencies are not installed, run the repository setup first so `vendor/autoload.php` exists.

## Verification Checklist

Before publishing or opening a PR:

- `docker compose -f templates/compose/hermes-agent.yaml config`
- Confirm no literal provider credentials are committed.
- Confirm no deployment-specific domains, project UUIDs, or resource IDs are committed.
- Confirm the dashboard route responds at `/api/status` after deployment.
