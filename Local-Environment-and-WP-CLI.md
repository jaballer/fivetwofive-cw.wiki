# Local Environment and WP-CLI

This page covers running the site locally with [Local](https://localwp.com/) (Local by Flywheel) and using WP-CLI against it. For theme/asset build commands, see [[Development Workflow]].

Local runs each site on its own nginx, PHP and MySQL, started from the Local app. Those binaries are **not** on your normal terminal's `PATH`, so a plain `wp` (or `php`, `mysql`) usually can't reach the site's database. Run WP-CLI from inside the site's environment instead.

## Running WP-CLI

### Option 1: Local's Site shell

In the Local app, select the site and click **Site shell**. It opens a terminal with the site's PHP, MySQL client, WP-CLI and Composer on `PATH`, already in the site's `app/public` folder. The site must be **started** in Local for database commands to work.

### Option 2: a helper script (optional)

If you'd rather use your own terminal, a small helper can load the same environment. It is a personal, machine-local tool — **do not commit it to the repo** (the repo avoids machine-specific paths, and `.gitignore` is deny-all). The script is at the bottom of this page.

```bash
local-shell                         # interactive shell for the default site
local-shell wp plugin list          # run one command, then exit
local-shell -s <site-name> wp ...   # a different Local site
```

The examples below use the `local-shell` prefix. In Option 1, or inside an interactive `local-shell` session, drop the prefix and just run `wp ...`.

## Common commands

```bash
# Site info and health
local-shell wp core version
local-shell wp option get siteurl
local-shell wp core verify-checksums          # core files unmodified?

# Themes and plugins
local-shell wp theme list
local-shell wp plugin list --fields=name,status,version
local-shell wp plugin deactivate --all        # isolate a plugin conflict

# Debugging and cleanup
local-shell wp rewrite flush                  # fixes 404s on custom post types
local-shell wp cache flush
local-shell wp transient delete --all
local-shell wp cron event list
local-shell wp eval 'echo get_option("template");'   # run PHP inside WordPress
local-shell wp shell                          # interactive PHP REPL

# Content and users
local-shell wp post list --post_type=ftf_work --fields=ID,post_title,post_status
local-shell wp user list
local-shell wp user update <login> --user_pass=<new-password>   # local password reset

# Database
local-shell wp db cli                         # mysql prompt
local-shell wp db export <path>.sql           # back up before risky changes
local-shell wp search-replace 'old.com' 'new.local' --dry-run

# PHP and Composer
local-shell php -v
local-shell php -l path/to/file.php           # syntax check
local-shell composer --version
```

**Careful:** `wp db reset`, `wp db import`, and `wp search-replace` without `--dry-run` change or overwrite data. Export first.

## Scenario: a custom post type returns 404

You added or changed a custom post type (for example in `fivetwofive-work-post-type`, which registers `ftf_work` at the `work` slug) and `/work/some-item/` returns a 404 even though the code looks right.

```bash
local-shell                                   # open the site environment

wp plugin list --fields=name,status           # is the plugin active?
wp theme list --status=active                 # is the child theme active?
wp post-type list --fields=name,public        # is the post type registered?
wp rewrite list --format=csv | grep work      # are there rules for the slug?
wp rewrite flush                              # stale rules? regenerate them
wp post list --post_type=ftf_work --fields=ID,post_title,post_status   # is the content published?

exit
```

WordPress caches rewrite rules, so a new post type or changed slug isn't routable until they're regenerated. `wp rewrite flush` fixes most cases (Settings → Permalinks → Save does the same).

## Scenario: test the contact form

The `fivetwofive-contact-form` plugin saves every submission as an `ftf_submission` post *before* it attempts to send mail, then emails through `wp_mail()` (see [[Contact Form]]).

1. Submit the form on the local site.
2. Confirm it was stored:
   ```bash
   local-shell wp post list --post_type=ftf_submission --post_status=any --fields=ID,post_title,post_status
   ```
3. Check the caught email in Mailpit — open it from the site's **Tools** tab in Local. (Its port differs per site and per machine.)
4. If the submission exists but no email arrived, test mail delivery on its own:
   ```bash
   local-shell wp eval 'var_dump( wp_mail("test@example.com", "Test", "Hello") );'
   ```
   `true` means WordPress handed the message off, so look at the form's mail handling. `false` means the site's mail setup is the problem.

If nothing was stored, the problem is upstream of mail: the nonce, the time-trap token, or validation in `src/Form/Handler.php`.

The pattern in both scenarios is the same: open the site environment, ask WordPress what it sees, change one thing, check again.

## Troubleshooting

**Local shows "There is a port conflict with this site's domain."** Local's router needs ports 80 and 443 for `https://<site>.local`. Another tool is already bound to them — commonly [DDEV](https://ddev.com/), whose router container holds 80/443 while any DDEV project is running. To confirm what's holding them:

```bash
lsof -nP -iTCP:80 -iTCP:443 -sTCP:LISTEN
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Fixes:

- **Stop DDEV while using Local.** `ddev poweroff` frees 80/443; then restart the Local site.
- **Move DDEV off 80/443 permanently** so both can run together:
  ```bash
  ddev config global --router-http-port=8080 --router-https-port=8443
  ddev poweroff && ddev start
  ```
  DDEV sites are then served on `:8443`. See DDEV's docs for the details.
- **Use localhost** (the button in Local's banner) to reach the site on its own nginx port instead of the `.local` domain. WordPress may redirect back to the `.local` URL, which won't resolve to a working server while the conflict exists.

**`wp` fails with a database connection error.** The site isn't started in Local, or you're running a plain `wp` outside the site's environment. Start the site and use Site shell or `local-shell`.

## The `local-shell` helper

Save as `~/.local/bin/local-shell` (any directory on your `PATH` works) and `chmod +x` it. macOS only; assumes Local is installed in `/Applications`. It reads PHP/MySQL versions from Local's `sites.json`, so upgrades inside Local are picked up automatically.

<details>
<summary>Show the script</summary>

```bash
#!/usr/bin/env bash
#
# local-shell — open a shell (or run one command) inside a Local by Flywheel
# site's environment: the site's PHP, MySQL client, WP-CLI and Composer on PATH,
# with the same env vars Local's own "Site shell" sets.
#
# Usage:
#   local-shell                          interactive shell for the default site
#   local-shell -s blackthorn            interactive shell for another site
#   local-shell wp option get siteurl    run one command, then exit
#   local-shell -s getaxed wp plugin list
#
# Default site: $LOCAL_SITE, else "jabaltorres". Site match is by name
# (case-insensitive) or Local site ID. The site must be running in Local for
# database access (wp, mysql) to work.
#
# Versions are read from Local's sites.json, so PHP/MySQL upgrades inside Local
# are picked up automatically. This is a machine-local helper — keep it out of
# the repo.

set -euo pipefail

SITE="${LOCAL_SITE:-jabaltorres}"
if [[ "${1:-}" == "-s" || "${1:-}" == "--site" ]]; then
  [[ -n "${2:-}" ]] || { echo "local-shell: $1 needs a site name" >&2; exit 2; }
  SITE="$2"; shift 2
fi
[[ "${1:-}" == "--" ]] && shift

SUPPORT="$HOME/Library/Application Support/Local"
APP="/Applications/Local.app/Contents/Resources/extraResources"
case "$(uname -m)" in arm64) ARCH="darwin-arm64" ;; *) ARCH="darwin-x64" ;; esac

[[ -f "$SUPPORT/sites.json" ]] || { echo "local-shell: $SUPPORT/sites.json not found — is Local installed?" >&2; exit 1; }
[[ -d "$APP" ]] || { echo "local-shell: $APP not found — is Local installed in /Applications?" >&2; exit 1; }

# Resolve site -> id, docroot, php service dir name, db service dir name.
resolved="$(python3 -I - "$SUPPORT/sites.json" "$SITE" <<'PY'
import json, os, sys
path, want = sys.argv[1], sys.argv[2].lower()
sites = json.load(open(path))
hit = next(((k, s) for k, s in sites.items()
            if k.lower() == want or s.get("name", "").lower() == want), None)
if not hit:
    names = ", ".join(sorted(s.get("name", k) for k, s in sites.items()))
    sys.exit("local-shell: no Local site named %r (known: %s)" % (want, names))
sid, s = hit
svc = s.get("services", {})
php = svc.get("php", {})
db = next((v for v in svc.values() if v.get("role") == "db"), {})
root = os.path.expanduser(s.get("path", ""))
print("\t".join([sid, os.path.join(root, "app", "public"),
                 "%s-%s" % (php.get("name", "php"), php.get("version", "")),
                 "%s-%s" % (db.get("name", "mysql"), db.get("version", ""))]))
PY
)" || exit 1

IFS=$'\t' read -r SITE_ID DOCROOT PHP_SVC DB_SVC <<<"$resolved"

# lightning-services dirs carry a build suffix (php-8.2.30+1); take the newest.
svc_dir() {
  local match
  match="$(ls -d "$SUPPORT/lightning-services/$1"+* 2>/dev/null | sort -V | tail -1)"
  [[ -n "$match" ]] || { echo "local-shell: no installed service matching $1" >&2; exit 1; }
  echo "$match"
}
PHP_DIR="$(svc_dir "$PHP_SVC")"
DB_DIR="$(svc_dir "$DB_SVC")"

[[ -d "$DOCROOT" ]] || { echo "local-shell: site folder not found: $DOCROOT" >&2; exit 1; }

export MYSQL_HOME="$SUPPORT/run/$SITE_ID/conf/mysql"
export PHPRC="$SUPPORT/run/$SITE_ID/conf/php"
export WP_CLI_CONFIG_PATH="$APP/bin/wp-cli/config.yaml"
export WP_CLI_DISABLE_AUTO_CHECK_UPDATE=1
[[ -d "$PHP_DIR/bin/$ARCH/ImageMagick/modules-Q16/coders" ]] &&
  export MAGICK_CODER_MODULE_PATH="$PHP_DIR/bin/$ARCH/ImageMagick/modules-Q16/coders"

export PATH="$DB_DIR/bin/$ARCH/bin:$PHP_DIR/bin/$ARCH/bin:$APP/bin/wp-cli/posix:$APP/bin/composer/posix:$PATH"
# Match Local: don't inherit NODE_ENV from an Electron parent.
unset NODE_ENV

# Soft check: wp/mysql need the site's MySQL running (socket path is in my.cnf).
sock="$(sed -n 's/^[[:space:]]*socket[[:space:]]*=[[:space:]]*//p' "$MYSQL_HOME/my.cnf" 2>/dev/null | head -1)"
if [[ -n "$sock" && ! -S "$sock" ]]; then
  echo "local-shell: warning — MySQL socket not found; is '$SITE' started in Local?" >&2
fi

cd "$DOCROOT"

if [[ $# -gt 0 ]]; then
  exec "$@"
fi

echo "Local site: $SITE  ($DOCROOT)"
echo "PHP $(php -r 'echo PHP_VERSION;')  |  $(mysql --version | sed 's/  */ /g')  |  WP-CLI $(wp --version | cut -d' ' -f2)"
exec "${SHELL:-/bin/zsh}"
```

</details>
