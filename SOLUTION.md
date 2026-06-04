# API Key Expiration

Adds an optional, admin-configurable expiration for REST API keys.
Implements one slice of redmine.org #43881 (API auth strengthening:
scopes / token expiration / rate limiting).

## Approach

Reuse the existing `Token` infrastructure and mirror the established
`autologin` / `password_max_age` pattern instead of introducing a new
model or migration:

- A new global setting `rest_api_key_max_age` (days, `0` = never expire).
- Expiration is computed from `Token#created_on`, enforced in two places
  exactly like `autologin`:
  1. **Auth-time** — `User.find_by_api_key` passes the configured validity
     period to `Token.find_active_user`, so an expired key is rejected on
     every request (returns 401), not merely cleaned up later.
  2. **Cleanup** — the `:api` token action gets a `validity_time`, so the
     periodic `Token.destroy_expired` (rake `redmine:tokens:prune`) purges
     stale keys.

### Why not the bigger options
- **Scopes**: API-key auth bypasses Doorkeeper; would need a new scope
  model + per-controller enforcement. Hard to test E2E in scope.
- **Rate limiting**: needs a dependency (rack-attack) / cache store +
  route/threshold decisions. Non-deterministic to test.

## What's done

| File | Change |
|------|--------|
| `config/settings.yml` | New `rest_api_key_max_age` setting (int, default `0`) |
| `app/models/token.rb` | `:api` action expires per setting (0-guard → `nil`) |
| `app/models/user.rb` | `find_by_api_key` enforces expiry at auth-time (0-guard) |
| `app/views/settings/_api.html.erb` | Select in the REST API settings tab + hint |
| `config/locales/en.yml` | `setting_*` label + info text (English only) |
| `test/unit/token_test.rb` | `destroy_expired` / `expired?` for API tokens |
| `test/unit/user_test.rb` | `find_by_api_key`: expired / valid / disabled |
| `test/integration/api_test/authentication_test.rb` | 401 expired / 200 valid |

Delivered as 4 atomic commits: setting → token cleanup → auth enforcement → tests.

## What's deferred

- **Personal Access Tokens** (#43881 item 1): multiple named tokens per
  user, per-token expiry dates, SHA256 storage, last-used tracking, admin
  UI — needs a DB migration; out of scope here.
- **Per-token scopes**, **rate limiting**, **audit logging**, **CORS**,
  **granular endpoint control** — separate sub-tasks of #43881.
- **Atom/feeds key** expiration — same pattern could be applied later;
  left as `validity_time: nil`.
- **My account UX** — no expiry date shown next to the key (backend only).
- **i18n** — only `en.yml` updated; other locales left to translators
  (Redmine convention).

## Assumptions

- Default `0` (never expire) preserves backward compatibility — existing
  installs are unaffected until an admin opts in.
- The **0-guard** is required for API keys (unlike autologin): API tokens
  exist permanently once created, so a `0` setting must map to `nil`
  validity, otherwise all keys would read as expired.
- Enabling the setting is **retroactive**: keys older than N days (from
  `created_on`) immediately stop working. This is the intended security
  behavior and is documented in the setting's hint text. Users regenerate
  via the existing *My account → Reset* flow.
- Expiry is based on creation date, not last use.

## How to run & verify

### Setup (fresh clone)
The Gemfile picks the DB adapter gem from `config/database.yml`, so this
file must exist **before** `bundle install`. Using SQLite keeps it
dependency-light (no external DB server). Create it explicitly — the
shipped `database.yml.example` defaults to MySQL:
```bash
cat > config/database.yml <<'YAML'
development:
  adapter: sqlite3
  database: db/redmine.sqlite3
test:
  adapter: sqlite3
  database: db/test.sqlite3
YAML

bundle install
bundle exec rake generate_secret_token               # session store secret
RAILS_ENV=test bin/rails db:create db:migrate         # prepare the test DB
```
(For the manual E2E section below, also prepare the development DB and a
server: `bin/rails db:create db:migrate RAILS_ENV=development` then
`bin/rails server`. Fixtures are loaded automatically by the test suite.)

### Tests
```bash
bin/rails test test/unit/token_test.rb \
               test/unit/user_test.rb \
               test/integration/api_test/authentication_test.rb
```
Full suite also green (`bin/rails test`).

### Manual E2E
1. Enable + set the limit:
   ```bash
   bin/rails runner 'Setting.rest_api_enabled = "1"; Setting.rest_api_key_max_age = "30"'
   ```
2. Get a key and call the API (expect `200`):
   ```bash
   KEY=$(bin/rails runner 'print User.find(1).api_key')
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
3. Age the key past the threshold, call again (expect `401`):
   ```bash
   bin/rails runner 'User.find(1).api_token.update_column(:created_on, 40.days.ago)'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
4. Disable the setting, call again (expect `200`, backward compat):
   ```bash
   bin/rails runner 'Setting.rest_api_key_max_age = "0"'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
5. Cleanup task (purges expired keys):
   ```bash
   bin/rails redmine:tokens:prune
   ```
