<sub>[Français](Accueil)</sub>

# OpenBrigade documentation

Each topic below is owned by exactly one file (**single source of truth**). AI
coding agents start at [AGENTS.md](https://github.com/NewhostGH/OpenBrigade/blob/main/AGENTS.md) (repository root) for the
short rules and doc-maintenance checklist, which points here for details.

Every page has a French version in [`fr/`](Home) (same path). The two are published
together on the [wiki](https://github.com/NewhostGH/OpenBrigade/wiki) by `scripts/wiki.py`: edit
the files here, in both languages, then publish (see [versioning.md](Versioning)).

## Developer docs (`dev/`)

| Doc                                        | Owns                                                                                                                      |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| [conventions.md](Conventions)       | **How code is written**: SSOT rules, models, Blade, CSS/JS naming, exports, eBrigade URLs, UI component patterns          |
| [architecture.md](Architecture)     | **Where things live**: project file structure, layer responsibilities                                                     |
| [development.md](Development)       | **How to run it**: setup (Docker or manual), database,            authentication, seeding, frontend assets, quality tooling |
| [versioning.md](Versioning)         | **How releases are versioned**: SemVer policy, the `CHANGELOG.md` workflow, `ob:version:show`, and cutting a tagged release    |
| [brand-identity.md](Brand-identity) | **How the product looks and sounds**: tone, French/English copy, symbols, colors, icons, images                           |
| [plugins.md](Plugin-development)               | **How to build a plugin**: manifest, service provider, tests, publishing to a registry                                    |

## Admin docs (`admin/`)

| Doc                                                      | Owns                                                                           |
| -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [installation.md](Installation)                 | Deploying OpenBrigade (Docker / manual)                                        |
| [release-runbook.md](Release-runbook)           | Deploy steps, DB-migration policy, rollback, CD pipeline                       |
| [environments.md](Environments)                 | Local / staging / production configuration, secrets management                 |
| [database-migration.md](Database-migration)     | Schema ownership, migrations, legacy parity validation                         |
| [backup-and-restore.md](Backup-and-restore)     | DB + uploads backups, off-site mirror, scheduler, restore & restore drill      |
| [sms.md](SMS)                                   | Provider-agnostic SMS layer, SMSGateway.me setup, adding a provider            |
| [notifications.md](Notifications)               | E-mail notifications: templates and tags, recipients, layout, mail queue      |
| [document-templates.md](Document-templates)     | One editor for printed documents (models per section, PDF), conventions, diplomas |
| [geolocation.md](Geolocation)                   | Map sources + map proxy cache, `ob:maps:prefetch`, Nominatim geocoding, `ob:geo:geocode`, postal codes |
| [gdpr.md](GDPR)                                 | Processing register, data export, anonymisation, retention purge (`ob:gdpr:purge`) |
| [observability.md](Observability)               | Structured logging, error tracking, `/health` endpoint, performance monitoring |
| [passwords.md](Passwords)                       | Self-service password reset, and the admin procedures (Artisan, Tinker)        |
| [api.md](API)                                   | Import/export webservices (`/api/v1`): tokens, endpoints, errors, inventory    |
| [maintenance.md](Maintenance)                   | Maintenance mode, login banner, DB optimization, telemetry, Artisan commands |
| [plugins.md](Plugins)                           | Plugin marketplace: registries, install, enable/disable, uninstall             |
| [release-verification.md](Release-verification) | `ob:release:verify` post-deploy smoke checks                                   |

## Security docs (`security/`)

| Doc                                                   | Owns                                                                           |
| ----------------------------------------------------- | ------------------------------------------------------------------------------ |
| [password-policies.md](Password-policies) | Named password policies, per-group assignment, NCSC/ANSSI guidance             |
| [totp.md](Two-factor-authentication)                           | TOTP two-factor authentication: enrolment, login flow, recovery codes          |
| [ldap.md](LDAP)                           | LDAP/AD authentication delegation, configuration, dev emulation with Docker    |
| [hardening.md](Hardening)                 | Defense-in-depth controls: security headers, rate limiting, upload safety, CSP |

## Legal (`legal/`)

| Doc                                    | Owns                             |
| -------------------------------------- | -------------------------------- |
| [license-fr.txt](https://github.com/NewhostGH/OpenBrigade/blob/main/docs/legal/license-fr.txt) | GNU GPL v2 license (French text) |
| [ebrigade-5.3.2-readme.txt](https://github.com/NewhostGH/OpenBrigade/blob/main/docs/legal/ebrigade-5.3.2-readme.txt) | eBrigade credits and release notes (OpenBrigade derives from it) |
| [logo.md](Logo) | Logo and favicon licence (CC BY-SA 4.0) and the artwork they are built from |

## Contributing

Contribution process (branches, commits, PRs): [.github/CONTRIBUTING.md](https://github.com/NewhostGH/OpenBrigade/blob/main/.github/CONTRIBUTING.md).

> `user/` is reserved for future end-user documentation.
