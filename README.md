# Laravel Production Checklist

**A practical checklist for shipping Laravel apps to production without the usual surprises.**

[![Laravel](https://img.shields.io/badge/Laravel-10%20%7C%2011%20%7C%2012-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](#)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

Curated by [Sarfaraz Ahmad](https://github.com/sarfaraz-ahmad-sa) — Team Lead & Full-Stack Developer (PHP · Laravel · SQL Server · MySQL).

---

## Why this exists

Most Laravel production incidents come from a short list of repeatable mistakes: `APP_DEBUG=true` left on, a forgotten `config:cache`, queue workers running old code, `storage` not writable, or no tested rollback plan. This checklist turns those lessons into a repeatable routine you can run before every release and after every deploy.

It is a **guide and copy-paste reference** — no package to install, no vendor lock-in.

## What's inside

| Document | Use it when |
| :-- | :-- |
| [CHECKLIST.md](CHECKLIST.md) | Before every production release — environment, security, performance, database, queues, backups, monitoring |
| [docs/deploy-commands.md](docs/deploy-commands.md) | Writing your deploy script (zero-downtime steps and artisan commands) |
| [docs/post-deploy-verification.md](docs/post-deploy-verification.md) | Right after deploy — smoke tests and health checks |
| [docs/rollback.md](docs/rollback.md) | When a release goes wrong |
| [CHANGELOG.md](CHANGELOG.md) | Release history of this checklist |

## 60-second pre-flight

Run these before you deploy:

```bash
composer install --no-dev --optimize-autoloader
php artisan optimize        # or config:cache route:cache view:cache event:cache on older versions
php artisan migrate --force --pretend   # review SQL first, then run without --pretend
php artisan about           # confirm environment, debug mode, cache and drivers
```

Then confirm:

- [ ] `APP_ENV=production` and `APP_DEBUG=false`
- [ ] `APP_KEY` is set and the same key is used by every app server
- [ ] `APP_URL` uses `https://`
- [ ] `SESSION_SECURE_COOKIE=true`
- [ ] `LOG_LEVEL` is `warning` or `notice` (not `debug`)
- [ ] Queue workers restarted after deploy: `php artisan queue:restart`
- [ ] Scheduler cron is installed: `* * * * * cd /path && php artisan schedule:run >> /dev/null 2>&1`
- [ ] `storage/` and `bootstrap/cache/` are writable by the web user
- [ ] Latest backup exists and has been restore-tested at least once

## The 10 rules

1. **Never deploy with debug on.** One stack trace can leak database credentials and `.env` values.
2. **Cache config in production, never before.** Run `php artisan config:cache` during deploy, after `.env` is in place.
3. **Restart queues on every deploy.** Workers keep old code in memory until `php artisan queue:restart`.
4. **One database migration strategy.** Backwards-compatible migrations first, destructive changes in a later release.
5. **HTTPS everywhere.** Redirect HTTP, enable secure cookies and HSTS at the web server or proxy.
6. **Least privilege for the database user.** No `DROP`, `GRANT` or `SUPER` for the app user.
7. **Test the restore, not just the backup.** An untested backup is a guess.
8. **Fail loudly where it matters.** Errors go to logs and a monitoring service — not just a silent user-facing error page.
9. **Make deploys repeatable.** Script them. A deploy that only works by hand will fail when the person who remembers it is away.
10. **Have a rollback plan before you need one.** Know the previous release, how to switch back and what happens to migrated data.

## Related tools

- [env-doctor](https://github.com/sarfaraz-ahmad-sa/env-doctor) — PHP CLI that scans a Laravel `.env` for production mistakes before deploy
- [sql-server-health-kit](https://github.com/sarfaraz-ahmad-sa/sql-server-health-kit) and [mysql-health-kit](https://github.com/sarfaraz-ahmad-sa/mysql-health-kit) — daily database health checks
- [OpenReportOps](https://github.com/sarfaraz-ahmad-sa/OpenReportOps) — open-source reporting analysis toolkit with an MCP server

## Contributing

Corrections and additions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © Sarfaraz Ahmad
