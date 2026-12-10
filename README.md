# NPHC Monmouth & Ocean Counties website

Plain HTML + CSS site, hosted free on GitHub Pages.

- Live now: **https://zelalphas1906.github.io/nphcmoc.org/**
- Later: **nphcmoc.org** (once the domain is bought, see below)

Ownership, access and handoff rules live in the council's *Ownership, Maintenance & Succession Protocol*.

## How to edit and publish an update

1. Go to the repo on github.com and click the page you want to change (for example `events.html`).
2. Click the **pencil icon** (Edit this file) at the top right of the file.
3. Make your change. Only change the words between tags, like `<p>change this text</p>`.
4. Click **Commit changes…**, write a short note (for example "Add Spring Gala date"), and click **Commit changes**.
5. Wait about 1 minute, then refresh the live site. Check the **Actions** tab if it doesn't show up: a green check means it published.

Made a mistake? Open the file, click **History**, and you can see and copy back any earlier version.

### Where things are

| What | File |
|---|---|
| Home page | `index.html` |
| Events | `events.html` |
| Scholarships | `scholarships.html` |
| Divine Nine chapters | `divine-nine.html` |
| About / officers | `about.html` |
| Support / donate | `support.html` |
| Contact | `contact.html` |
| Colors, fonts, layout | `assets/style.css` |
| Logo | `assets/logo.jpg` (use as supplied, never recolor or redraw) |

- Placeholders are wrapped in `<em class="ph">…</em>`. Search for `class="ph"` to find everything still missing.
- **At launch:** delete the `demo-banner` line near the top of each `.html` page (7 pages).

### Swapping a photo or the logo

Click **Add file → Upload files**, drag in the image, and commit. To replace the logo, upload a file with the exact same name (`logo.jpg`) into the `assets` folder.

## Hooking up nphcmoc.org later

1. Buy `nphcmoc.org` at a registrar (Porkbun, Namecheap, Cloudflare; about $10 to $15 a year).
2. At the registrar's **DNS** page, delete any default "parking" records, then add:

   | Type | Host | Value |
   |---|---|---|
   | A | (blank or @) | 185.199.108.153 |
   | A | (blank or @) | 185.199.109.153 |
   | A | (blank or @) | 185.199.110.153 |
   | A | (blank or @) | 185.199.111.153 |
   | CNAME | www | zelalphas1906.github.io |

3. In this repo go to **Settings → Pages → Custom domain**, type `nphcmoc.org`, and click **Save**.
4. When the DNS check turns green (a few minutes up to 24 hours), tick **Enforce HTTPS**.
5. Optional but recommended: in your GitHub account **Settings → Pages → Add a domain**, verify `nphcmoc.org` so nobody else can claim it on GitHub.

## If someone else takes over

Repo **Settings → General → Transfer ownership** moves the whole site to another GitHub account or a council organization. The link and history come with it.
