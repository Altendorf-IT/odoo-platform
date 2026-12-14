# 2026-12-14 — Module lists per database, and header routing support

Base: odoo-platform origin/19.0 at 32cca86.

## Context

One product (hs-addons) will serve a second company database (`uus`) in the
same container. Two problems:

- `required-modules.txt` applies to every database in `UPGRADE_DB`. The
  second database would get the first product's modules.
- Both sites use a host `odoo.<domain>`. With `DBFILTER=(?i)^%d$` both hosts
  select database `odoo`.

The owner approved the design in hs-addons
`docs/reports/2026-12-14-uus-second-db-review.md` ("sounds good do it
exactly as written"). The product record is hs-addons
`docs/decisions/2026-12-14-uus-second-database.md`.

## Findings

- Only the entrypoint reads `required-modules.txt`. `rehearse.py`, the
  Dockerfile, `check-layout.sh` and `check-pydeps.py` do not parse it.
- `UPGRADE_MODULES=auto` (click-odoo-update) hashes and upgrades only the
  modules installed in each database. A database without the first
  product's modules upgrades clean (test-auto-upgrade.sh step 0b, and a
  two-database boot on the hs-addons image).
- `dbfilter_from_header` (OCA, 19.0.1.0.0) replaces `odoo.http.db_filter`
  only when `proxy_mode` is on and the module is in `server_wide_modules`.
  It filters the result of `DBFILTER` with the header regex (`re.match`).
  Odoo 19 routes the session cookie, `?db=`, `X-Odoo-Database`, OAuth
  sign-in and the websocket through that function.
- Odoo 19 default `server_wide_modules` is `base,rpc,web`. Odoo adds `base`
  and `web` when they are missing, but not `rpc`.
- The health probe sends no header. With two databases and no header Odoo
  selects no database, and the probe reports unhealthy.

## Decision

- A file `required-modules.<db>.txt` next to `required-modules.txt`
  replaces it for database `<db>` only. One shell function resolves the
  list per database; INIT_DB, the OpenUpgrade install step and the
  UPGRADE_DB install step call it. No file: the same install list as before.
- `SERVER_WIDE_MODULES` (env, compose passthrough) adds a
  `server_wide_modules` line to `odoo.conf`. It is appended after the
  template render, as `running_env` is, so an unset variable leaves
  `odoo.conf` byte-identical. A template line would change the file for
  every product.
- `HEALTHCHECK_DBFILTER` makes the probe send `X-Odoo-dbfilter`.
- Example Traefik middleware file in `deploy/traefik/`. Not applied
  anywhere by this repo.

The owner chose the key: "fine. good idea anyway. Best by db name".

## Consequences / follow-ups

- Every product gets this entrypoint with the next build. Without the new
  files and variables nothing changes (verified: same `odoo.conf` hash, same
  `[entrypoint]` log lines on an HS prod-state copy).
- `test-auto-upgrade.sh` now also runs with macOS bash 3.2 and with a
  product image that carries its own `required-modules.txt` (step 1 used to
  install the product list into the probe database).
- `rehearse.py` runs the entrypoint on databases named `reh_<run>`, so a
  rehearsal always uses `required-modules.txt`. Rehearsing the second
  product needs a way to pick its list. Not built.
- `rehearse.py --detect` does not see commits inside the `platform`
  submodule: it suggested LIGHT for this entrypoint change. Not fixed here.

## Addendum 2026-12-14 (evening) — health probe for every database

The owner asked: "how hard is it to health check both?". Built as a small
extension, owner to confirm it stays (hs-addons
`docs/decisions/2026-12-14-uus-second-database.md`, addendum).

- `HEALTHCHECK_DBFILTER` may hold a comma-separated list (`^odoo$,^uus$`).
  The probe sends one request per filter. It fails if any request fails and
  names the failing filter on stderr. One value or unset: same requests, same
  messages as before.
- Limit: a filter with a comma (`{1,2}`) is split. Use an alternation.
- Test: `test-auto-upgrade.sh` step 0d. Two databases, both pass; database
  `probe2` renamed, the probe fails with `X-Odoo-dbfilter ^probe2$: unhealthy:
  HTTP 404`; one filter and unset unchanged.
