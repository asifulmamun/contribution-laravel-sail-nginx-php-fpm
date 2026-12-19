# Project structure

```
.
├── AGENTS.md                      Main agent guide
├── CLAUDE.md                      Points to AGENTS.md
├── README.md                      What it is, how to run, changelog, known issues
├── LICENSE                        MIT (Acadea, 2022)
├── .env.example                   Laravel settings + Docker paths/ports
├── .gitignore                     Ignores .env, vendor, keys/certs, docker/logs
├── docker-compose.yml             mysql, redis, nginx, php-fpm, laravel-horizon
├── docker/
│   ├── nginx/
│   │   ├── Dockerfile             nginx:alpine + logrotate, openssl, bash, curl, upstream conf
│   │   ├── nginx.conf             Main config (workers, gzip, TLS, includes)
│   │   ├── startup.sh             Self-signed cert, reload cron, start nginx
│   │   ├── .gitignore             Ignores generated keys/certs
│   │   ├── sites/laravel.conf     Site: HTTP+HTTPS, root, PHP FastCGI
│   │   ├── ssl/generate-keys.sh   Manual self-signed cert script
│   │   └── logrotate/nginx        Daily rotation of Nginx logs
│   ├── php-fpm/
│   │   ├── Dockerfile             php:8.1-fpm + extensions, Composer, Node, npm, cron, aliases
│   │   ├── docker-entrypoint.sh   Cron start, Xdebug toggle
│   │   └── laravel.ini            PHP runtime settings (UTC, 128M, 20M uploads)
│   └── laravel-horizon/
│       ├── Dockerfile             php:8.1-alpine + extensions, Supervisor
│       ├── supervisord.conf       Supervisor main config
│       └── supervisord.d/
│           ├── .gitignore         Ignores real *.conf
│           └── laravel-horizon.conf.example  Horizon program
├── documentation/
│   ├── 0.Target_and_details.md    Placeholder note
│   ├── 1.Problem_Solve.md         Enter the container, fix permissions
│   └── 2.Start.md                 Enter the container, npm/composer install
├── docs/
│   ├── analysis.md                Analysis, quality, known issues
│   ├── architecture.md            Services, flow, volumes, startup
│   ├── structure.md               This file
│   ├── tasks/index.md             Task table
│   ├── plans/index.md             Plan table
│   └── logs/                      Finished-work logs + index (do not read unless needed)
└── skills/
    └── task-log-manage/SKILL.md   How to manage tasks, plans and logs
```
