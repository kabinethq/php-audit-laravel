# kabinet/audit-laravel

`kabinet/audit` on Laravel: the audit log's events in the app's database, through the query builder.

## Requirements

- PHP 8.3+
- `kabinet/laravel` 0.1 (Laravel 9.52 – 13)

## Install

```sh
composer require kabinet/audit-laravel
php artisan migrate        # kabinet_audit_events
```

Its service provider is auto-discovered: it binds `Kabinet\Audit\Store` to the query-builder store and adds the
migration. Then enable the log as `kabinet/audit` shows.

## License

MIT. See [LICENSE](LICENSE).
