# Analysis

## What it is

A set of Docker files that runs a Laravel project with separate Nginx, PHP-FPM and Laravel Horizon containers instead of Laravel Sail's single PHP dev-server container. MySQL 8 and Redis use the same images Sail uses. The files are meant to be copied into an existing Laravel project; the repo contains no Laravel code.

Upstream: `acadea/laravel-sail-nginx-php-fpm` by Sam (May 2022), written for a Medium article and a YouTube tutorial. This fork (asifulmamun, October 2023) added Node.js and npm to the PHP image, a fuller `.env.example` and short `documentation/` notes, then merged upstream's README update in January 2024.

## Services

- `mysql`: `mysql/mysql-server:8.0`, data in `${DATA_PATH_HOST}/mysql`, port `${FORWARD_DB_PORT:-3306}`.
- `redis`: `redis:alpine`, data in `${DATA_PATH_HOST}/redis`, port `${FORWARD_REDIS_PORT:-6379}`.
- `nginx`: `nginx:alpine` plus logrotate, openssl, bash, curl; ports `${NGINX_HOST_HTTP_PORT}` and `${NGINX_HOST_HTTPS_PORT}`; self-signed cert made on first start.
- `php-fpm`: `php:8.1-fpm` (Debian) with soap, exif, pcntl, zip, pdo_mysql, pdo_pgsql, bcmath, intl, gmp, gd, redis, imagick, memcached, Xdebug (off by default), Composer, Node and npm; cron for the Laravel scheduler.
- `laravel-horizon`: `php:8.1-alpine` with the same extensions (no memcached), sockets and gnupg, running Supervisor; the Horizon program file is copied from an example.

## Quality notes

- Clear split of web server and PHP, configurable through `.env`.
- Good basics in Nginx: `server_tokens off`, `X-Frame-Options`, `X-Content-Type-Options`, `.ht*` denied, `try_files` guard before FastCGI.
- Large PHP image (many extensions and tools, including `openssh-server`).
- No pinned versions for PECL extensions; PHP 8.1 is end of life.
- No tests or CI.

## Fixes applied (2026-12-19, eed1b4f)

- TLS 1.0/1.1 and 3DES removed from Nginx.
- Composer installer fetched over HTTPS.
- Fixed `APP_KEY` removed from `.env.example`.
- Nginx reload cron: every 6 hours as documented, no duplicates on restart.

## Known issues (not fixed)

- Scheduler cron, shortcut commands (`art`, `migrate`, `fresh`, `t`, `d`, `dep`) and the entrypoint's `.env` lookup use `/var/www`, but the code is at `/var/www/laravel/current`. The scheduler therefore never runs. Fix needs a path build arg shared with compose; left because it changes runtime behaviour and could not be build-tested.
- Xdebug toggle writes Xdebug 2 settings; Xdebug 3 is installed.
- MySQL and Redis ports open on all interfaces; Redis has no password.
- Self-signed private key is `chmod 644`.
- `NGINX_PHP_UPSTREAM_CONTAINER` and `NGINX_PHP_UPSTREAM_PORT` in `.env` are not passed to the Nginx build.
- `QUEUE_CONNECTION=sync` in `.env.example` while a Horizon container is defined; set `redis` when using Horizon.
- Unused named volumes `sail-mysql`, `sail-redis`, `sail-meilisearch`; obsolete `version: '3'`.
- Old `APP_KEY` still in git history (example value; regenerate if it was ever used).
