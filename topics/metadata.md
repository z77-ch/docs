# metadata

2027-01-02

## entry

1. `packages/kernel/shared/src/Entities/MetaData.php` — the per-page SEO entity (identity = navigationId + language)
2. `packages/kernel/core/src/Services/NavigationService.php` — `findMetaData()` is the read path (cached per id+lang)
3. `packages/module-backend/src/Ui/Controllers/Content/MetaDataController.php` — backend CRUD ("list by navigation point")

## file map

SOURCE=/packages/kernel/shared/src/Entities/MetaData.php
SOURCE=/packages/kernel/shared/src/Repositories/MetaDataRepository.php
SOURCE=/packages/kernel/shared/src/Validators/MetaDataValidator.php
SOURCE=/packages/kernel/core/src/Services/NavigationService.php
SOURCE=/packages/kernel/core/src/Services/ModuleManager.php
SOURCE=/packages/kernel/core/src/Services/LayoutManager.php
SOURCE=/packages/kernel/core/src/Controller/AbstractBaseController.php
SOURCE=/packages/kernel/shared/src/Attributes/NoIndex.php
SOURCE=/packages/kernel/shared/src/Attributes/SlugRequired.php
SOURCE=/packages/kernel/shared/src/Seo/PublicPages.php
SOURCE=/packages/kernel/shared/src/Seo/CurrentAddresses.php
SOURCE=/packages/kernel/shared/src/Seo/AddressPath.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapSource.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapSources.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapEntry.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapPublisher.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapStore.php
SOURCE=/packages/kernel/shared/src/Seo/SitemapXml.php
SOURCE=/packages/kernel/shared/src/Seo/AddressStock.php
SOURCE=/packages/kernel/shared/src/Seo/KnownAddress.php
SOURCE=/packages/kernel/shared/src/Seo/StockImport.php
SOURCE=/packages/kernel/shared/src/Seo/AddressDecisions.php
SOURCE=/packages/kernel/shared/src/Seo/AddressRedirect.php
SOURCE=/packages/kernel/shared/src/Seo/RedirectTargets.php
SOURCE=/packages/kernel/shared/src/Site/LiveDoor.php
SOURCE=/packages/module-backend/src/Ui/Controllers/Seo/SitemapController.php
SOURCE=/packages/module-backend/src/Ui/Controllers/Seo/SitemapFileController.php
SOURCE=/packages/module-backend/src/Ui/Seo/SitemapListing.php
SOURCE=/packages/module-backend/src/Ui/Seo/StockListing.php
SOURCE=/packages/module-backend/res/view/templates/Seo/SitemapController/listAction.tpl.php
SOURCE=/packages/module-backend/res/view/templates/Seo/SitemapController/stockAction.tpl.php
SOURCE=/packages/module-backend/res/view/templates/Seo/SitemapController/import.tpl.php
SOURCE=/tests/seo-area.php
SOURCE=/packages/module-frontend/src/App/Config/frontendConfig.inc.php
SOURCE=/packages/module-backend/src/Ui/Controllers/Content/MetaDataController.php
SOURCE=/packages/module-backend/src/Ui/Controllers/BackendAbstractController.php
SOURCE=/packages/module-backend/res/view/templates/Content/MetaDataController/listAction.tpl.php
SOURCE=/packages/module-backend/res/view/templates/Content/MetaDataController/edit.tpl.php
SOURCE=/packages/module-backend/res/view/templates/Content/MetaDataController/edit.help.tpl.php
SOURCE=/packages/module-backend/res/view/templates/Content/MetaDataController/confirmDelete.tpl.php
SOURCE=/packages/module-frontend/res/view/templates/partials/head/seo.tpl.php
SOURCE=/packages/module-frontend/res/view/templates/partials/head/meta.tpl.php
SOURCE=/packages/module-frontend/res/view/templates/partials/head/structured-data.tpl.php
SOURCE=/packages/module-frontend/res/view/templates/partials/head/social.tpl.php
SOURCE=/packages/kernel/core/src/Libraries/Seo/SiteIdentity.php
SOURCE=/packages/kernel/core/src/Libraries/Seo/PagePreview.php
SOURCE=/packages/kernel/core/src/Libraries/Seo/PreviewImage.php
SOURCE=/packages/kernel/core/src/Libraries/Seo/PreviewImages.php
SOURCE=/packages/module-dms/src/Seo/PreviewImages.php
SOURCE=/packages/module-dms/src/Seo/PreviewFolder.php
SOURCE=/tests/meta-preview-image.php
SOURCE=/tests/meta-preview-folder.php
SOURCE=/packages/kernel/core/src/Bootstrap.php
SOURCE=/packages/module-backend/src/Ui/Controllers/System/SystemController.php
SOURCE=/packages/module-backend/res/view/templates/partials/shell/noindex-banner.tpl.php
SOURCE=/packages/module-backend/res/view/templates/partials/head/seo.tpl.php
SOURCE=/packages/kernel/core/data/framework/seo/metadata.default.json
SOURCE=/packages/module-backend/src/App/Config/backendConfig.inc.php

RUNTIME=/skeleton/data/framework/seo/metadata.json
RUNTIME=/skeleton/var/state/seo/sitemap.json
RUNTIME=/skeleton/data/framework/seo/addresses.json
RUNTIME=/skeleton/data/framework/routing/navigation.json

## mental model

A `MetaData` record holds the SEO data (title, description, preview picture, theme color, JSON-LD) for one navigation entry in one language. Identity is the pair (`navigationId`, `language`) — there is at most one record per page+language. The **read path** is fully automatic: `AbstractBaseController::html()` resolves the current `Navigation`, calls `NavigationService::findMetaData($navId, $lang)`, and injects the result as `$metaData` into every template; the frontend `head/*` partials render it (title, meta description, theme-color, `application/ld+json`). The **write path** is the backend `MetaDataController` (group `content`, URL `/backend/content/meta-data/{action}`), a standard clean→hydrate→validate CRUD (see `entity-data-handling.md`).

- Storage is a single JSON array file (`framework/seo/metadata.json`), int `id` auto-assigned by the FileRepository — same storage shape as `Navigation` (not per-record like `Content`).
- `id` is server-controlled (no setter, hydrated via reflection). `navigationId` + `language` are settable (chosen on add) but **immutable on edit** — forced back from the loaded record so a crafted body cannot re-point or duplicate.
- `application_ld` is edited as a raw JSON textarea (mirrors `Content` blocks): `setApplicationLd()` accepts an array (from file) or a JSON string (from form); invalid JSON → empty map, the validator reports the parse error from the raw string.
- The backend list is **"by navigation point"**, scoped to **public environments** and **grouped by level-0 environment**: it enumerates routable navigation entries (canonical URL non-empty, not a ref) only for pages in a public environment, and shows the metadata status (present / missing) per page. Missing → "Anlegen", present → "Bearbeiten" / "Löschen".
- **public vs. non-public is an environment-level property** steered by a `'public' => true` flag in the view-area module's config (next to `'viewArea'`). `ModuleManager::getPublicViewAreaKeys()` reads it (subset of `getViewAreaKeys()`). SEO metadata only applies to public environments — the admin backend (`'public' => false`) is excluded entirely. A page is listed under the environment **whose layout it wears**: its own module's (view-area invariant: view-area name === module key), unless its controller's layout config names another with `layoutModule` (a public form of a module in the website's layout, [`view-layer.md`](view-layer.md) LAYOUT-MODULE-001) — then under that one. `Seo\PublicPages::areaOf()` asks `LayoutManager::layoutModuleOf()`, override-first; the list and the sitemap share it. Not listed: a page that wears the layout of a module that is not installed (it answers 404) or of an area that is not public. Nothing else goes by this: menu, switcher, statistics keep to the requested module (ADR-022 addendum 2026-12-19).
- The list's **filter bar** lists public view areas (`ModuleManager::getPublicViewAreaKeys()`, labels via `getViewAreaLabel`, ADR-022); `?env=<name>` restricts to one. Server-side filter (plain links, full-page reload) — no JS asset.
- **Editing-language mode (CONTENT-LANG-001):** the list is scoped to the active editing language — session-sticky, shared with `ContentController` via `BackendAbstractController::contentEditLanguage()` / `setContentEditLanguage()` (key `backendContentLanguage`). The per-page status (`findByNavigationAndLanguage($id, $lang)`) is read for that language; a `?language=` request param only switches it. The `be-lang-switch` banner makes the active language prominent (and the `be-lang-tag` shows it in the editor modal). The **mode is the single source of a new record's language**: the "Anlegen" link carries only `navigation_id`, `addAction` seeds the mode language, the form shows `language` read-only, and the add POST forces it from the session — so a record is never created under the wrong language. The `?env=` filter (public environment) is orthogonal URL state and is preserved across language switches (the toggle links re-append it). Not hardcoded to a default anymore; the default applies only as the session fallback (`DI::getI18n()->getDefaultLanguage()`, ADR-013, see [`i18n.md`](i18n.md)).
- **Site identity (`$site`, 2026-09-22)** — what is the same on every page of a module and therefore NOT per-page metadata: the site name (`og:site_name`, `<title>` fallback), the author (`<meta name="author">`), the Open Graph locale per language and the last fallback for the link-preview image (+ size, alt per language; the order is the next point). Declared in the module config block `site` (a project overrides `<module>Config.inc.php`); `AbstractBaseController::html()` builds a `SiteIdentity` for the request language and injects it as `$site` (an `empty()` one when the block is absent). The head partials print from `$metaData` (per page), `$site` (per module) and `$pagePreview` (the picture) only — **a missing value leaves its tag out**. The starter used to print "Max Mustermann", "Portfolio von Max Mustermann" and example.com into every page of every site that did not override `meta`/`social`, and `<title>` fell back to "Z77 Framework" on every page without metadata (a PRG target, a legal page). Example block: see the class comment of `SiteIdentity`.
- **The picture of a link preview (`$pagePreview`, META-PREVIEW-IMAGE-001, 2027-01-02)** — the first of: (1) the page's own, `previewImage` in the controller's `html()` context; (2) its metadata entry (`imageId`, `imageAlt`) in the request language, else in the default language; (3) the start page's entry, likewise; (4) `site.image`. The start page is the page the layout module's default route names (`NavigationService::findStartPage()`), no name in the code. The picture may come from the default language's record, its text never: the record's text in the request language, else the document's in that language, else no `og:image:alt`. `PagePreview` is built by `html()` and resolved on the first read; the answer to (2) and (3), «none» too, is cached until the next write of metadata, navigation, documents or folders. **The kernel knows no DMS:** `PreviewImages` is an interface, module-dms declares the one implementation (`dmsConfig['seoPreviewImages']`). It hands out a picture only when it lies in the fixed folder `<partition seo>/vorschaubilder`, is an image delivered publicly and has the folder's type with its size ([`documents.md`](documents.md)); anything else is passed over, so a deleted picture falls back silently. Without a store: no field in the window, no lookup, the tags of `site.image` byte for byte.
- Lookups cached via `DataCache` per id+lang (`NavigationService` key `['meta', $id, $lang]`); the entity is `invalidatesCache: true`, so any backend write clears APCu.
- **Site-wide crawl block (SEO-NOINDEX-001)** is a SEPARATE axis from per-page `MetaData` — a single deployment-level switch (staging / pre-launch) that keeps the WHOLE site out of search engines. Source of truth is the flag file `var/state/noindex.flag` (release-local since ADR-035 — before that it was `data/framework/seo/noindex.flag`, which is shared across release doors and could therefore not be set on staging alone) → the `SEO_NOINDEX` constant (defined in `Bootstrap::__construct()` next to `DEBUG`, see [`bootstrap.md`](bootstrap.md)). When active, the frontend `head/meta.tpl.php` emits `<meta name="robots" content="noindex, nofollow">` and the backend shows a persistent Störer (`.be-shell-banner`). Toggled via the filesystem OR the backend service panel (`SystemController::toggleNoindexAction`, clears APCu + PageCache). There is NO per-page `noindex` field on `MetaData`: a page is kept out in the code, `#[NoIndex]` on its action ([the area «SEO»](#the-area-seo)).

## rules

- When reading metadata for the current request in a template → MUST use the injected `$metaData` (resolved once in `AbstractBaseController::html()`); MUST NOT call `NavigationService::findMetaData()` again from the template.
- When a navigation entry has no metadata or the route is a convention route (no entry) → `$metaData` is `null`; head partials MUST fall back to the site identity (`$metaData?->getTitle() ?: $site->name`); MUST NOT print a fixed placeholder (a framework or person name, example.com).
- When a head tag describes the site rather than the page (author, site name, og:locale) → MUST come from the module config `site` via `$site`; a project MUST NOT override `head/meta` or `head/social` just to set these. A missing entry MUST leave the tag out.
- When a template prints the picture of a link preview (`og:image`, `twitter:image`) → MUST print `$pagePreview->image()` (`url`, `width`, `height`, `alt`; null = no tag); MUST NOT read `$site->image*` or `$metaData->getImageId()` there or resolve a document: the order page → metadata entry → start page's entry → `site.image` stands in `Libraries\Seo\PagePreview` alone — META-PREVIEW-IMAGE-001, harness `tests/meta-preview-image.php`.
- When a page without a navigation entry (a detail page) has a picture of its own → MUST pass `'previewImage' => ['url' => …, 'width' => …, 'height' => …, 'alt' => …]` in its `html()` context (only `url` is required, site-relative or absolute); MUST NOT write the context key `pagePreview`, which `html()` overwrites.
- When a `MetaData` record with an `imageId` is saved → MUST hand the store (`PagePreview::store()`) and the id stored before to `MetaDataValidator`: a changed id is judged by `PreviewImages::refusal()`, an unchanged one is not. Without a store the controller MUST force id and text back to the stored ones.
- When adding a `MetaData` record → MUST set `navigationId` to a routable navigation entry (non-empty canonical URL); `MetaDataValidator::validateNavigationId()` rejects containers/openers/refs.
- When editing a `MetaData` record → MUST treat `navigationId` + `language` as immutable: force them back from the loaded record after `mapFromArray()` (the controller does this); MUST NOT expose them as editable inputs on edit.
- When creating a second record for an existing (`navigationId`, `language`) pair → MUST be rejected; `validateNavigationId()` checks uniqueness via `MetaDataRepository::findByNavigationAndLanguage()` on add.
- When rendering `application_ld` into HTML → MUST `json_encode` the array into `<script type="application/ld+json">` (see `head/structured-data.tpl.php`); the editor stores/reads it as JSON text.
- When adding a new editable field to `MetaData` → MUST add a `#[Clean(...)]` attribute + dumb setter and a `validate{Field}()` method (see `entity-data-handling.md`); `id` stays setter-less.
- When deciding whether an environment's pages get SEO metadata → MUST steer it via the module config `'public'` flag (read through `ModuleManager::getPublicViewAreaKeys()`); MUST NOT hardcode environment/module names in the metadata controller or template.
- When code needs the pages of the public view areas, or the environment of a page → MUST ask `Seo\PublicPages` (`byArea()`, `areaOf()`); MUST NOT compare `Navigation::getModule()` with the view-area key (a page in another module's layout would be missing) and MUST NOT read the key `layoutModule` a second time.
- When a new public-facing view-area module is added → MUST set `'public' => true` in its config for its pages to appear in the metadata list; admin/internal view areas MUST set `'public' => false` (or omit it — defaults false).
- When reading the site-wide crawl-block state (frontend head, backend Störer, backend toggle) → MUST read the `SEO_NOINDEX` constant; MUST NOT re-derive it via `file_exists` in templates. When rendering the frontend `robots` meta → MUST put it in `head/meta.tpl.php` (charset/viewport/robots family), NOT `head/seo.tpl.php` (title/description/canonical).
- When a project serves one `public/` under several hostnames (release doors next / current, a staging name) → keep every host but the canonical one out of the index with the opt-in block at the end of `packages/kernel/core/public/.htaccess` (SEO-HOST-NOINDEX-001): `X-Robots-Tag: noindex, nofollow` set for every host, UNSET for the canonical host (an allowlist; `Header set … env=!VAR` and `<If>` are ignored by LiteSpeed). MUST NOT solve it in PHP or with a robots meta tag: static files never reach PHP and the page cache keys on path, not host.
- When scoping the metadata list / editor to a language → MUST use the shared editing-language mode (`BackendAbstractController::contentEditLanguage()`, session-sticky; `?language=` only switches via `setContentEditLanguage()`) exactly as `ContentController` does; a new record MUST inherit the mode language (force it on the add POST), MUST NOT expose a free language picker. The `?env=` filter MUST be preserved across language switches (re-append it in the toggle links).
- When an action's page is nothing for a search engine (thank-you, cart, checkout) → MUST carry `#[NoIndex]`; MUST NOT be kept out by a menu place, a path list or a field. An override that redeclares the action repeats the attribute (PHP does not inherit it).
- When an action answers only with a content slug (`/referenz/haus`, while the bare `/referenz` is a 404) and has a navigation entry → MUST carry `#[SlugRequired]`; otherwise the bare address is published and stays in the stock for good. MUST NOT use `#[NoIndex]` for it: that sets `noindex` on every page below. The pages below come from a `SitemapSource`.
- When a module or a project has pages without a navigation entry → MUST register a `SitemapSource`; the kernel never crawls and never guesses. `lastModified` only from a stored change date.
- When code compares, stores or prints an address of the site → MUST run it through `Seo\AddressPath::normalize()` first (one spelling per address); `display()` is for screens only.
- When code publishes a sitemap → MUST call `Seo\SitemapPublisher::publish()`; MUST NOT write `var/state/seo/sitemap.json` or a file under `public/` itself. The file is the RELEASE's (`var/state`), never shared `data/`: another release door has other code and other pages.
- When code asks «is this the live site?» → MUST ask `Site\LiveDoor`; MUST NOT compare hosts a second time, and MUST NOT decide access by it (the Host header is the client's).
- When code saves or removes a decision about an address → MUST go through `Seo\AddressDecisions` (it clears the caches and writes the log) and MUST judge the target by `Seo\RedirectTargets::has()` on the server; MUST NOT accept a typed or a foreign target.
- When a project switches public pages on and off through an entity of its OWN → that entity MUST carry `invalidatesCache: true`; otherwise the page cache keeps serving the page and its redirect waits.
- When code touches the stock of known addresses → MUST go through `Seo\AddressStock`; MUST NOT remove a row or start the file anew. Only a publish on the live door and an import add to it.

## the area «SEO»

SEO-AREA-001, rules B1, B2 and B8 of the plan. Built so far: the menu heading, the rule and its sources (stage 1), the published sitemap with its screen (stage 2), the stock and its import (stage 3), the check with its daily job, tile and mail (stage 4), the decisions and the redirect (stage 5).

**In the current set** (`Seo\CurrentAddresses::compute()`), one address per language of the view area:

| Page | Listed | Known, not listed | Not known |
|---|---|---|---|
| a navigation entry (no ref, a 4-tuple) | switched on, in a public view area, open to a guest, without `#[NoIndex]` | switched off · behind a login · `#[NoIndex]` · no public view area | its controller class or action method no longer exists · its action carries `#[SlugRequired]`: the bare address is a 404. An imported or earlier published one is «fehlt» in the check and can be given a target |
| an entry of a `SitemapSource` | `listed: true` (default) | `listed: false` | everything no source names |

The address is the page's canonical (alias, else the technical path), localised, without query. **Behind a login:** a page whose action needs more than the role `guest` is never relevant; the same lookup decides that AccessGuard sends a guest away, so there is no list of names. Such a page needs no `noindex` in the head: a crawler gets the redirect to the sign-in. An open page of such an area (the sign-in form) is out when its controller, or the base class of the area, carries `#[NoIndex]`. The backend's `/login` stands in no public view area.

An address named twice stands once, the navigation first. An address that is none (`AddressPath`) is dropped and counted per source. A source that throws fails the whole computation with `SitemapSourceException`; a partial list would look like deleted pages.

**Naming detail pages:**

```php
final class ProjectPages implements \Z77\Shared\Seo\SitemapSource
{
    public function label(): string { return 'Projekte'; }          // the word on the backend screens

    public function entries(): iterable
    {
        foreach ($this->index() as $row) {                          // an index query, not every record
            yield new SitemapEntry('/projekte/' . $row['slug'], lastModified: $row['changed']);
        }
    }
}
// override/z77/module/frontend/src/App/Config/sitemapSourcesConfig.inc.php
return [\App\Seo\ProjectPages::class];
```

The source is registered under the module whose pages it names. That module is a public view area itself, or its DEFAULT controller wears a public layout (`layoutModule`); anything else is refused at load, like a class that is no source.

**The sitemap** (`/backend/seo/sitemap/list`, ADMIN; harness `tests/seo-area.php` section B):

| What | How |
|---|---|
| «Sitemap erstellen» | `SitemapPublisher::publish()` in the request, never as a job (the reason: [`jobs.md`](jobs.md) `## rules`); writes `var/state/seo/sitemap.json`: when, who, the entries |
| `/sitemap.xml` | the published sitemap; a release that has published none answers the current set, computed once in five minutes and kept in its own `var/cache/seo/computed-sitemap.json` (`Seo\ComputedSitemap`), with APCu or without; nothing counts as published. When a source throws there, 503 with `Retry-After`: a crawler keeps what it knows and comes back. Absolute addresses with `canonicalBaseUrl`, `xhtml:link` per language plus `x-default` = the default language, `lastmod` only where a source knows it |
| `/robots.txt` | allows everything and names the sitemap |
| without `canonicalBaseUrl` | publishing is refused, `/sitemap.xml` is a 404, `/robots.txt` has no `Sitemap:` line |
| a source that throws | publishing is refused and names the source's `label()`; the published sitemap stays |
| more than 50 000 addresses | publishing is refused (the protocol's limit for one file) |
| a file of the project in `public/` | wins: the web server serves it before PHP is asked |
| a release door that is not live | everything works; the toolbar says «Vorschau-Stand» (`LiveDoor`) |

**The stock** (tab «Bestand», `/backend/seo/sitemap/stock`; harness section C), `data/framework/seo/addresses.json`, shared by all release doors, in the backup:

| What | How |
|---|---|
| a row | keyed by the address: `origin` (`sitemap` / `import`, how it came in first), `first_seen`, `last_listed` (the last live publish, null = never). Keys a later stage adds survive every write |
| added by «Sitemap erstellen» | on the live door only, BEFORE the sitemap is stored: an unreadable stock stops the publish |
| added by «Importieren …» | on every door: a `sitemap.xml` of the site before, one file per import |
| removed | never |

**The import** (`Seo\StockImport`): the server fetches nothing and keeps no file. 2 MB, 20 000 addresses, read as a stream; a DOCTYPE, a sitemap index, a file broken off half way and a file that names several hosts are refused as a whole. The one host may be any (`www.` and the scheme do not matter), `canonicalBaseUrl` is not asked: a relaunch brings the addresses of a website with another name. «Prüfen» names it, a person decides, only the paths are stored. Single addresses are refused with a reason: credentials or a port («mit Anmeldung oder Port»), a query («mit Abfrage»), anything `AddressPath` refuses («ungültige Zeichen»). «Prüfen» writes nothing; «Importieren» writes only the file that was checked (SHA-256).

**The check** (`/backend/seo/address-check/list`, ADMIN; harness section D): `Seo\AddressCheck` looks every address of the stock up in the current set. No request is made, the router is not asked. The result is `var/state/seo/check.json` of the release: the finding per address, no history. The decisions are read beside it, so a decision shows at once.

| Found | Without a decision | With a decision |
|---|---|---|
| listed | in der Sitemap | wieder vorhanden (the decision is idle) |
| known, not listed | erreichbar, nicht in der Sitemap (a hint, no action) | wieder vorhanden |
| not known | **fehlt** | weitergeleitet, or **Ziel fehlt** when no address on the way is listed; 404 |
| not in the result | nicht geprüft (came in after the check) | as decided |

Bold = «zu entscheiden»: what the tab opens on, what the tile, the step box and the mail count.

**The same page under another address** is that page (`AddressSet::$spellings`): `/` and the start page, a second active alias, the technical path, the default language with its prefix (`/de/kontakt`), the canonical words behind a prefix (`/fr/kontakt`). An old sitemap is full of them, and each of them answers.

| It runs | By |
|---|---|
| after «Sitemap erstellen» and after «Importieren» | the same call |
| «Prüfen» | a POST in the request, on every door; never mails |
| once a day, live site only | the job `seo-refresh` (`daily@04:20`, [`jobs.md`](jobs.md)): publish, check, mail |

**The guard of the job:** more than half the addresses of the published sitemap gone → it does not publish; check and mail still run, the sitemap screen says «Nicht automatisch erstellt …», the button publishes all the same.

**The mail** «Adressen ohne Ziel» (form key `seoCheck`, Service › E-Mail, no recipient as shipped = no mail): what needs a decision and was not named before. The mark `mailed_at` lies on the stock row, shared by all doors; it goes when the address needs no decision any more. Fifty addresses of each kind are named, the rest counted.

**The decisions** (windows «Adresse» and «Ziel wählen», the bar above «Abweichungen», the tab «Entschieden» `/backend/seo/address-check/decided`; harness section E), `data/framework/seo/decisions.json`, shared by all release doors, keyed by the address: `target` (null = «404»), `decided_by`, `decided_at`.

| What | How |
|---|---|
| who can be decided | an address of the stock that needs a decision, or has one. A page that answers has no action |
| the target | an address the current set lists AND the sitemap of this release holds (`RedirectTargets`); judged again on every POST. A page built after the last «Sitemap erstellen» is no target yet |
| «Vorschlag übernehmen» | each ticked address gets its own proposal, computed on the server; what has none is skipped and counted in the message |
| a target that leads back to the address | refused, judged under the write lock over the decisions as they stand then (`AddressDecisions::save()`), so two doors cannot close a loop in the same moment |
| a row nobody can read | counts as no decision about its own address only; every check names it in the error log, a 404 writes nothing |
| the log | one line per decision, change and removal in `logs/seo-decisions-YYYY-MM.jsonl` (`at`, `by`, `address`, `decision`: `redirect` / `gone` / `removed`, `target`); nothing deletes these files |

**The redirect** (`Seo\AddressRedirect`, asked by `ExceptionHandler::handle()`, [`routing.md`](routing.md) «error pages»): only a GET or HEAD in page mode that found no page (404, or the 400 of an unknown language prefix) is looked up. 301, the query carried over, `Cache-Control: max-age=86400`. A living page always wins. A target that is gone but was redirected itself is followed, at most five steps; a loop, or a target the sitemap of the answering release does not hold, leaves the 404. The target must be an own address in its one spelling (`AddressPath`) and not the address asked for, whatever the two files hold. The file is read and decoded on every such request (measured: 1000 decisions 0.8 ms, 5000 decisions 3.3 ms), one object is built, the sitemap is read only behind a decision; whatever fails there leaves the 404 and one line in the error log.

**Reserved context key:** `noIndex` is written by `AbstractBaseController::html()` after the action's context. The frontend's `head/meta` prints `noindex`, or the stronger `noindex, nofollow` of the site-wide block and the content preview. The member area's `head/meta` always prints `noindex, nofollow`.

**Upgrade notes** (existing installations, seeds are add-only, ADR-050):

1. The group «SEO» lands at the END of «Webseiten», «Metadaten» stays where it is. Webseiten › Navigation: drag the group before «Navigation», drag «Metadaten» into it.
2. A project that overrides `partials/head/meta` adds the `$noIndex` line of the framework's file.
3. A project that overrides the starter's `IndexController` puts `#[NoIndex]` on its `thanksAction()`, and on its own cart, checkout and thank-you actions.
4. A project with its own `public/sitemap.xml` or `public/robots.txt` keeps being served from there. Delete the file to get the framework's answer.
5. `canonicalBaseUrl` in `config/client/systemConfig.inc.php` must be the live address; the sitemap is made of it.
6. «Sitemap» is appended to the group «SEO» by the navigation seeds; press «Sitemap erstellen» once after the deploy. On the live site this also starts the stock.
7. The menu entry «Check» is appended to the group «SEO» by the navigation seeds. The job «SEO: Sitemap und Check» is seeded switched on: it publishes the sitemap every night without anybody pressing a button.
8. The mail needs a recipient: Service › E-Mail, «seoCheck». A project with its own `emailConfig` copies the entry `seoCheck` first; without it the job runs and mails nothing.
9. An old site is replaced: import its `sitemap.xml` under «Bestand» before the switch, best on the staging door; the host in the file may differ from `canonicalBaseUrl`. Decide there too: a redirect acts on the live site as soon as live has no page at the address and its sitemap holds the target.
10. Redirects of the project itself (its `.htaccess`, a controller) run earlier and keep working. To move them over: import the old addresses, decide them, delete the own code.
11. A project's own entity that switches public pages carries `invalidatesCache: true`, see `## rules`.
12. A project with its own `ExceptionHandler` gets no redirects until it takes the framework's `handle()`.
13. An action with a navigation entry that answers only with a slug gets `#[SlugRequired]` (`Z77\Shared\Attributes\SlugRequired`), in `override/` too: `#[SlugRequired] protected function detailAction(): HtmlResponse`, reached as `/referenz/haus`, never as `/referenz`. To find them: every alias with `accepts_slugs` whose bare address answers 404. If the bare address was published before, press «Sitemap erstellen» again and decide the address under «Check» (a target or «404»), it does not leave the stock.

## see also

- [`i18n.md`](i18n.md) — the central language policy (`defaultLanguage`, `languages`) this controller reads via `DI::getI18n()`; multi-language picker prerequisite
- [`navigation.md`](navigation.md) — `NavigationService::findMetaData()`, the `MetaData` entity field list, and the `$metaData` template-context contract live there
- [`entity-data-handling.md`](entity-data-handling.md) — the clean→hydrate→validate CRUD pattern `MetaDataController` follows
- [`view-layer.md`](view-layer.md) — `layoutModule`: a page in another module's layout prints that layout's head partials, so its metadata and that module's site identity
- [`documents.md`](documents.md) — the fixed folder, the image type and the picker behind «Vorschaubild»
- [`content.md`](content.md) — closest CRUD sibling: identity = (slug, language), raw-JSON textarea editor, reload-on-save

## known issues

- **META-PREVIEW-IMAGE-001 — the preview picture of a page, chosen in the metadata window — built 2027-01-02** (owner order and decisions of the same day; plan with its «as built» [`../03-development/meta-preview-image-bauplan.md`](../03-development/meta-preview-image-bauplan.md)). Harnesses `tests/meta-preview-image.php` (record, start page, order, cache, without a store, and the real window, picker and website with module-dms) and `tests/meta-preview-folder.php` (folder, type, guard, picker). **Not seen in a browser, and no platform's real link preview was looked at.** Limits, as built:
  - Nothing tells a person who deletes a picture in the Drive which pages use it; those pages then show the start page's picture, the window shows the field's «missing» state.
  - A page's description of the picture stays in the record when the picture is removed, and is not printed then.
  - An imported record brings the document number of another installation (`image_id`): the importer cannot leave a field out (`ImportDescriptor` takes every property), so the import's help says to choose the picture again. The page prints a wrong picture of the preview folder at worst, never one of another folder.
  - A project that overrides `head/social` prints the config picture only until it takes `$pagePreview`; one that overrides `dmsConfig.inc.php` as a whole has no field until it adds `seoPreviewImages`.
- **META-LAYOUT-001 — a page in another module's layout was missing from the list — resolved 2026-12-19 (owner decision).** The list grouped by `Navigation::getModule()`, and a module such as module-newsletter is no view area: its form in the website's layout could get no title and no description. The render side needed no change — `AbstractBaseController::html()` looks the record up by navigation id, whatever the module. Two limits remain: the metadata hangs on the navigation entry of the exact action, so a further page of the same controller (a thank-you page) needs an entry of its own; and the row's name is `t('nav.<action>')` like every row's, so the module or the project ships that key. Harness: `tests/layout-module.php` section F.
- **List showed the raw page identifier, not the localized name — resolved 2026-06-13.** The `be-tree__name` span rendered `$page->getName()` (the canonical/default identifier, e.g. `Home`), violating the navigation-display convention. It now uses `t('nav.' . $page->getAction(), [], $editLanguage)` — the same `nav.<action>` key the frontend header uses (see [`translation.md`](translation.md) rule "rendering a navigation entry's display name"), resolved to the **active editing language** so the name follows the DE/FR/EN switch (e.g. `Home` → `Accueil`). A page whose action has no `nav.<action>` key falls back to the default language, then to the action string — add the key via the backend translation tool.
- **Language switch in the list never moved off DE — resolved 2026-06-13.** The list passed the active editing language to the template under context key `language`, but `AbstractBaseController::html()` unconditionally injects `$context['language'] = DI::getRequest()->getLanguage()` (the render/request language) into every template — for backend routes always the default `de` (no `/fr/` prefix). So the template's `$language` was always `de` and the `be-lang-switch` highlighted DE regardless of `?language=`. Fixed by passing the editing language under key `editLanguage` (and using `$editLanguage` in the template), exactly as `ContentController` already does — `editLanguage` does not collide with the injected key. **Footgun:** `html()` silently overwrites the reserved context keys `navigationService`, `language`, `navigation`, `metaData`, `seo`, `site`, `pagePreview`, `csrfToken`, `languageSwitch`, `clientI18n`, `_flashes`, `_messages` (and `helpBlock` / `helpInToolbar` when a help is attached) — controllers must not use these as their own context keys.
- **Backend metadata per language — resolved 2026-06-06 (CONTENT-LANG-001).** The metadata list was hard-wired to `DEFAULT_LANGUAGE`. It now adopts the shared editing-language mode (see mental model "Editing-language mode" + the `MetaDataController` change): the list is scoped to the session-sticky editing language, the `be-lang-switch` banner switches it (`?language=`, preserving `?env=`), and a new record inherits the mode language (read-only field, forced server-side). Same mechanism as `ContentController` (see [`content.md`](content.md)). Entity + form already carried `language` — no data-model change.

- **SEO-NOINDEX-001 — site-wide crawl block — resolved 2026-07-14 (v1).** A deployment-level switch keeping the WHOLE site out of search engines (staging / pre-launch), distinct from per-page `MetaData`. Mirrors the `DEBUG` flag mechanism plus the weak-password nag philosophy (see [`security.md`](security.md) "allow but nag — usability without a forgotten-flag footgun"). Built: (1) flag file `var/state/noindex.flag` (path per ADR-035 since 2026-09-01; originally `data/framework/seo/noindex.flag`) → constant `SEO_NOINDEX` in `Bootstrap::__construct()` ([`bootstrap.md`](bootstrap.md)); (2) frontend `head/meta.tpl.php` conditionally emits `<meta name="robots" content="noindex, nofollow">` (NOT `seo.tpl.php`); (3) backend toggle `SystemController::toggleNoindexAction` (POST `/backend/system/system/toggle-noindex`, clears APCu + PageCache) + a service-panel row + `system/cache.js` binding (live-updates the indicator AND the banner); (4) the **Störer** — a large white-on-danger, full-width, NON-dismissible banner (`partials/shell/noindex-banner.tpl.php` + `.be-shell-banner`, [`css-backend.md`](css-backend.md)) rendered at the top of the shell via the `noindexBanner` body slot; always in the DOM (guest-guarded), `hidden` reflects the flag so the toggle shows/hides it live. The nag fires on the ACTIVE (blocked) state — a live site left on `noindex` is the dangerous-if-forgotten direction. Assets deployed to `skeleton/public` (ADR-024, seed-once). v2 (header + robots.txt + installer seeding) is pending below.
- **SEO-HOST-NOINDEX-001 — non-canonical hosts in the index — resolved 2026-12-07 (opt-in template).** Every release door and staging name of a project answers with the same pages as the canonical host. Solved first in a client project's `public/.htaccess` (2026-09-22, measured on a LiteSpeed host with five hostnames: canonical host, pages / images / PDFs without the header; every other host with `noindex, nofollow`, PDFs included), now shipped commented out at the end of the framework's `public/.htaccess`: uncomment and name the host of `canonicalBaseUrl`. A framework variant in PHP («host ≠ canonical → noindex», a second key such as `indexBaseUrl`) was discussed then and NOT built: PHP does not see static files, the page cache does not know the host, and a second key could drift from the canonical. Non-canonical PAGES (a technical path, a query string) are a different case: they get `rel=canonical` to the alias path, never `noindex` — a per-page `noindex` does not exist (NAV-META-SLUG-001). The installer publishes the changed `.htaccess` silently only where the project's copy is untouched (ADR-046); an edited copy is offered, not overwritten.

- **SEO-AREA-001 — limits of the rule as built** (2027-01-02, harness `tests/seo-area.php`):
  - **Member pages can be listed** — resolved 2027-01-02: a page a guest may not open is out by rule (`AuthService::requiredRole()`, the rule AccessGuard applies), and module-member's base controller carries `#[NoIndex]` for its open forms (sign-in, registration), whose head always said so. A project's controller in the member area that does not extend `AbstractMemberController` marks itself.
  - An action that needs a slug and carries no `#[SlugRequired]` is listed with its bare address; nothing notices. `accepts_slugs` alone does not tell, a list page with detail pages below it has it too.
  - An action that answers 404 in one language only (a content document in German alone) is listed in every language; its module registers a source with `languages`.
  - The check calls a page missing that answers although no source names it (a detail page without a `SitemapSource`). Nothing breaks: a living page always wins over a decision. The cure is a source.
  - A source of a module without a layout of its own is placed by that module's DEFAULT controller. A module whose default controller is not public registers its source under the website's module instead.

- **SEO-SITEMAP-001 — `sitemap.xml` and `robots.txt`** — resolved 2027-01-02 (stage 2 of SEO-AREA-001; reported 2026-12-09 by a project's migration). Don't assume: (1) another XML may go out this way: `/sitemap.xml` is `application/xml; charset=utf-8` through `SitemapResponse`, the one named exception of the delivery rule ([`security.md`](security.md) `## rules`, SEO-SITEMAP-TYPE-001, resolved 2027-01-02); any other inline XML stays `text/plain`. (2) `/sitemap.xml` is as fresh as the site: it is as fresh as the last «Sitemap erstellen». On the live site the job does it every night. (3) Under DEBUG the live host counts as not live and shows «Vorschau-Stand» too.

- **SEO-AREA-001 — the stock as built** (2027-01-02). Don't assume: (1) it is a file entity: it is ONE file keyed by address, because a collection save searches every row for every row (measured: 5000 rows 0.6 s, growing with the square) and each publish touches them all. The data import between installations (ADR-032) therefore does not offer it. (2) an address it holds is missing because the page is called differently: see «The same page under another address» above.

- **SEO-AREA-001 — the decisions as built** (2027-01-02). Don't assume: (1) they are a file entity: one file keyed by address, for the reason of the stock, so the data import between installations (ADR-032) does not offer them. (2) the entry «Ziel fehlt» waits for the next check: the redirect itself is judged on every request, the list only by the check. (3) the confirm of «Entscheidung entfernen …» is exact: it says «nach dem nächsten Check» as on the board, the address is back at once. (4) an old picture address embedded in a page is redirected: that request is no page view and keeps its 404. (5) another door's page cache hides a redirect: an address switched off is a 404 before the page cache is asked, and a page with slugs is never cached. What is left is the general gap CACHE-PAGE-DOORS-001 ([`cache.md`](cache.md)). (6) the decisions are kept in APCu: they are read from the file, see «The redirect».

## pending

- **META-PREVIEW-IMAGE-001 — the owner's look is owed** (built, see `## known issues`): the window and the picker in a browser, a real link preview in a messenger, and the points the plan settled for him — the Drive names «SEO» and `vorschaubilder`, JPG quality 80, the default language's picture where a language has none, no mark in the metadata list, no JSON-LD `primaryImageOfPage`, the silent fallback of a deleted picture. Check list: plan §7. Later, not ordered: «used by the metadata of …» in the Drive before a delete; a health line for stored ids that are no longer served.
- **SEO-NOINDEX-001 v2 — per-view-area scoping (decided direction, design open).** v1 is one site-wide switch. v2 blocks each public view area individually, steered per module like `'public' => true` (`ModuleManager::getPublicViewAreaKeys()`, ADR-022); `SEO_NOINDEX` stays the coarse global override; `head/meta.tpl.php` decides from the current request's view area; the backend Störer names the blocked areas. Open (owner): where the per-area state lives — a deploy-controlled but invisible config flag, or a runtime toggle per area that keeps the Störer safeguard.
- **SEO-NOINDEX-001 v2 — stronger staging riegel (later).** Add `X-Robots-Tag: noindex` (covers non-HTML too) and a `robots.txt` `Disallow: /` while the (per-area) block is active — v1's meta tag is only seen once a page is crawled. Optional: seed the initial flag from `composer.json` `extra` on a fresh install (convenience only; the Störer is the forgotten-flag safeguard).
- **Structured JSON-LD editor** — `application_ld` is a raw JSON textarea (v1). A schema-aware editor (like the content block editor) is a possible later improvement.
- **META-LIST-STANDARD-001 — the metadata list as a standard list** (owner 2027-01-02, on board SEO-1: «der Baum bleibt vorerst»): the list stays the v1 hub tree per public view area when the screen moves under «SEO»; its migration to a standard list (columns, column search, the row action as the state icon) is its own later job with its own board, not part of SEO-AREA-001.
- **SEO-AREA-001 — the backend area «SEO»: Metadaten, Sitemap, Check** (owner order 2027-01-02; plan [`../03-development/seo-area-bauplan.md`](../03-development/seo-area-bauplan.md)). **Built: stage 1** (the heading and the rule) **, stage 2** (the sitemap, its screen, `/sitemap.xml`, `/robots.txt`) **, stage 3** (the stock, its tab, the import) **, stage 4** (the check, the daily job, the tile, the mail) **and stage 5** (the decisions and the 301). Owed: the owner's look in a browser (plan, manual check list) and his approval of the ADR-005 addendum. A menu heading «SEO» with this screen (moved in the menu only — its address `/backend/content/meta-data/…` stays), «Sitemap» (publishes the relevant pages as a snapshot, served as `/sitemap.xml`; every published address enters a stock that never loses one) and «Check» (compares the stock with what the site would publish now; per missing address a person picks a target for a 301 or decides «404»). Decided by the owner 2027-01-02 (plan §15): a group inside «Webseiten»; kept out in code only; the check once a day and by the button; a start stock from an uploaded `sitemap.xml`; a mail to the administrator when there is new work (recipient: a new `seoCheck` entry of Service › E-Mail); no 410; own listed targets only; ADMIN only; no preview check on staging — instead every button works on every release door: the stock and the decisions are shared, the published sitemap and the check result belong to the release that made them (`var/state/seo/`), and only the live door adds built addresses to the stock, runs the daily job and mails (plan §4.0, rule B7). Five stages. The boards SEO-1/2/3 are drawn, checked and accepted by the owner (2027-01-02); the base rules B1–B8 and both consequences of the door rule are confirmed by him; no question is open. A builder follows the boards (plan §9). Decided on the boards: this list stays the hub tree for now. Where it touches META-PREVIEW-IMAGE-001: plan §12.
