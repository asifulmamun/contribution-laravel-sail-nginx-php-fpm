# Architecture

## Containers and network

All services join the bridge network `sail` and reach each other by service name.

```
Browser --80/443--> nginx --FastCGI :9000--> php-fpm --> mysql:3306
                                                     \-> redis:6379
laravel-horizon (Supervisor -> php artisan horizon) --> redis, mysql
```

## Request flow

1. Nginx receives the request on 80 or 443 (`docker/nginx/sites/laravel.conf`, `server_name laravel.dev.local`).
2. Static files are served from `/var/www/laravel/current/public`. Anything else goes to `index.php` via `try_files`.
3. `.php` requests are passed to the upstream `php-upstream` (`php-fpm:9000`, written to `/etc/nginx/conf.d/upstream.conf` at build time).
4. PHP-FPM runs Laravel from the same mounted code.

## Volumes

| Host (from `.env`) | Container | Used by |
|---|---|---|
| `APP_CODE_PATH_HOST` (`./`) | `APP_CODE_PATH_CONTAINER` (`/var/www/laravel/current`) | nginx, php-fpm, laravel-horizon |
| `NGINX_SITES_PATH` | `/etc/nginx/sites-available` | nginx |
| `NGINX_SSL_PATH` | `/etc/nginx/ssl` | nginx |
| `NGINX_HOST_LOG_PATH` | `/var/log/nginx` | nginx |
| `DATA_PATH_HOST/mysql` | `/var/lib/mysql` | mysql |
| `DATA_PATH_HOST/redis` | `/data` | redis |
| `./docker/laravel-horizon/supervisord.d` | `/etc/supervisord.d` | laravel-horizon |

## Startup

- Nginx: `startup.sh` creates `default.key/.csr/.crt` if missing, adds a 6-hourly `nginx -s reload` cron, starts `crond`, then runs Nginx in the foreground.
- PHP-FPM: `docker-entrypoint.sh` reads Xdebug settings from env (or `/var/www/.env`), starts cron, enables or disables Xdebug, then runs `php-fpm`.
- Horizon: Supervisor in the foreground, programs from `supervisord.d/*.conf`; Supervisor's HTTP control on `127.0.0.1:9001` inside the container.
