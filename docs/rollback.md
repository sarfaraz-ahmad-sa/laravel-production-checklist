# Rollback plan

Rolling back is a normal part of shipping. Decide the trigger in advance and keep the previous release ready.

## Before you need it

- Keep the previous release artifact or git tag available on every server.
- Record the release being deployed (tag, commit SHA, time and deployer) in the release ticket.
- Know whether the release contains migrations and whether they are backwards compatible.

## Fast rollback (code only, no destructive migration)

```bash
cd /var/www/myapp/current

# Switch symlink back to the previous release (capistrano-style layout)
# ln -sfn /var/www/myapp/releases/PREVIOUS /var/www/myapp/current

# Or check out the previous tag
git checkout <previous-tag>

composer install --no-dev --optimize-autoloader
php artisan optimize:clear
php artisan optimize
php artisan queue:restart
# reload PHP-FPM
```

## Rollback with migrations

Prefer **expand → migrate → contract** so a code rollback works without touching the schema:

1. Release A adds new columns/tables and dual-writes.
2. Release B starts reading the new structure.
3. Release C removes the old columns after B is stable.

If a migration must be reversed:

```bash
php artisan migrate:rollback --step=1 --force --pretend   # review
php artisan migrate:rollback --step=1 --force
```

- Never roll back a migration that dropped data unless you have a verified backup.
- If data was already written by the new release, decide whether to keep the schema and fix forward instead.

## After rollback

- [ ] Confirm `/up` and critical flows work
- [ ] Restart queue workers and reload PHP-FPM
- [ ] Clear caches
- [ ] Check logs for errors after rollback
- [ ] Announce the rollback and open a post-incident note with timeline and cause
