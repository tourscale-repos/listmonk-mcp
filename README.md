# Listmonk MCP

Read + write Model Context Protocol server for the TourScale Listmonk instance at [listmonk.tourscale.com](https://listmonk.tourscale.com). Lets agents query lists/subscribers/campaigns/templates and send emails (transactional or campaign-based).

## What it exposes

**Read:**
- `health` — connectivity + auth probe
- `list_lists`, `get_list`
- `list_subscribers(list_id, query, page)`, `get_subscriber`, `find_subscriber_by_email`
- `list_templates`, `get_template`
- `list_campaigns(status)`, `get_campaign`
- `dashboard_stats`

**Write:**
- `add_subscriber(email, name, list_ids, attribs_json)` — single create
- `update_subscriber(id, payload_json)`
- `add_subscribers_to_lists(subscriber_ids, list_ids, action)` — bulk attach/remove/unsubscribe
- `create_campaign(name, subject, list_ids, body, template_id, ...)`
- `start_campaign(id)` / `cancel_campaign(id)`
- `tx_send(subscriber_email, template_id, data_json)` — transactional one-off

## How auth works

`Authorization: token <user>:<token>` — Listmonk's API user scheme. The `claude-api` user is type=api, with the token stored **plaintext** in `users.password` (Listmonk v6 quirk: API user tokens are NOT bcrypt-hashed despite the column name; bcrypt-hashed values fail auth even at the correct format).

To rotate: pick a new random token, run `UPDATE users SET password='<new_token>' WHERE username='claude-api'` against `ts-listmonk-db`, restart `ts-listmonk` (so user cache flushes), update `LISTMONK_API_TOKEN` in master env + container `.env`, recreate `ts-listmonk-mcp`.

## Deployment

Deploys from GitHub: the server builds from its checkout of `main`, per the
[deployment policy](https://github.com/tourscale-repos/tourscale-engineering-policies/blob/main/deployment.md).
Never copy code to the server or build images on your machine.

The checkout is `/opt/tourscale/listmonk-mcp` (cloned 10 Dec 2026 with the read-only deploy key
`/root/.ssh/id_ed25519_listmonk-mcp`, remote `git@github.com-listmonk-mcp:tourscale-repos/listmonk-mcp.git`).
Its `.env` is untracked and stays in place. The compose service uses a prebuilt image
(`ts-listmonk-mcp:latest`, no `build:` entry), so a deploy pulls, builds the image from the
checkout, then recreates only this service in the shared `tourscale` project:

```sh
ssh -t hetzner 'sudo -i sh -c "git -C /opt/tourscale/listmonk-mcp pull --ff-only && docker build --pull -t ts-listmonk-mcp:latest /opt/tourscale/listmonk-mcp && cd /opt/tourscale && docker compose -p tourscale -f docker-compose.services.yml up -d --no-deps ts-listmonk-mcp ts-campaigns-listmonk-mcp"'
```

`ts-campaigns-listmonk-mcp` (campaigns.tourscale.com, port `127.0.0.1:8096`, env file
`/opt/tourscale/campaigns-listmonk-mcp/.env`) runs the same image, so a deploy restarts both.

Rollback: before a deploy, `docker tag ts-listmonk-mcp:latest ts-listmonk-mcp:rollback-<date>`; to roll
back, tag that image `ts-listmonk-mcp:latest` again and rerun the `up -d --no-deps` step.

- Container: `ts-listmonk-mcp` on `tourscale-net`
- Port: `127.0.0.1:8097` (loopback only)
- Compose entry: `/opt/tourscale/docker-compose.services.yml`, service `ts-listmonk-mcp`, Compose project `tourscale`
- Env file: `/opt/tourscale/listmonk-mcp/.env` (sourced from master env)

## Local dev

```bash
LISTMONK_URL=https://listmonk.tourscale.com \
LISTMONK_API_USER=claude-api \
LISTMONK_API_TOKEN=... \
MCP_TRANSPORT=http \
python3 server.py
```
