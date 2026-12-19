> Do not read unless needed. This is a finished-work log; open it only when the logs index or a task points here.

# 2026-12-19: docs, analysis and safe fixes

## Done

- Analysed the compose file, the Nginx, PHP-FPM and Horizon images, the entrypoint and startup scripts, `.env.example`, `documentation/` and git history (18 commits, May 2022 to January 2024; upstream by Sam/acadea, fork work by asifulmamun in October 2023).
- Added `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/`, `docs/plans/`, `docs/logs/`.
- Added `AGENTS.md` (main agent file, with the task/plan/log convention and why), `CLAUDE.md` (links to AGENTS.md), `skills/task-log-manage/SKILL.md`.
- Rewrote `README.md`: what it is, who/when, step-by-step run, changelog of fixes, known issues. Fixed the wrong `nginx/sites/laravel.conf` path in the old quick start.
- Fixes, no feature change (eed1b4f):
  - `docker/nginx/nginx.conf`: TLS 1.2 and 1.3 only, 3DES ciphers removed.
  - `docker/php-fpm/Dockerfile`: Composer installer over HTTPS.
  - `.env.example`: committed `APP_KEY` removed.
  - `docker/nginx/startup.sh`: reload cron every 6 hours as documented, no duplicate line on restart.

## Result

`docker compose config -q` passes with `.env` copied from `.env.example`; `bash -n` passes on `startup.sh`; `openssl ciphers` accepts the new cipher list (no DES). Images were not built (no Docker daemon in the work environment).

## Open issues

See "Known issues / security notes" in README.md: scheduler and helper commands point at `/var/www` instead of `/var/www/laravel/current`, Xdebug 2 settings with Xdebug 3, DB/Redis ports on all interfaces, world-readable self-signed key, unused `NGINX_PHP_UPSTREAM_*` env values, unpinned versions, PHP 8.1 end of life, old `APP_KEY` in history.
