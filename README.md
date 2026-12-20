# LUJO Collective templates for OrangeSQL apps

Content and theme templates exported from the OrangeSQL site at phanuthat.com.
OrangeSQL itself lives at https://github.com/mratthachaiphanuthat/orangesql.

Created by Mr. Atthachai Phanuthat.

## What's here

| Path | What it is |
|------|------------|
| `content/content.json` | Posts and pages (Django fixture, authors by username). |
| `content/media/lujo/` | Images used by the pages. |
| `themes/default/templates/` | LUJO theme (`base.html`, `home.html`, `detail.html`). |

### LUJO Collective content (from the lujocollective.com WordPress site, 2026-12-20)

Pages: About Us, Our Work, Craig Wora, Natalie Tiller. The home page intro lives in `home.html`.
Cleaned to plain HTML: Elementor and Revolution Slider markup, scripts, styles, forms,
comments and the Theratio demo filler (sample team members, testimonials, placeholder contacts) were removed.
Left out: Our Team (demo content only), Coming Soon, Login, Confidential, Blog, LUJO2024 and Contact Us (empty or a form).
Images the WordPress server refuses to serve (HTTP 403) were dropped: craig.jpg, natalie-headshot2.png,
11162021_LUJO_Collective1518-bw-.jpg, emerald2-720x720.jpg. Add them to `content/media/lujo/` and the pages to bring them back.

No secrets, config, user accounts or password hashes are exported.

## Deploy with OrangeSQL Projects (easiest)

In the OrangeSQL admin go to Projects, Add project, paste this repo's GitHub link, save, then click Deploy.

## Restore by hand (cPanel, no shell)

1. Finish the OrangeSQL setup wizard, and create users whose usernames match the post authors (`Bo`, `atthachai`).
2. Upload `content/media/*` into `orangesql/media/` and `content/content.json` into `orangesql/tmp/` with cPanel File Manager.
3. In Setup Python App, under **Execute python script**, run:
   `manage.py loaddata tmp/content.json`
4. To use the theme, copy `themes/default/templates/*` into `orangesql/core/templates/core/` and click **Restart**.

## Styling (LUJO theme)

The theme in `themes/default/templates/` recreates the lujocollective.com look with its own CSS. No WordPress, Elementor, Revslider or Theratio code is used.

- All CSS is inside the templates (`base.html` holds the shared styles; `home.html` and `detail.html` add their own in `{% block extra_css %}`). The only script is a 15-line slider on the home page.
- Font: Josefin Sans (SIL Open Font License), self-hosted in `content/media/lujo/fonts/`, so visitors' browsers never call Google. The original site uses the commercial Kiona font. If you hold a Kiona web licence, add its files to that folder and put it first in the `--display` variable in `base.html`.
- Colours: text `#555`, headings `#1a1a1a`, labels `#737578`, grey bands `#ececec`.
- Page bodies in `content/content.json` use a few class names the theme styles: `label`, `big`, `em`, `dots`, `band`, `cols`, `works`, `team`, `profile`, `lead-img`.
- Images: hero slides (`hero-1..3.jpg`), logo and client logos come from lujocollective.com. The grey logo, the 4135 Emerald image, the SB Architects logo and the team photos are blocked (403) on that server, so they are left out.
