# AGENTS.md

Main guide for AI coding agents working on **contribution-laravel-sail-nginx-php-fpm**.

## Project in one line

Docker files that run a Laravel project with Nginx + PHP 8.1 FPM + Laravel Horizon (Supervisor) next to Sail's MySQL 8 and Redis. It is a template you copy into a Laravel app, not an app itself. Forked from `acadea/laravel-sail-nginx-php-fpm`.

## Read first

- [docs/analysis.md](docs/analysis.md): what it does, quality notes, known issues.
- [docs/architecture.md](docs/architecture.md): services, network, volumes, request flow.
- [docs/structure.md](docs/structure.md): full file map.
- [docs/tasks/index.md](docs/tasks/index.md) and [docs/plans/index.md](docs/plans/index.md): open work.

Do not read `docs/logs/` by default (see below).

## How to run

Copy the files into a Laravel project, set `.env` (see `.env.example`), then `docker compose up -d --build`. Full steps in [README.md](README.md).

## Rules

- Compose file: `docker-compose.yml`. Every path and port comes from `.env` (`APP_CODE_PATH_HOST`, `APP_CODE_PATH_CONTAINER`, `NGINX_*`, `DATA_PATH_HOST`, `FORWARD_*`).
- The app code lives at `/var/www/laravel/current` in the containers. `docker/nginx/sites/laravel.conf` (`root`) and the Horizon example config hard-code that path; keep them in step if you change it.
- Nginx: main config `docker/nginx/nginx.conf`, site files in `docker/nginx/sites/` (mounted to `/etc/nginx/sites-available`), upstream `php-upstream` written at build time from build args. `startup.sh` makes a self-signed cert if none exists and sets a reload cron.
- PHP: `docker/php-fpm/Dockerfile`, runtime settings in `laravel.ini`, startup in `docker-entrypoint.sh` (cron, Xdebug toggle).
- Horizon: `docker/laravel-horizon/`; real program files go in `supervisord.d/*.conf` (git-ignored), copied from the `.example`.
- Keep secrets in `.env`, never in `docker-compose.yml` or `.env.example`. `.env`, keys and certificates are git-ignored.
- Download tools over HTTPS only. Keep TLS at 1.2 or higher.
- No automated tests. After changes run `docker compose config -q` (with a `.env` copied from `.env.example`), `bash -n` on the shell scripts, and a real `docker compose up -d --build` where Docker is available.
- Do not rewrite git history or force-push. Write docs and code comments in English.

## Docs, tasks, plans and logs (the release-log convention)

The owner uses the same convention in all their projects:

- `docs/tasks/` holds one file per task plus `docs/tasks/index.md`. Prepare frontend and backend tasks (here: Nginx/web side and PHP/Horizon/database side) before starting work.
- `docs/plans/` holds larger designs, linked from `docs/plans/index.md` and from the tasks they create.
- When a task is finished it becomes a **log**: `docs/logs/YYYY-MM-DD-slug.md` (what was done, files, result, open issues), with a row added to `docs/logs/index.md`. Together the logs are the project's release log.
- Log files and the logs index start with a **"do not read unless needed"** header.

Why: tasks and plans keep the next agent focused on what is open; the logs keep a full history of what changed and why without digging through git; and the "do not read" header stops agents loading old logs into context on every run, which saves tokens. Open a log only when the index or a task points to it.

Future agents must keep this going: every finished task gets a log and an index row. Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).
