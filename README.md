# wilder

An Instagram scraper that runs in Docker, built on Postgres queues and watched with Grafana.

- Give it an Instagram username. It fetches the profile, then queues the profiles it mentions and its posts.
- Queues are handled by [Fetchq's Node client](https://github.com/fetchq/node-client) on top of Postgres.
- Grafana shows how the queues are moving (`default-grafana-dashboard.json` is a starting dashboard).

## Containers

- `postgres`: database for storage and queues (Fetchq image).
- `grafana`: charts of the queue activity.
- `wilder`: the Node process that works through the queues.

## Quick start

The Makefile uses `humble`, a small wrapper around `docker-compose`. Without it, run the matching `docker-compose` commands yourself and set `HUMBLE_DATA` to a folder for the Postgres and Grafana data.

1. Start the database. Grafana and wilder both need it.

   ```sh
   make db
   ```

2. Start Grafana and wilder.

   ```sh
   make dev
   ```

3. Start scraping: add a row to `fetchq__profile__documents` where `subject` is an Instagram username, for example `instagram`.

4. Stop everything.

   ```sh
   make undev
   ```

Settings (ports, Postgres and Grafana passwords) can be set in `.env`. The defaults are in `docker-compose.yml`.

Status: experiment from 2019, not maintained. Instagram has changed a lot since, so the scraper most likely no longer works.
