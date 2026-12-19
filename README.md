# Laravel Sail with Nginx and PHP-FPM (contribution fork)

Docker files that replace Laravel Sail's single `laravel.test` app container with three services: **Nginx** (web server, HTTP and HTTPS), **PHP 8.1 FPM** (runs the Laravel code, with Composer, Node and npm) and **Laravel Horizon** (queue worker under Supervisor). MySQL 8 and Redis come from the usual Sail setup.

You copy these files into an existing Laravel project and start everything with Docker Compose. This repo is not a Laravel app by itself.

Original article: [blog article](https://medium.com/p/f7b3c85187ed). Video: [YouTube tutorial](https://youtu.be/jMhlooG2cYg).

## Who made it and when

- **Original project:** Sam (acadea), `acadea/laravel-sail-nginx-php-fpm`, May 2022 (compose file, Nginx, PHP-FPM, Horizon container), README update November 2023.
- **This fork:** asifulmamun, October 2023: added Node.js and npm to the PHP image, a fuller `.env.example` that works with these containers, and the `documentation/` notes. Upstream changes were merged back in January 2024.
- **December 2026:** docs, agent files and small security fixes (see the changelog below).

## What is inside

| Path | What it is |
|---|---|
| `docker-compose.yml` | Services: `mysql`, `redis`, `nginx`, `php-fpm`, `laravel-horizon` on the `sail` network |
| `.env.example` | Laravel settings plus the Docker paths and ports these services read |
| `docker/nginx/` | Nginx image, main config, site config, self-signed SSL, log rotation |
| `docker/php-fpm/` | PHP 8.1 FPM image with extensions, Composer, Node, npm, Xdebug toggle, cron |
| `docker/laravel-horizon/` | PHP 8.1 Alpine image running Supervisor for `php artisan horizon` |
| `documentation/` | Short notes on getting into the container and fixing permissions |
| `docs/` | Analysis, architecture, file map, tasks, plans and logs |

## How to open and run it

You need Docker with Docker Compose v2 and an existing Laravel project (Laravel 9 or newer works with PHP 8.1).

1. Copy `docker-compose.yml`, `docker/` and the "DOCKER" and "NGINX" part of `.env.example` into your Laravel project root. If your project has Sail's own `docker-compose.yml`, replace it.
2. In your project's `.env`, set the database values. `DB_HOST=mysql`, `REDIS_HOST=redis`. Pick your own `DB_PASSWORD`.
3. Make sure `APP_CODE_PATH_CONTAINER=/var/www/laravel/current`. The Nginx site file and the Horizon example both expect that path.
4. Edit `docker/nginx/sites/laravel.conf` if you want another domain than `laravel.dev.local` (`server_name`).
5. Add the domain to your hosts file, for example `127.0.0.1 laravel.dev.local` in `/etc/hosts` (Windows: `C:\Windows\System32\drivers\etc\hosts`).
6. For Horizon, copy `docker/laravel-horizon/supervisord.d/laravel-horizon.conf.example` to `laravel-horizon.conf` in the same folder, and install Horizon in your app (`composer require laravel/horizon`). Skip this and remove the `laravel-horizon` service if you don't use Horizon.
7. Build and start: `docker compose up -d --build`.
8. Install dependencies inside the PHP container:
   ```bash
   docker compose exec php-fpm bash
   cd /var/www/laravel/current
   composer install
   npm install
   php artisan key:generate
   php artisan migrate
   ```
9. Open http://laravel.dev.local (or https:// with the self-signed certificate, which your browser will warn about).

If you see permission errors on `storage/`, run `chown -R www-data:www-data /var/www/laravel/current` and `chmod -R 775 /var/www/laravel/current/storage` inside the PHP container. See `documentation/1.Problem_Solve.md`.

Stop with `docker compose down`. Database and Redis data stay in `DATA_PATH_HOST` (default `~/.sail/data`).

## Changelog: fixes applied

- `eed1b4f` (2026-12-19):
  - Nginx accepts only TLS 1.2 and 1.3; the weak 3DES ciphers are removed.
  - The PHP image downloads the Composer installer over HTTPS instead of HTTP.
  - `.env.example` no longer ships a fixed `APP_KEY`. Run `php artisan key:generate` in each project. If you copied the old key into a real app, generate a new one.
  - The Nginx reload cron now runs every 6 hours as its comment says (it ran every 4th day), and a container restart no longer adds a duplicate cron line.

## Known issues / security notes

- **Old `APP_KEY` in git history.** The key removed from `.env.example` is still in old commits. It was an example value, but any app that used it should run `php artisan key:generate`.
- **Scheduler and helper commands use the wrong path.** In the PHP image the cron line for `schedule:run`, the shortcut commands (`art`, `migrate`, `fresh`, `t`, `d`, `dep`) and the entrypoint's `.env` lookup all point at `/var/www`, but the code is mounted at `/var/www/laravel/current`. So the Laravel scheduler does not run, and the shortcuts fail. Left as is because the fix changes runtime behaviour and could not be test-built here.
- **Xdebug toggle uses Xdebug 2 settings** (`xdebug.remote_enable` and so on), but `pecl install xdebug` installs Xdebug 3, which ignores them. Step debugging will not connect until the settings are changed to `xdebug.mode=debug`, `xdebug.client_host`, `xdebug.start_with_request`.
- **MySQL and Redis ports are open on all network interfaces** (3306, 6379), and Redis has no password. Fine on a private laptop; on a shared network bind them to `127.0.0.1`.
- **Self-signed key is world-readable** (`chmod 644` in `startup.sh` and `generate-keys.sh`). Only for local development; use real certificates in production.
- **Nginx `PHP_UPSTREAM_*` values in `.env` are not used.** The Nginx image always uses `php-fpm:9000` unless you pass build args.
- **Unpinned versions.** PECL extensions (redis, imagick, xdebug, memcached) and base images are not pinned, so a future build may pull a breaking version.
- **Extra packages** (`openssh-server`, `nano`, `cron`) make the PHP image larger. PHP 8.1 is end of life; move to 8.2+ when you can.
- `version: '3'` in `docker-compose.yml` is obsolete and prints a warning in Compose v2.

## License

MIT, see [LICENSE](LICENSE).
