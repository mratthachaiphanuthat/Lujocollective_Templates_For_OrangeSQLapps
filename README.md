# LUJO Collective templates for OrangeSQL apps

Content and theme templates exported from the OrangeSQL site at phanuthat.com.
OrangeSQL itself lives at https://github.com/mratthachaiphanuthat/orangesql.

Created by Mr. Atthachai Phanuthat.

## What's here

| Path | What it is |
|------|------------|
| `content/content.json` | Posts and pages (Django fixture, authors by username). Exported 2026-12-20. |
| `content/media/` | Uploaded media (none yet). |
| `themes/default/templates/` | The site's HTML templates (`base.html`, `home.html`, `detail.html`). |

No secrets, config, user accounts or password hashes are exported.

## Restore into an OrangeSQL site (cPanel, no shell)

1. Finish the OrangeSQL setup wizard, and create users whose usernames match the post authors (`Bo`).
2. Upload `content/media/*` into `orangesql/media/` and `content/content.json` into `orangesql/tmp/` with cPanel File Manager.
3. In Setup Python App, under **Execute python script**, run:
   `manage.py loaddata tmp/content.json`
4. To use the theme, copy `themes/default/templates/*` into `orangesql/core/templates/core/` and click **Restart**.
