# LimeSurvey

Ansible role to install and update
[LimeSurvey](https://www.limesurvey.org) with a PostgreSQL database.

PHP, the web server and PostgreSQL are **not** managed by this role.

## Requirements

- On the controller: ansible-core ≥ 2.16 and
  `ansible-galaxy collection install -r requirements.yml`
- PHP ≥ 8.1.29, CLI included, with at least `mbstring`, `pdo_pgsql` and
  `sodium`
- PostgreSQL ≥ 14, with an existing role and an empty database owned by
  it
- The account running PHP (`limesurvey_user`)

## Example

``` yaml
- hosts: survey
  become: true
  roles:
    - my_postgresql
    - my_php
    - role: limesurvey
      vars:
        limesurvey_version: "7.16.0+261221"
        limesurvey_domain: survey.example.org
        limesurvey_db_host: pg.example.org
        limesurvey_db_password: "{{ vault_limesurvey_db_password }}"
        limesurvey_admin_password: "{{ vault_limesurvey_admin_password }}"
        limesurvey_admin_email: admin@example.org
    - my_webserver
```

All variables are documented in [defaults/main.yml](defaults/main.yml).
`limesurvey_config` is merged into `config.php`, for instance:

``` yaml
limesurvey_config:
  components:
    urlManager: {showScriptName: false} # needs URL rewriting
  config:
    allowedHosts: [survey.example.org]
```

## Layout

| Path                                         | Content                                                              |
|----------------------------------------------|----------------------------------------------------------------------|
| `/srv/www/sites/<limesurvey_domain>/public`  | **Document root** (`limesurvey_home`)                                |
| `/srv/www/sites/<limesurvey_domain>/runtime` | Runtime files, not served                                            |
| `/usr/local/src/limesurvey_<version>`        | Extracted releases (`limesurvey_src_dir`), never deleted by the role |

The code is copied from `/usr/local/src` to the document root with
`rsync --delete`: **files that are not part of LimeSurvey are deleted**,
except:

- `upload` and `tmp`
- `config.php`, `security.php` and `allowed_hosts.php` in
  `application/config`
- `limesurvey_sync_excludes`, `/.well-known` by default. Add plugins
  installed in `/plugins`, for instance.

For the web server role:

- The web server needs to read `upload` and `tmp`: its account must be a
  member of `limesurvey_group`.
- LimeSurvey protects some directories with `.htaccess` files. Apache
  needs `AllowOverride All` on the document root. nginx needs equivalent
  rules, and should deny dotfiles.
- This role does not reload Apache or PHP-FPM. A reload is only needed
  after a change if `opcache.validate_timestamps` is disabled (it is
  enabled by default).

**Back up `application/config/security.php`**: encrypted data can't be
read without it.

## Updating

**Back up the database and the `upload` directory first**: this role does
not make any backup, and a database migration can't be undone.

Change `limesurvey_version` and run the playbook. The role enters
maintenance mode, deploys the code, migrates the database if its schema
changes and leaves maintenance mode. Downgrades are not supported, and
the role does not check for them.

### Recovering from a failed update

The site stays in maintenance mode, with the new code.

1.  If the migration had started, restore the backup of the database.
2.  Run the playbook again, with the new version or the previous one. It
    leaves maintenance mode.

## Adopting an existing installation

Set `limesurvey_home` to its document root, or move it there. Uploads
and `security.php` are kept, and the database is migrated. Before the
first run:

- Back up the document root and the database.
- Move the settings of `config.php` to the variables of the role: **this
  file is overwritten**. Check the database settings and
  `limesurvey_db_table_prefix`.
- Add the files to keep to `limesurvey_sync_excludes`.
- Stop the site if its version has no maintenance mode command.

The role refuses to run on an installed database without `security.php`;
if the instance never had one, set `limesurvey_encryption_nonce` and
`limesurvey_encryption_secretboxkey`.

## License

BSD-3-Clause
