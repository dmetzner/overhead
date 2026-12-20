# Overhead

**Inject arbitrary HTTP request headers in Chrome and Firefox.** Type them by
hand or pull a known set from any JSON source — either way they arrive verbatim.

[![CI](https://github.com/dmetzner/overhead/actions/workflows/ci.yml/badge.svg)](https://github.com/dmetzner/overhead/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/dmetzner/overhead?label=release)](https://github.com/dmetzner/overhead/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Manifest V3](https://img.shields.io/badge/manifest-v3-lightgrey)

<p align="center">
  <img src="docs/shots/endpoint-dark.png" alt="Endpoint tab: headers pulled from a JSON source, each toggleable" width="32%">
  <img src="docs/shots/manual-dark.png" alt="Manual tab: hand-typed headers scoped by URL regex" width="32%">
  <img src="docs/shots/settings-dark.png" alt="Settings: theme, accent, and share-link config" width="32%">
</p>

Toggle each header on/off, scope them to a URL regex, keep separate profiles for
staging and prod. No ads, no bloat, no telemetry — rules are built locally and
nothing ever leaves your browser.

**[overhead.metzner.uk](https://overhead.metzner.uk/)** · [Releases](../../releases) · [Share-link importer](https://overhead.metzner.uk/i/)

Two ways to pick headers:

- **Endpoint** — add one or more URLs or local files that return known headers
  as fixed-format JSON (refresh for URLs, re-import for files), then toggle
  which ones to inject. No more guessing names or their casing.
- **Manual** — type any header by hand.

## Install

Each release ships two zips — the only difference is the `background` key
(Chrome needs a `service_worker`, Firefox an event-page `scripts` entry; see
[How it works](#how-it-works)). Grab the one for your browser from the
[Releases](../../releases) page. For Chrome dev you can also just `git clone`
and load the repo folder directly — the committed `manifest.json` is the Chrome
form.

**Chrome / Chromium** (`overhead-chrome-v*.zip`, or the cloned repo folder):

1. Open `chrome://extensions`.
2. Enable **Developer mode** (top right).
3. **Load unpacked** → select the folder.
4. Pin the Overhead icon; the badge shows how many headers are active.

**Firefox (temporary, for development):**

Firefox only runs unsigned add-ons as *temporary* installs — they're removed
when Firefox restarts, so reload after each restart. Use the **Firefox** zip
(`overhead-firefox-v*.zip`) — the repo's own `manifest.json` is Chrome-only and
won't start a background page on Firefox.

1. Unzip `overhead-firefox-v*.zip`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and pick `manifest.json` inside the unzipped folder.
4. The first time you toggle a header on, Firefox may prompt for the
   `<all_urls>` permission (needed to modify requests) — allow it, or grant it
   up front via the add-on's **Permissions** tab in `about:addons`.

**Firefox (permanent, signed):**

For an install that survives restarts, use the signed `.xpi` attached to each
[Release](../../releases) — open it in Firefox, or drag it onto `about:addons`.
Firefox add-ons distributed this way are *unlisted* (not on the public AMO
gallery); Mozilla signs them automatically. Signing is done in CI by the
[Sign Firefox add-on](.github/workflows/sign-firefox.yml) workflow — see below.
(The signed `.xpi` installs permanently but doesn't self-update yet; that needs
the `update_url` + `updates.json` layer, not set up here.)

## Endpoint sources

Each source is independent — just a URL or a local JSON file, same schema
(see below). Add as many as you need (e.g. a `shop` and an `admin` endpoint);
there's no "active" one to switch between — **Refresh all** fetches every URL
source in parallel and their headers all show up merged into one list, each
tagged with its origin when more than one source is configured. A row's on/off
selection persists across a refresh, matched by key; the value is editable
in place and each row can be removed.

File sources aren't auto-refreshed (browsers don't let a page silently re-read
an arbitrary local path) — hit **Re-import** on that row to pick the file again.

A URL source is fetched by your browser, from your network, so it can reach
anything you can: `localhost`, an intranet host, a cloud metadata address. That
is the point for a dev backend, but a source that arrived in a share link is
someone else's URL — read it before you switch to that profile and hit
**Refresh all**. Nothing is fetched until you do: importing a config or opening
the popup never triggers a request.

The response/file content must match this shape:

```json
{
  "headers": [
    { "name": "x-example-header", "value": "1" }
  ]
}
```

`name` string (required) · `value` string (optional, defaults to `"1"` — e.g.
`"1;context=de"`). Extra fields are ignored; malformed rows (missing/blank
`name`) are dropped and the count reported. Toggling a row **on** injects
`<name>: <value>` — sent exactly as the source spells it, no prefix or rewriting.
A backend can hand out whatever header names it wants and they arrive verbatim.

Try it without a real backend: **File…** → pick [`examples/headers.sample.json`](examples/headers.sample.json).

## Manual source

Type any header name + value and it's sent as-is — no prefixing, no magic. Use
it for one-off headers or ones the endpoint doesn't list. The name field
autocompletes from a curated list of ~60 standard and de-facto request headers
(`Accept`, `Authorization`, `X-Forwarded-For`, …); pick one and the value field
hints its typical value as a placeholder. It's just a convenience list — you can
still type any header, and a few the browser controls itself (`Host`,
`Content-Length`, some `Sec-*`) may be ignored even when set, so they're flagged
in the dropdown. Each row's name and value are editable in place; re-adding an
existing name updates its value instead of duplicating. The per-row toggle
enables/disables one header; the master switch in the header bar disables all
headers (endpoint + manual) at once.

## Profiles

The bar under the toolbar switches between **named profiles** — each its own set
of headers, URL scope, and sources. Keep a `staging`, `prod`, and `canary`
profile and flip between them in one click; only the **active** profile is
injected. The `＋` / duplicate / rename / ✕ buttons manage them. Global settings
(theme, accent, the master switch) are shared across all profiles.

State lives under one `storage.sync` key as `{ profiles: [...], activeProfileId }`
(see `DEFAULT_STATE` in `rules.js`); `activeProfile(state)` resolves the current
one. Existing single-set installs migrate automatically into a `Default`
profile on first load — nothing is lost. Importing a shared config (see below)
lands as a **new** profile rather than merging into the current one.

## URL regex filter

Scopes which requests get the headers — a
[`declarativeNetRequest` regexFilter](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest#property-RuleCondition-regexFilter)
(RE2 syntax) matched against the request URL. Use an alternation to cover
multiple hosts: `(shop|admin)\.example\.dev`. Empty or `.*` = everything. An
invalid pattern is flagged inline and never applied, so a typo can't silently
disable header injection.

The pattern is validated in the popup with JavaScript's regex engine but applied
by DNR as **RE2** — a pattern legal in one but not the other passes validation
then fails closed at DNR (no headers, no error). Stick to the common subset.

Headers are applied to these request types only: `main_frame`, `sub_frame`,
`xmlhttprequest`, and `other` — so top-level navigations and `fetch`/XHR are
covered, but script, image, stylesheet, and font subresource requests are not.

## Theming

The gear in the top bar opens appearance settings: **theme** (System / Light /
Dark) and an **accent** swatch (indigo, blue, teal, green, amber, rose). System
follows your OS light/dark preference; the accent recolors the UI and the
toolbar badge. Both persist in `storage.sync`, so they follow you across
browsers signed into the same profile. Palettes are plain CSS custom properties
in `popup.css` (`--bg`, `--panel`, `--accent`, …) — add or retint a theme by
editing those, and add an accent by extending the `ACCENTS` map in `rules.js`.

## Sharing configs

The gear's **Config** section shares a setup without exporting JSON by hand.
**Copy share link** packs the **active profile** — its headers, URL scope, and
any URL sources (local file sources are left out) — into a URL-safe code inside
a link fragment: `https://overhead.metzner.uk/i#<code>`. The data lives entirely
in the fragment, so **nothing is ever sent to a server** — the
[`/i` page](docs/i/index.html) on the site decodes and previews it client-side.

A teammate opens the link, sees exactly which headers (and values) it carries,
copies the code, and pastes it into **Config → Import…** → **Apply import**.
Import lands the config as a **new, inactive profile** (it never overwrites the
one you're on); switch to it in the profile bar when you're ready. A warning
shows if the config carries credential headers or a broad (catch-all) scope.
`encodeConfig` (in `rules.js`) and `decodeConfig` (in the shared `share.js`) own
the format (versioned as `CONFIG_VERSION`, checked on decode; v2 carries
endpoint selections so a source-driven profile round-trips as a working setup).
The same `share.js` decodes the link on the import-preview page, so the preview
shows exactly what will import. Because the values are visible to anyone with the
link, a link carrying a token or secret should be shared with care.

## Releasing

Merging a pull request that bumps `manifest.json` is the release:
[`release.yml`](.github/workflows/release.yml) tags `vX.Y.Z`, cuts the GitHub Release
and runs the shipping workflows against it (a hand-pushed tag still works). The
reasoning: [`.github/RELEASE.md`](.github/RELEASE.md).

- [Pack extension](.github/workflows/pack.yml) — builds and attaches the
  per-browser `overhead-chrome-v*.zip` and `overhead-firefox-v*.zip` (dev
  installs). Can also be run manually to get the zips as build artifacts
  without a release.
- [Sign Firefox add-on](.github/workflows/sign-firefox.yml) — signs the add-on
  as an unlisted `.xpi` via Mozilla's AMO API and attaches it to the release.
  It authenticates with the `AMO_JWT_ISSUER` / `AMO_JWT_SECRET` repo secrets
  (from [AMO → API keys](https://addons.mozilla.org/developers/addon/api/key/));
  rotate them there if they ever need refreshing.
- [Publish to Chrome Web Store](.github/workflows/publish-chrome.yml) — wired
  but dormant until the `CWS_*` repo secrets exist.

## How it works

Manifest V3 removed blocking `webRequest`, so headers are set declaratively via
[`declarativeNetRequest.updateDynamicRules`](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest).
One dynamic rule holds a `modifyHeaders` action with one `set` entry per active
header. Config lives in `storage.sync` (fetched catalogs in `storage.local`); the background script rebuilds the rule
whenever state changes.

The same source runs on both browsers: every API call goes through
`globalThis.browser ?? globalThis.chrome`, picking the promise-based
WebExtension namespace on whichever browser is running it.

The one place they diverge is the background declaration. Chrome (MV3) wants a
`background.service_worker`; Firefox has no service-worker background
([bug 1573659](https://bugzil.la/1573659)) and uses an event page via
`background.scripts`. Declaring both in one manifest makes each browser warn
about the other's key, so instead the committed `manifest.json` is the Chrome
form and the release build rewrites `background` to the `scripts` form for the
Firefox zip/`.xpi` (a one-line `jq` step in each workflow) — same `sw.js`, no
warnings either way. `browser_specific_settings.gecko.id` is set because Firefox
requires an explicit add-on ID for `storage.sync` to work.

File imports have one real browser difference: Firefox closes the popup the
moment its native file dialog opens, before the picked file's `change` event
can fire, so the **File…**/**Re-import** buttons reopen the popup as a full tab
on Firefox (Chrome shows the dialog fine from the popup directly).

```
manifest.json      extension manifest (MV3, Chrome + Firefox)
share.js           pure, browser-free core: header validation + share codec + risk helpers (shared verbatim with the site)
rules.js           extension state + migration + DNR rule builder + encodeConfig (re-exports share.js)
standard-headers.js curated request-header list backing the Manual autocomplete
sw.js              background script — applies rules on install/startup/change
popup.html/css     popup shell + styles
popup/             popup ES modules: endpoint + manual + profiles + settings UI
icons/             extension icon (svg source + 16/48/128 png)
examples/          sample headers.json to try the Endpoint tab's File import
docs/              the overhead.metzner.uk site (GitHub Pages): landing + /i importer
test/              node --test suite (config round-trip, migration, catalog)
```

## Notes

- `host_permissions: <all_urls>` is required to modify headers on arbitrary dev
  hosts. Nothing is sent anywhere — rules are local to your browser. On Firefox
  this is an optional permission granted per add-on (prompted on first use, or
  via `about:addons` → **Permissions**); on Chrome it's granted at install time.
- File sources use a file picker (`<input type="file">` + `File.text()`) rather
  than a typed path, so no `file://` host permission is needed — fetching an
  arbitrary local path silently would be surprising/unsafe without it.

## License

[MIT](LICENSE)
