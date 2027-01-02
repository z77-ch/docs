# Bauplan — the backend area «SEO»: Metadaten, Sitemap, Check

**Status:** plan of 2027-01-02. All five stages built 2027-01-02 (§17 «as built»). Ordered by the owner 2027-01-02 («Einen
neuen Navigations-Überbegriff SEO, darin steht dann Metadaten und Sitemap und Check. Sitemap erstellt
die Sitemap und Check vergleicht bestehende Links mit der Sitemap, Abweichungen werden gezeigt und man
wählt ein Ziel oder entscheidet 404.»). Recorded in [`metadata.md`](../topics/metadata.md) →
`## pending` → SEO-AREA-001, and in [`routing.md`](../topics/routing.md),
[`navigation.md`](../topics/navigation.md), [`jobs.md`](../topics/jobs.md),
[`css-backend.md`](../topics/css-backend.md).
**Decided by the owner 2027-01-02** (his answers to Q1–Q9 and a walk through a real project case; §15):
«SEO» is a group inside «Webseiten»; a page is kept out in code only; the check runs once a day and by
the button; a start stock is imported from an uploaded `sitemap.xml`; the administrator gets a mail when
there is new work; no 410; a target is an own listed address; ADMIN only; no preview check on staging,
now or later; **«SEO muss auf next voll bedienbar sein»** — the rule for the release doors is §4.0.
**The boards exist.** SEO-1 «Menü und Metadaten», SEO-2 «Sitemap» and SEO-3 «Check» are drawn on the
developer canvas, were checked item by item against `backend-screen.md` by an independent agent and
accepted by the owner on 2027-01-02. **The builder follows the boards; where this plan and a board
differ, the board wins and the plan is corrected.** §9 is written from them.
**Base:** rebased onto main at `11fdf97a`, which holds META-PREVIEW-IMAGE-001 as built (§12). A builder
starts from main.
**Closes, once built:** SEO-SITEMAP-001 (no `sitemap.xml` / `robots.txt`) and the redirect-map half of
ROUTE-REDIRECT-001.
**Touches** the parallel plan `meta-preview-image-bauplan.md` (branch `meta-preview-plan`): see §12.
**Read in the code for this plan** (main at `dcf62496`): `Request`, `Bootstrap::pullUp()`,
`Dispatcher`, `ExceptionHandler`, `RedirectResponse`, `AbstractBaseController` (canonical, hreflang),
`SeoLinks`, `ModuleManager` (reserved routes, jobs, public view areas, config extensions),
`MetaDataController` and its templates, `backendConfig`, `frontendConfig`, `dmsConfig`, the navigation
seeds and `Install::seedNavigation()`, `ProjectChecks`, `DashboardContributor`, `LocalPath`,
`MailDoor`, `FileStorage`, `FormLog`, `public/.htaccess`, `.releases/`, `tests/groups.php`.
Paths below are relative to `packages/` unless they start with `docs/`, `tests/` or `.releases/`.

---

## 0. The order in the owner's words

- «Jede aufrufbare relevante Seite (Dankeseite ist keine relevante Seite), also Seiten mit Google
  wichtigem Inhalt, sind am besten in der sitemap.xml protokolliert. Von Zeit zu Zeit wird ein Check
  durchgeführt. Links, die nicht mehr existieren, werden umgeleitet.»
- Against «redirect when something is changed in the backend»: «Stimmt nicht. Der Entwickler erstellt
  einen Controller oder ändert ihn, die Projektseiten sind plötzlich weg, das ist keine Backend-Arbeit.
  Es muss einen eingefrorenen Zustand geben, der von Zeit zu Zeit kontrolliert wird.»
- The case that raised it: a project moved an old live site onto the framework. 11 of its 60 addresses
  answer 404 on the new site (detail pages that were switched off, an old URL shape). It keeps its
  redirects in project code today and would like to start the stock from the old site's sitemap.

---

## 1. What exists today

| Thing | State | Where |
|---|---|---|
| `sitemap.xml` | not generated, not served. The only trace: `Request::isForAsset()` names «a sitemap» as a machine-read file, so a missing one answers one short sentence instead of a page | `kernel/core/src/Http/Request.php:578-588` |
| `robots.txt` | not generated; no file in `kernel/core/public/`. The only `robots` output is the meta tag of the site-wide block `SEO_NOINDEX` and `X-Robots-Tag: noindex` on every error answer | `module-frontend/res/view/templates/partials/head/meta.tpl.php:6`, `kernel/core/src/Exception/ExceptionHandler.php:167` |
| A page kept out of the index | does not exist per page: «There is NO per-page `noindex` field on `MetaData`» | `docs/topics/metadata.md` mental model, NAV-META-SLUG-001 in `navigation.md` |
| Canonical and hreflang | built per request from the current navigation entry's alias plus slugs, for every language the layout's module offers, absolute with `CANONICAL_BASE_URL` | `kernel/core/src/Controller/AbstractBaseController.php:272-288` (`currentCanonicalPath()`), `:336-` (`buildSeoLinks()`), `kernel/core/src/Libraries/Seo/SeoLinks.php` |
| Redirects in PHP | two, both routing: 301 to the localized form of an alias, 302 for the language session. No redirect map | `kernel/core/src/Bootstrap.php:321-327`, `kernel/core/src/Http/Request.php:255`, `kernel/core/src/Routing/Dispatcher.php:112-124` |
| Redirects in the web server | `www` → bare host and `http` → `https`, both 301 | `kernel/core/public/.htaccess:11-16` |
| What a project can do for an old address today | only outside the framework: its own controller or an own `.htaccess` block (ROUTE-REDIRECT-001) | `docs/topics/routing.md` `## pending` |
| What a 404 is | `NotFoundException` / `FileNotFoundException` from routing (caught in `Bootstrap`) or from an action (caught in `Dispatcher`), both answered by ONE method | `kernel/core/src/Bootstrap.php:328-334`, `kernel/core/src/Routing/Dispatcher.php:143-145`, `kernel/core/src/Exception/ExceptionHandler.php:28-86` |
| An unknown two-letter first segment (`/en/…` on a site without `en`) | 400, not 404 (`InvalidRouteException`) | `docs/topics/routing.md` «language extraction» |
| «Metadaten» in the menu | seed entry `metadaten`, child of the root area `webseiten`, route `backend/content/meta-data/list` | `kernel/core/data/framework/routing/navigation.d/kernel.json:29-39` |
| The metadata screen | `MetaDataController`, group `content`, role ADMIN (the module role, no entry lowers it), a v1 hub tree grouped by public view area, action cell empty | `module-backend/src/Ui/Controllers/Content/MetaDataController.php`, `module-backend/src/App/Config/backendConfig.inc.php:56`, `:164-176` |
| Which pages the metadata list shows | routable navigation entries (no ref, a 4-tuple) whose layout module is a public view area | `MetaDataController.php:77-80`, `:131-144`; `kernel/core/src/Services/ModuleManager.php:163` |
| Seeds in an existing installation | add-only: an entry the installation holds (by key, then route) is never changed or moved | `kernel/core/src/Installer/Install.php:1842-1875`, ADR-050 §3 |
| Recurring work | jobs: a module's `jobs` config key, run by `vendor/bin/z77-run` from cron once a minute, screen Service › Jobs. There is no generic CLI command registry; the `bin/` scripts are fixed files | `kernel/core/src/Services/ModuleManager.php:407`, `kernel/composer.json:26-31`, `docs/topics/jobs.md` |
| A deploy hook into the application | none. `.releases/switch.php` proves the switch and stops there | `.releases/switch.php` |
| Classes a module or a project registers | a config key with a list of classes plus the extension file `App/Config/<key>Config.inc.php`, read override-first | `kernel/shared/src/ProjectHealth/ProjectChecks.php:20-70`, `ModuleManager.php:548` |
| Shared vs release-local state | `data/` is ONE store behind every release door; `var/cache` and `var/state` belong to the release | ADR-035, `docs/01-handbook/release-structure.md` |

---

## 2. The model on one page

- **An address** is a path of this site as a visitor types it: language prefix included, no host, no
  query, no trailing slash (`/`, `/leistungen`, `/fr/projets/maison-au-lac`). One function,
  `AddressPath::normalize()`, is used by the builder, the import, the stock, the rules and the 404 path.
- **The current set** is computed, never crawled: the relevant navigation pages (§3) plus what the
  registered sources name. Each address carries where it comes from.
- **The sitemap** is the current set, published: a snapshot that belongs to the RELEASE that built it
  (`var/state/seo/sitemap.json`), served as `/sitemap.xml` by PHP. «Sitemap erstellen» computes and
  publishes.
- **The stock** («Bestand») is the frozen state, shared by every release: every address the LIVE site
  ever published in its sitemap, plus imported ones. An address enters at a publish on the live door or
  at an import. Nothing ever leaves it.
- **The check** computes the current set again and compares the stock with it. An address of the stock
  that is no longer in the current set is a deviation. Its result belongs to the release that ran it.
- **The doors** (§4.0): every button works on every door. Stock and decisions are one shared truth;
  sitemap and check result travel with their release.
- **A decision** belongs to one address of the stock: «Weiterleiten nach <a current address>» or «404».
  No decision = the address stays in the list of deviations and answers 404 as before.
- **The redirect** is applied by the kernel at the one place where a request ends without a page, so a
  living page can never be shadowed.

Classes (all new, in the kernel, namespace `Z77\Shared\Seo`):

| Class | Job |
|---|---|
| `AddressPath` | normalises and validates an address (built on `Z77\Shared\Security\LocalPath`, `kernel/shared/src/Security/LocalPath.php:27`) |
| `PublicPages` | the navigation pages of public view areas, taken OUT of `MetaDataController::listAction()` / `viewAreaOf()` so the metadata list and the sitemap share one rule (Key Rule 9) |
| `SitemapSource` (interface), `SitemapEntry` | what a module or a project registers for pages without a navigation entry (§3.2) |
| `SitemapSources` | the loader, a copy of the `ProjectChecks` pattern: config key `sitemapSources` plus the extension file |
| `CurrentAddresses` | computes the current set: `PublicPages` + sources, localised, validated, de-duplicated |
| `SitemapStore` | reads and writes the published snapshot through `FileStorage` |
| `AddressStock` | the stock: add at publish and import, state after a check |
| `AddressCheck` | compares, stores state and the run's result |
| `AddressDecisions` | the decisions; `targetFor(path)` for the 404 path |
| `SitemapXml` | writes the XML of a snapshot |

---

## 3. «Relevant page» — the rule

**An address is in the sitemap when it is reachable by its public address in a public view area and
nothing declares it as not indexable.** Spelled out:

### 3.1 Pages with a navigation entry

A navigation entry gives one address per language when ALL of these hold:

1. it is a page: no ref, a routing target (`getRef() === null`, `getCanonicalUrl() !== ''`);
2. it is switched on (`isActive()`); a switched-off entry keeps answering, but is not relevant;
3. it wears the layout of a view area with `'public' => true` (`LayoutManager::layoutModuleOf()`, the
   rule of `metadata.md`), so the backend, the login and a module without a public layout are out;
4. a guest may open it (`AuthService::requiredRole()` gives `guest`), and neither its action nor its
   controller class carries `#[NoIndex]` (§3.3), nor its action `#[SlugRequired]` (it answers only with a
   slug, the bare address is a 404; §3.3);
5. the language is one its layout module offers (`ModuleManager::getModuleLanguages()`, `:267`), and
   valid in the i18n whitelist.

The address is `localizedUrl(NavigationService::urlFor($entry), $language)`: the alias when the entry
has one, else the technical path. That is the same address the page prints as its canonical, so sitemap
and canonical cannot disagree.

### 3.2 Pages without a navigation entry — a source, never a crawl

A controller's detail pages (projects, news, shop items) have no entry; only their module knows them.
It registers a source:

```php
namespace Z77\Shared\Seo;

interface SitemapSource
{
    /** The word for these pages on the screens, German: `Projekte` (column «Quelle», board SEO-2). */
    public function label(): string;

    /**
     * The detail pages of this module that exist now. Answered from an index query, not by
     * loading every record: the backend calls this inside a request.
     *
     * @return iterable<SitemapEntry>
     */
    public function entries(): iterable;
}

final class SitemapEntry
{
    public function __construct(
        /** Default-language path as the page prints its canonical: alias plus slugs, `/projekte/haus-am-see`. */
        public readonly string $path,
        /** Languages the page exists in; null = every language of its view area. */
        public readonly ?array $languages = null,
        /** Only when the source KNOWS it (a stored change date). Never «now», never a guess. */
        public readonly ?\DateTimeImmutable $lastModified = null,
        /** false = the page answers, but is not relevant (a sold item kept online). */
        public readonly bool $listed = true,
    ) {}
}
```

- **Declared** like `projectChecks` / `dashboard`: `'sitemapSources' => [ProjectPages::class]` in the
  module config, or for a project the extension file
  `override/z77/module/<module>/src/App/Config/sitemapSourcesConfig.inc.php` returning a list of
  classes. No-argument constructor. Read by `SitemapSources::fromModules()`.
- **The builder localises**: the path is the default-language form; `localizedUrl()` gives the other
  languages (only the alias part is translated, a slug passes as it is, ROUTE-ALIAS-002).
- **The builder validates** every path (`AddressPath`); an invalid one is dropped and named on the
  sitemap screen («1 Adresse von ProjectPages ungültig»). A source that throws fails the build; the
  published sitemap stays as it was.
- **The view area** of a source's entry is the source's module when that is a public view area, else the
  module whose layout its default controller wears; neither public → refused at load time (fail-fast, as a
  duplicate job key).
- `listed: false` is what lets the check tell «answers, not relevant» from «gone» for detail pages
  without asking the router (§6.1).

### 3.3 Keeping a page out — one source

The thank-you page, a cart, a checkout are facts of the CODE: the developer who writes the action knows
it is not a page for a search engine. The declaration therefore sits on the action, like `#[Stateless]`
or `#[Csrf]`:

```php
#[NoIndex]
protected function thanksAction(): HtmlResponse { … }
```

`Z77\Shared\Attributes\NoIndex`. Two effects, one source:

1. the page prints `<meta name="robots" content="noindex">` (the head partial
   `head/meta.tpl.php`, where `SEO_NOINDEX` is printed today; the flag arrives as a reserved context
   key written by `AbstractBaseController::html()`);
2. `PublicPages` leaves every navigation entry of that action out of the sitemap.

This also closes half of NAV-META-SLUG-001 («a convention-routed thank-you page cannot be given
`noindex`»). The starter's `IndexController::thanksAction()` gets the attribute in stage 1: it is a
navigation entry in the slot `frontend-route` (`module-frontend/src/App/Config/frontendConfig.inc.php:109-111`)
and would otherwise be listed.

**An action that answers only with a slug** carries `#[SlugRequired]` (owner 2027-01-02, found by a project): the
bare address of its entry is no page, so it is not known at all. Nothing is printed, the addresses a source
names below it stay relevant. `accepts_slugs` cannot say it, a list page with detail pages has it too.

Where the flag is NOT put, and why:

| Candidate | Why not |
|---|---|
| the navigation entry | «Navigation is purely structural: it carries no URL, slug, language, or SEO data» (ADR-015, `navigation.md`) |
| the slot `frontend-route` as a rule | «Ohne Menü» says where a link is drawn, not whether a page is relevant; a landing page without a menu place is relevant |
| the `robots` of the metadata entry | there is no such field; it would be per page AND per language, and a page without a record could not be kept out. The owner decided 2027-01-02: in code only, no backend switch |
| a config list of paths | a second place naming actions (Key Rule 2) |

The site-wide block `SEO_NOINDEX` and the host rule SEO-HOST-NOINDEX-001 do NOT change the sitemap: it
is built and served as always, with the canonical host in every address. The block is the stronger
statement for a crawler; an empty sitemap on staging would only hide what is coming.

### 3.4 Languages, hreflang, lastmod

- One `<url>` per address and language. When a page exists in more than one language, each `<url>`
  carries `<xhtml:link rel="alternate" hreflang="…">` for every language plus `x-default` (the default
  language), the same set `buildSeoLinks()` prints in the head.
- `<lastmod>` only from a source that knows it. Navigation pages carry none. No `<changefreq>`, no
  `<priority>` (ignored by search engines; nothing honest to put there).
- **A limit, named:** the builder cannot know that an action answers 404 in ONE language (a content
  document that exists in German only). Such a page is listed in every language of its view area. The
  module that knows it registers a source with `languages`; where nothing does, the address is a
  sitemap entry that answers 404 until the content exists.

---

## 4. The sitemap screen and the file

### 4.0 The release doors — the rule (owner 2027-01-02: «SEO muss auf next voll bedienbar sein»)

**In three sentences.** The list of known addresses and the decisions are ONE shared truth for the whole
project, whichever door they were made on. The sitemap and the check result belong to the release that
made them and travel with it: a release built and checked on staging goes live with its sitemap and its
list of deviations ready. Only the live site adds newly built addresses to the list, sends the mail and
runs the daily check — staging can do everything by hand, but it never speaks for the live site.

| Thing | Where | Why |
|---|---|---|
| The stock (`addresses.json`) | shared `data/framework/seo/` | the record of what the public once saw; it must outlive every release |
| The decisions (`decisions.json`) and their log | shared `data/framework/seo/`, `logs/` | a redirect prepared on staging must act the moment the release is live |
| The published sitemap (`sitemap.json`) | the release: `var/state/seo/` | it is computed by that release's code; a sitemap of newer code must not be served by the live release |
| The check result (`check.json`: when, by whom, the state of each stock address) | the release: `var/state/seo/` | «missing» is a statement about one release's code |
| Which deviations were already mailed (`mailed_at` on the stock row) | shared | a switch must not send yesterday's mail again |

**«The live door»** is what `MailDoor::isProduction()` already decides for mail
(`kernel/shared/src/Mail/MailDoor.php:57`): a request on the host of `CANONICAL_BASE_URL`, or the CLI
(the cron runs only through `current`); DEBUG and an empty `canonicalBaseUrl` are not live. The rule moves
into a neutral class both use (`Z77\Shared\Site\LiveDoor`); it is not written a second time.

| What | On the live door | On another door (staging «next») |
|---|---|---|
| «Sitemap erstellen» | writes this release's snapshot, adds its new addresses to the stock, checks | writes this release's snapshot, checks; adds NOTHING to the stock |
| Import | adds to the stock, checks | the same — an imported address is an old public address on every door |
| «Prüfen» | compares the stock with this release's current set, stores the result in the release | the same |
| A decision | stored shared | the same |
| `/sitemap.xml` | this release's snapshot | this release's snapshot (addresses with the canonical host, as always) |
| The daily job, the mail | yes | never: no cron runs there, and a button never mails |

Why a staging build adds nothing to the stock: an address only staging knows was never public. Put into
the shared stock, the live release's next check would call it «missing» and mail about it. It enters the
stock with the first publish of that release on the live door — the daily job at the latest.

**The two situations.**

- **(a) Before the first go-live** — the canonical host still shows the old system, the framework runs
  only behind the staging door. Import the old `sitemap.xml` there, «Sitemap erstellen», «Prüfen»: the
  old addresses the new site does not know stand under «Fehlt», and each gets its target or «404». All of
  it is stored shared. On the day the domain points at the release, the decisions act at once and the
  release serves the sitemap it built. Its own addresses enter the stock with the first live publish.
- **(b) Steady state** — a live release and a newer one on staging. On staging the check shows what the
  NEW code no longer knows, and the person decides it there. The live release keeps its own sitemap and
  its own check result and never hears of staging's pages. At the switch the new release brings its
  snapshot and its check result along; the next daily job publishes on live, adds the new addresses to
  the stock and mails only deviations nobody was mailed about. **At a switch back** the old release is
  live again with its own snapshot; addresses the newer release had published while it was live are in
  the stock, and the old release's next check shows them as «Fehlt» — correctly, they were public.

**A decision made on staging acts on live before the switch — only where live answers 404 anyway, and
only when the target is an address of the live release's own sitemap.** The first half is rule B5 (a
living page always wins). The second half is new: the 404 path takes a redirect only when its target
stands in the snapshot of the release that answers (§7.2). So a redirect to a page that exists only on
staging does nothing on live until that release is live. What remains visible: an old address that is
already dead on the live site starts to redirect the moment it is decided on staging, when its target
already exists on live. That is the wanted effect, but it is a change to the live site made from the
staging backend — to be said to the owner in one sentence.

### 4.1 What «Sitemap erstellen» means

**Published by a button and by the daily job — never computed on a visitor's request.**

| Option | Verdict |
|---|---|
| computed on every request with a cache | rejected: no frozen state; a GET would have to add to the stock |
| a button only | a new news page reaches the sitemap only when somebody remembers |
| **button + daily job** | decided (owner 2027-01-02: «Check 1mal täglich würde reichen»): the job `seo-refresh`, `daily@04:20`, publishes and checks. It deletes nothing, so it may ship a schedule (`jobs.md` rule) |

**Guard of the job (fixed, no parameter):** when the current set holds fewer than half the addresses of
this release's snapshot, the job does not publish; it runs the check only, and the screen says so. A
person can still publish with the button. A source that answers nothing after a code change must not
empty the live sitemap by itself.

**In the request, not enqueued.** `jobs.md` says a backend trigger enqueues a job. The button calls the
same service the job calls, directly: the person needs the result on the screen — and on staging no
runner would pick a queue entry up for THAT release (the cron runs through `current`). The stock write
runs under `FileStorage::withExclusiveLock()`
(`kernel/persistence/src/File/Storage/FileStorage.php:115`), so a button and the job cannot interleave.
A deliberate exception, written into `jobs.md` when stage 2 is built.

### 4.2 Where the file lives

- **Served by PHP** through a reserved route (the mechanism of `/media`,
  `module-dms/src/App/Config/dmsConfig.inc.php:228-235`; matched before everything, on raw segments,
  `Request.php:184-205` — so the dot in `sitemap.xml` never reaches the `FileNotFoundException` of
  `Request.php:142-147`):

  ```php
  // module-backend/src/App/Config/backendConfig.inc.php
  'reservedRoutes' => [
      '/sitemap.xml' => ['module' => 'backend', 'group' => 'seo', 'controller' => 'sitemap-file', 'action' => 'serve'],
      '/robots.txt'  => ['module' => 'backend', 'group' => 'seo', 'controller' => 'sitemap-file', 'action' => 'robots'],
  ],
  ```

  `Seo/SitemapFileController`: GUEST in `controllers.seo`, both actions `#[Stateless]` (no session, no
  page cache), GET and HEAD only, answered with `$this->bytes()`. A release without a snapshot (just
  deployed, nobody pressed the button) answers the current set, computed and kept in `DataCache` for
  an hour; nothing is stored and the stock is not touched, so the GET changes no state and a deploy
  never leaves the site without a sitemap.
- **Not written into `public/`:** a file there would be served past PHP and past every rule of §4.0.
- **The snapshot** is `var/state/seo/sitemap.json` of the release (`ABS_STATE_PATH`,
  `kernel/core/src/Bootstrap.php:115`; release-local by ADR-035, not in the backup, rebuilt by one
  click): when published, by whom, the entries (address, language, source, lastmod, alternates). Written
  to a temporary file and renamed, as `FileStorage::save()` does for `data/`.
- **Hostnames:** every `<loc>` starts with `CANONICAL_BASE_URL`, whatever host asked. No
  `canonicalBaseUrl` → publishing is refused with the sentence `Request::getBaseUrl()` already gives
  (`Request.php:620-634`).
- **`robots.txt`:** `User-agent: *`, `Allow: /`, `Sitemap: <canonical>/sitemap.xml`. Nothing else in
  this plan (the `Disallow: /` of SEO-NOINDEX-001 v2 stays its own pending item).
- **A project's own file wins.** `.htaccess` serves an existing file first (`RewriteCond … !-f`,
  `kernel/core/public/.htaccess:20-22`). A project that ships `public/sitemap.xml` or
  `public/robots.txt` keeps being served from there until it deletes the file.
- **Size:** one file up to 50 000 addresses (the protocol's limit). Above that the build is refused
  with a message; a sitemap index is a later stage (§13).

### 4.3 What the screen shows

See §9.2: the list of the published addresses with source and language, count, when and by whom
published, and whether the current set differs from it.

---

## 5. The frozen stock

| Question | Answer |
|---|---|
| What it is | every address the live site ever published in its sitemap, plus imported ones |
| When an address enters | at every publish on the LIVE door (button there, or the job): each address of the new snapshot that the stock does not hold; and at an import on any door (§4.0) |
| When one leaves | never. There is no delete, no clean-up job, no «older than». A wrongly imported address gets the decision «404» |
| What a row holds | `path`, `origin` (`sitemap` / `import`), `first_seen`, `last_listed` (the last live publish that held it; empty for an import never listed), `mailed_at` (§6.3). The STATE of an address is not here: it is a release's finding and lies in that release's check result (§6.4) |
| Storage | one file keyed by address, `data/framework/seo/addresses.json`, read and written by `Seo\AddressStock` (corrected when built, §17 stage 3: not a file entity). A publish does not empty the page cache. A database is optional in an installation |
| Size | a row is about 150 bytes: 2 000 addresses ≈ 300 KB, 20 000 ≈ 3 MB. Read by the two screens, the check and the build, never by a visitor's request. Above 20 000 the screens get slow; a document store or a table is then the next step (§13) |
| Concurrency | every write cycle (read, merge, save) under `FileStorage::withExclusiveLock()` (DATA-LOCK-001); the job additionally holds its job lock |
| Across a deploy | `data/` is the shared store of the release layout: the stock and the decisions survive every release and are the same behind every door; the snapshot and the check result belong to their release (§4.0). That is what «frozen» means here: code changes, the stock does not |
| In the backup | yes, it lies in `data/` |

### 5.1 Importing a start stock (decided 2027-01-02: «ja, alte Sitemap importieren können»)

A window «Bestand importieren …» on the tab «Bestand» of the sitemap screen, on every door. ONE field:
«Sitemap-Datei» (`partials/uploadField`, one `.xml`).

- **The server fetches nothing.** No URL is opened, a sitemap index is not followed (each file is
  uploaded). So there is no SSRF surface.
- **XML** is parsed with `LIBXML_NONET`, a document with a `DOCTYPE` is refused (no entities), only
  `<loc>` is read.
- **Limits:** 2 MB, 20 000 addresses per import.
- **The addresses of ONE host**, whichever it is, with or without `www.`, any scheme (owner 2027-01-02;
  before that only the canonical host, which refused the very case the import is for: the old website of a
  relaunch has another name). The first step names the host and the count. The host is dropped, the path
  normalised and validated by `AddressPath`. A file with several hosts is refused; single lines are for
  credentials or a port, a query string (an address is a path; `/index.php?id=5` cannot be kept apart) and
  invalid characters, each counted with its reason.
- **Two steps:** the first POST answers the count («58 neu, 2 schon im Bestand, 3 abgelehnt») and the
  refused lines; «Importieren» then writes. Nothing is written by the first step.
- Imported addresses are `origin: import`; the check runs right after the import.

---

## 6. The check

### 6.1 How «does this address still exist» is decided

**By the current set, not by a request.** The check computes `CurrentAddresses` (the navigation rule and
every source) with the code of the release it runs in and looks each stock address up in it:

| The address is … | State | Shown as |
|---|---|---|
| in the current set, listed | `listed` | not a deviation |
| known to the current computation but not listed: an entry switched off, a `#[NoIndex]` action, a source's `listed: false`, a page whose view area is no longer public | `served` | «Erreichbar, nicht in der Sitemap» — a deviation to look at, no decision needed |
| not known to it at all | `missing` | «Fehlt» — needs a decision |

Two more deviations come from decisions: a redirect whose target is no longer `listed` («Ziel fehlt»),
and a decided address that is `listed` again («Wieder vorhanden», the decision is idle and can be
removed).

**Why the router is not asked.** For a detail page the router only finds the alias; whether
`/projekte/haus-am-see` exists is decided inside the action, which throws `NotFoundException`
(`routing.md` rule). Resolving a path without dispatching would also need a second `Request` and
`ControllerHandler` beside the locked ones of the running request. The current set answers the question
for exactly the pages that matter: those that once stood in the sitemap.

**Why no internal dispatch.** `ExceptionHandler::handle()` ends the process (`exit`, lines 54, 67, 78,
85), the request objects are singletons that are locked after routing, constants such as `REL_INDEX_PATH`
are defined once. A sub-request inside the process is not possible without rebuilding the kernel.

**Where a real HTTP request would be needed, and what it costs.** Only to prove that a `missing` address
truly answers 404 (a page that a module serves but that no source names). It would be a HEAD to
`CANONICAL_BASE_URL` + the stored path — the host from config, the path validated, so no SSRF — but:
one request per address (a job with a cursor), each one a full render that must be kept out of the
statistics, it tests the release behind the canonical host and not the one the check runs in, and shared
hosts often block a request to their own name. **Not built.** It is not needed for correctness: the
redirect itself is applied only when the real request ends without a page (§7.2), so a wrong «missing»
can never redirect a living page. The price is a false alarm in the list, and the fix for it is a source.

### 6.2 When it runs

| Trigger | How |
|---|---|
| the button «Prüfen» on the check screen, on any door | a POST; runs in the request (§4.1) |
| the job `seo-refresh`, `daily@04:20`, on the live door | publishes (with the guard of §4.1), checks, mails (§6.3) |
| after a publish and after an import | always, in the same call |
| after a deploy | no hook exists and none is added. A release checked on staging brings its result along; the daily job follows; «Prüfen» is a line of every deploy's manual check list |
| on the command line | none of its own: Service › Jobs › «Jetzt starten» enqueues `seo-refresh`, the runner executes it |

### 6.3 What it does when nobody looks (decided 2027-01-02: a mail to the administrator when there is work)

- **The mail.** Sent by the daily job only — never by a button, so never from the staging door. It goes
  to the recipients of a new entry `seoCheck` in `emailConfig['forms']`
  (`kernel/shared/src/Config/emailConfig.inc.php:41-70`), the place the statistics mail and the alarm
  mails have theirs: `'to' => ''` as shipped, set in the backend under Service › E-Mail; no recipient =
  no mail. Sending and template follow `StatsReportMailer`
  (`kernel/shared/src/Stats/StatsReportMailer.php`): subject «Adressen ohne Ziel», the new addresses,
  the link to SEO › Check. **Only for NEW work:** an address that is «Fehlt» or «Ziel fehlt», has no
  decision and no `mailed_at`. After the mail the stock rows get `mailed_at`; removing a decision clears
  it. The same deviations are never mailed twice, also not after a release switch (the mark is shared).
  Tests never send: the harness runs with the mail transport `file`.
- **The dashboard** (ADR-052): `module-backend/src/Dashboard/SeoDashboard` contributes one pending entry
  «3 Adressen zu entscheiden» (everything that needs a decision: «Fehlt» and «Ziel fehlt») (`DashboardEntry::pending()`, severity `Todo`) that opens the check screen, from
  the check result of the release the backend runs in; nothing when there is no deviation.
- **The sitemap screen** shows `partials/listStep` at the top of its card when deviations wait on the
  check screen.

### 6.4 The result

`var/state/seo/check.json` of the release: when, by whom (a person or the job), the state of every stock
address, the counts per state, the size of the current set, whether the job's guard held the publish
back. The last run only; no history of runs. A stock address the result does not hold yet (imported or
published after the run) shows «nicht geprüft».

---

## 7. The decision and the redirect

### 7.1 What a person decides

Per `missing` address (and per «Ziel fehlt»), in a window:

| Choice | Effect | Needs the owner |
|---|---|---|
| **«Weiterleiten nach …»** — a target picked from the addresses of the published sitemap (a selection window, `partials/listPicker`; never typed) | 301 to it | — |
| **«404»** — the address stays gone | nothing changes for a visitor; the address leaves the open list | — |
| no decision | the address stays in «Abweichungen» and answers 404 | settled: always possible, nothing forces a decision |
| «410 Gone» as a third choice | not built | decided 2027-01-02: «nur Ziel wählen oder 404» |
| a target outside the own site | not built | decided 2027-01-02: «nur eigene Seiten als Ziel» |

**The proposal.** The window opens with a target already chosen: the longest leading part of the address
that is a listed address (`/fr/projets/maison` → `/fr/projets`, else `/fr`, else the start page of the
default language). For a detail page that is its overview page. The person confirms or picks another.

**Several at once.** The list has a selection column; the bar above it offers «Vorschlag übernehmen» for
the ticked rows (each gets its own proposal) and «404». One POST, the set computed on the server from the
posted ids, each judged again.

**Undo.** A decision can be changed or removed («Entscheidung entfernen …») at any time; the address
stays in the stock and is a deviation again at the next check.

### 7.2 How the redirect is applied

**Storage.** A second file entity, `#[Entity('file', 'framework/seo/decisions.json', invalidatesCache: true)]`:
`path`, `kind` (`redirect` / `gone`), `target`, `decided_by`, `decided_at`. Separate from the stock on
purpose: the stock is a protocol that only grows, a decision is a rule that can be removed; and only a
decision may clear the caches. `AddressDecisions::targetFor()` reads one map (path → final target)
through `DataCache`, as `NavigationService` reads its lookups; the map holds only the decisions whose
target this release's snapshot lists.

**Where.** In `ExceptionHandler::handle()`, before the status is sent (line 42), for a request that
would end as **404** (`NotFoundException`, `FileNotFoundException`) or as the **400 of an unknown
language prefix** (`InvalidRouteException`; an old site's `/en/…` on a site without English lands
there). Conditions: GET or HEAD, page mode, not a stateless route. Then
`(new RedirectResponse($target . $query, 301))->send(); exit;` — the form `Bootstrap.php:326` uses.

```text
request → routing → action
            │          │
            └── ends without a page (404 / unknown language) ──→ ExceptionHandler::handle()
                                                                    │ AddressDecisions::targetFor(path)
                                                                    ├─ a target → 301
                                                                    └─ none, «404», any failure → the 404 as today
```

| Question | Answer |
|---|---|
| Before or after routing | after. A redirect is looked up only when routing AND the action found no page. A living page always wins; a decision on an address that lives again is idle |
| Cost | nothing on a served page. On a 404: one cached map lookup |
| When the lookup fails (a corrupt file, a missing class in a half-uploaded release) | caught; the 404 is answered as today. The error page must never fail because of it (`routing.md` «The plain page needs nothing that may be what failed») |
| Status | 301 with a fixed freshness of ONE DAY, `Cache-Control: max-age=86400` (settled by the main session, owner informed 2027-01-02): a changed or removed decision reaches a returning visitor within a day (`RedirectResponse` gets a second header option beside `noStore()`, `kernel/core/src/Http/Response/RedirectResponse.php:31`) |
| Chains | `targetFor()` follows a target that itself has a redirect decision, at most 5 steps, and answers the last one: one 301, never two |
| Loops | a loop or more than 5 steps answers no target: the 404 stands. Saving refuses a target that is the address itself or that leads back to it |
| The target must live | at save: the target must be a `listed` address of the current set of the release the person works in, judged on the server from the posted value (never trusted from the picker). At the 404 path: a redirect is taken only when its target stands in the snapshot of the release that answers (§4.0) — a target that exists only in another release does nothing here. The check re-judges every target: «Ziel fehlt» |
| Open redirect | a target is a validated own path (`AddressPath` / `LocalPath`), sent as a path in `Location`; no host ever comes from input |
| Query string | not part of an address: `/a?x=1` matches the decision of `/a`. The query is carried over to the target unchanged, as `enforceLocalizedForm()` does (utm parameters survive) |
| Trailing slash | dropped by `AddressPath::normalize()` on both sides; `/a/` and `/a` are one address (the router drops empty segments too) |
| Upper and lower case | compared as stored, exactly |
| Languages | an address includes its language prefix, so each language of a page is its own stock row with its own decision; the proposal stays in the same language |
| Page cache | untouched (asked by the owner and settled 2027-01-02). A cached page is served before routing and never reaches the 404 path; a 404 and a redirect are never stored in the page cache; a decision write clears `DataCache` and `PageCache` through `invalidatesCache`; the decisions are held in `DataCache`. **Consequence for a project:** a page switched off through a project's OWN entity keeps being served from the page cache until that cache is cleared, so its redirect waits — the entity must carry `invalidatesCache: true` (§10, upgrade notes) |
| Statistics | the 301 is sent from the error path, which counts no visit (`Dispatcher::countVisit()` runs after a sent response only) |
| A project's own redirects | run earlier (its `.htaccess`, its controller) and keep working unchanged. A project moves them over when it wants: import the old addresses, decide them, delete its code |
| Fetch mode, POST, `/api` | never redirected |

`routing.md` says of the error pages «The status never changes: 404 stays 404, no redirect»
(ROUTE-404-PAGE-001) and ADR-005 «strict, no redirect layer». This plan amends both for ONE case — a
decided address of the stock — and stage 5 writes that addendum. The rule for an action stays: it
throws `NotFoundException` and builds no redirect of its own.

---

## 8. Rights and security

| Point | Rule |
|---|---|
| Role | ADMIN for the three screens: the module role of `module-backend` (`backendConfig.inc.php:56`), no `controllers.seo` entry lowers it (deviation-only). Metadata is ADMIN today and stays. Decided 2027-01-02: «nur für den Administrator» |
| The public file | `Seo/SitemapFileController` is GUEST, `#[Stateless]`, read-only |
| A GET changes no state | publish, check, import (both steps), every decision and its removal are POSTs. `/sitemap.xml`, `/robots.txt`, the lists, the windows and the picker write nothing. The 301 on the 404 path writes nothing |
| CSRF | page POSTs carry `#[Page, HttpMethod('POST'), Csrf]` (hidden field `csrf_token`); window saves are fetch POSTs with the header token and, for an existing decision, an entity token (`generateEntityToken('seoDecision', id)`), as `MetaDataController::edit()` does |
| Input | only through `Request`: `getJsonBody()`, `getPostParameter()`, the upload accessors. Never `$_GET` / `$_POST` / `$_FILES` |
| SSRF | none: the server opens no URL in this area (§5.1, §6.1) |
| Open redirect | §7.2: a target is an own, currently listed path |
| Upload | one file through `partials/uploadField` and an `UploadPolicy` (`.xml`, 2 MB); parsed in memory, never stored, never served |
| Mail | to configured recipients only; the text holds own paths and a link built from `CANONICAL_BASE_URL`, nothing from a request |
| XML | no entities, no network (`LIBXML_NONET`, `DOCTYPE` refused); output through `XMLWriter`, every value escaped |
| Source output | treated as input: each path validated, an invalid one dropped and named |
| Who decided | `decided_by` and `decided_at` on the decision, shown in the tab «Entschieden» (columns «Von», «Zeitpunkt»). Every save and removal also appends one line to `logs/seo-decisions-YYYY-MM.jsonl` (the shape of `FormLog`, `kernel/shared/src/Forms/FormLog.php:26`), because a removed decision leaves no row behind |
| The release doors | §4.0: every action works on every door; only the live door adds built addresses to the stock, runs the job and mails. The door is judged by `LiveDoor` (the rule of `MailDoor`); the Host header is the client's to choose, and the worst a forged one can cause is a staging build adding its addresses to the stock — which needs an ADMIN session anyway |

---

## 9. The three screens — as on the accepted boards

All three are screens of `module-backend` itself (controller and templates in `module-backend`,
`backend-screen.md` §0): the toolbar is `{action}.hc2.tpl.php`, the action cell `{action}.act.tpl.php`.
URL group `seo` (`groupDefaults['seo'] => 'sitemap'`). The screens look and work the same on every
release door; a door that is not live shows the state «Vorschau-Stand» in the toolbar
(`.be-shell-status`; owner 2027-01-02: that name, the explanation in the help).

Shared rules the board check fixed, valid for every list below:

- a column that searches gets NO toolbar filter for the same fact (`backend-screen.md` §4 rule 6): no
  «Quelle ▾», no «Stand ▾»;
- no pager below two pages (the shared `partials/pager` decides);
- a list with view tabs has no title; header: «Spalten», «Zurücksetzen», the count.

### 9.1 Webseiten › SEO › Metadaten — the existing screen, moved

| Part | Content |
|---|---|
| Address | stays `/backend/content/meta-data/…`. A bookmark, a project override under `Content/MetaDataController/…` and the `data-menu-open` address in its template keep working. The menu heading is not the URL group anywhere in the backend (Stammdaten holds `finance`, `contact`, `order` routes) |
| Action cell | empty, as today |
| Toolbar | as today: the editing-language switch, then the view-area tabs; help at the right end |
| Work area | as today: the hub tree per public view area, ⋮ per page. **The tree stays for now** (owner 2027-01-02); a standard list is its own later job (§13, `metadata.md` `## pending`) |
| Edit window | as built on main: it holds the fields «Vorschaubild» and «Bildbeschreibung» (META-PREVIEW-IMAGE-001). This plan adds no field |
| Change | `PublicPages` replaces the private page filter (no visible change). The crumb reads «Webseiten › SEO › Metadaten»; the help, the guide text and the texts of META-PREVIEW-IMAGE-001 that say «Webseiten › Metadaten» are corrected |

### 9.2 Webseiten › SEO › Sitemap

| Part | Content |
|---|---|
| Action cell | «✓ Sitemap erstellen» — `be-btn--confirm`, green, check icon (owner 2027-01-02). A POST form |
| Toolbar | view tabs «Sitemap» · «Bestand» (owner 2027-01-02: the stock is the second tab); the state «Erstellt 02.01.2027 14:10 von …» or «Noch nie erstellt», of THIS release; «Vorschau-Stand» on a door that is not live; on «Sitemap» the tool «sitemap.xml öffnen» (`be-btn--ghost`, a plain link in a new tab, offered ALSO without a snapshot — the address then answers the current set, §4.2); on «Bestand» the tool «Importieren …» (`be-btn--ghost`); help at the right end |
| Step box | `partials/listStep` at the top of the card when addresses need a decision: «Check», «3 Adressen zu entscheiden», «→». The count is everything that needs a decision («Fehlt» and «Ziel fehlt») |
| Tab «Sitemap» — a standard list, read-only | columns: «Adresse» (fixed, search) · «Sprache» (search) · «Quelle» (search: «Navigation», or the source's label) · «Geändert» (lastmod, may be empty). No leading cell: a row has no action. No filter. When the current set differs from the published one, the header says «4 neu, 2 entfallen seit dem Erstellen» |
| Tab «Bestand» — a standard list, read-only | columns: «Adresse» (fixed, search) · «Herkunft» (search: «Sitemap» / «Import») · «Erstmals» · «Zuletzt in der Sitemap» · «Stand» (search; a status sign, from this release's check: in der Sitemap / erreichbar / fehlt / weitergeleitet / 404 / nicht geprüft). No leading cell, no filter |
| Window «Bestand importieren» | §5.1: the ONE field «Sitemap-Datei»; action row under the title: «Prüfen», then on the answer «Importieren»; `data-dirty="clean"`; no closing button |
| Help | `list.help.tpl.php`: what the sitemap is, what is relevant (§3 in plain words), where a page is kept out, what the stock is and that nothing leaves it, the daily run, what «Vorschau-Stand» means. Field section for the import window: `data-help-field="file"` |

### 9.3 Webseiten › SEO › Check

| Part | Content |
|---|---|
| Action cell | «✓ Prüfen» — `be-btn--confirm`, green, check icon (owner 2027-01-02). A POST form |
| Toolbar | view tabs «Abweichungen» · «Entschieden» (settled items in their own last tab); on «Abweichungen» the ONE grouping «Zu entscheiden» / «Alle» (a list extra drawn with `partials/listFilter`); the state «Geprüft 02.01.2027 14:35» (this release's check); «Vorschau-Stand» on a door that is not live; help at the right end |
| Tab «Abweichungen» — a standard list | **opens on «Zu entscheiden»** (owner 2027-01-02): the addresses with «Fehlt» and «Ziel fehlt». «Alle» adds the hints «Erreichbar, nicht in der Sitemap» and «Wieder vorhanden». Leading cells: the selection checkbox (its head carries the «alle» checkbox, `partials/listHead` `checkAll`) · the row action, a pencil that opens the window «Adresse». **A row «Erreichbar, nicht in der Sitemap» has no action**: both leading cells stay empty — a redirect would never apply to a page that answers. Columns: «Adresse» (fixed, search) · «Stand» (search) · «Zuletzt in der Sitemap» · «Vorschlag» (the proposed target) |
| Selection bar above the list | «Vorschlag übernehmen» (`be-btn--confirm`) · «404 …» (`be-btn--danger`, a confirm follows). The bulk POST computes the set on the server and skips rows without an action |
| Tab «Entschieden» — a standard list | leading cell: the pencil. Columns: «Adresse» (fixed, search) · «Entscheid» (search: Weiterleitung / 404) · «Ziel» (search) · «Von» · «Zeitpunkt» |
| Window «Adresse» (controller-led, ADR-047) | title: the address. ONE field: «Ziel» — shows the chosen address with «Wählen …», opened with the proposal. **No radio pair, no mode select**: the decision is the button. Action row under the title: «Weiterleiten» (primary; saves the redirect to «Ziel») · «404 …» (`be-btn--danger`, a confirm follows; the address stays gone). For an address that already has a decision the SAME window, with «Entscheidung entfernen …» (`be-btn--danger`) added. Facts as a state line: «Zuletzt in der Sitemap 12.11.2026». The answer changes the row in place (ADR-047 addendum, FETCH-ROW-001) |
| Window «Ziel wählen» | `partials/listPicker` over this release's published sitemap: columns «Adresse», «Sprache», «Quelle»; an entry is taken only with «Übernehmen» |
| Dashboard | the tile «Webseiten» lists every leaf entry of the area (`DashboardBoard`), so «Metadaten», «Sitemap» and «Check» appear beside the existing ones; `SeoDashboard` adds the pending line «3 Adressen zu entscheiden» (everything that needs a decision) |
| Mail | subject «Adressen ohne Ziel»; names the new addresses with «Fehlt» and «Ziel fehlt»; the link to the check screen |
| Help | `list.help.tpl.php`: what the check compares, the states, why «Erreichbar» has no action, that a living page is never redirected, what «404» means, undo, the daily run and its mail, and that a decision made on a preview release is already valid for the live site. Field section `data-help-field="target"` |

### 9.4 The boards (drawn, checked, accepted 2027-01-02)

| Board | Holds |
|---|---|
| **SEO-1 «Menü und Metadaten»** | the rail of «Webseiten» with the group «SEO» AFTER «Übersetzungen» and BEFORE «Navigation», its entries Metadaten, Sitemap, Check; the metadata screen as the tree |
| **SEO-2 «Sitemap»** | both tabs, the import window in both steps, the staging door with «Vorschau-Stand», the phone |
| **SEO-3 «Check»** | both tabs, the grouping, the selection bar, the window «Adresse» undecided and decided, «Ziel wählen», the dashboard tile, the mail |

Models they were checked against: the order list, the order window, «Kunde wählen». Rows to add to
`css-backend.md` «action cell per area» when built: Webseiten › SEO › Metadaten «—» (the row «Webseiten ›
Metadaten» moves); Webseiten › SEO › Sitemap «Sitemap erstellen», confirm; Webseiten › SEO › Check
«Prüfen», confirm.

---

## 10. Who owns it

| Piece | Package | Why |
|---|---|---|
| `Z77\Shared\Seo\*`, the attribute `NoIndex`, the two entities, the 404 hook, `RedirectResponse` | `z77/kernel` | the router applies the redirect and the kernel requires no module; the rule for «relevant» is the one the canonical already follows |
| The three screens, `Seo/SitemapFileController`, the reserved routes, the job `seo-refresh`, `SeoDashboard`, the help; the `seoCheck` mail entry and its template live with the other kernel mails (`kernel/shared`) | `z77/module-backend` | it owns the metadata screen and operates the kernel's services (jobs, backup, import are declared there for the same reason, `backendConfig.inc.php:365-374`) |
| The menu entries | the kernel's seed `navigation.d/kernel.json` | «Webseiten» and «Metadaten» are kernel seed entries |
| `#[NoIndex]` on the starter's thank-you action; the `noindex` line of `head/meta.tpl.php` | `z77/module-frontend` (and the head partial of `module-member`) | their pages |
| A source for detail pages | the module or project that owns the pages | only it knows them |

No new package, no new module key. Dependency direction unchanged: modules require the kernel, the
kernel requires nothing.

**The menu.** The seed gets a group `seo` («SEO») with the children `metadaten` (its `parent_key`
changes), `seo-sitemap`, `seo-check`; the group's `parent_key` is `webseiten` (decided 2027-01-02). Its
place is after «Übersetzungen» and before «Navigation» (owner 2027-01-02): in the seed
`uebersetzungen` moves to `sort_key` 1, `seo` gets 2, `navigation` keeps 3; the children are Metadaten 0,
Sitemap 1, Check 2. Each entry is seeded by the stage that builds its page.
Seeding is add-only (ADR-050 §3):

- a fresh installation gets the three entries under Webseiten › SEO, in the decided place;
- an existing installation gets Webseiten › SEO with «Sitemap» and «Check»; its «Metadaten» is recognised by key
  and stays where it is, and the new group stands at the END of «Webseiten» (NAV-SEED-002: a new entry
  is appended). Both are put right by two drags in Webseiten › Navigation. A project's overridden
  seed or hand-built menu is not touched. (`tests/navigation-seeds.php` lists every seeded entry and is
  adapted.)

**What works with nothing configured:** the three screens; `/sitemap.xml` and `/robots.txt` after the
first «Sitemap erstellen»; every navigation page of a public view area in every language; the starter's
thank-you page kept out; the stock, the check, the decisions, the 301, on every release door; the daily job once cron runs. The
mail needs a recipient (Service › E-Mail).

**What a project does:**

1. set `canonicalBaseUrl` (it must anyway);
2. register a source for each kind of detail page (§3.2);
3. put `#[NoIndex]` on its own actions that are no pages for a search engine (cart, checkout, its own
   thank-you pages);
4. delete an own `public/sitemap.xml` / `public/robots.txt` when it wants the framework's;
5. optionally import the old site's sitemap as the start stock, then decide the deviations — on the
   staging door already, before the site is live; and set the recipient of the mail «Adressen ohne
   Ziel» under Service › E-Mail;
6. move «Metadaten» under «SEO» in the navigation screen (existing installations);
7. keep or retire its own redirect code;
8. **check its own entities:** one whose save switches a public page on or off must carry
   `invalidatesCache: true` (`kernel/shared/src/Attributes/Entity.php`). Otherwise the page cache keeps
   serving the switched-off page and its redirect does not apply until the cache is cleared.

---

## 11. Stages

One builder each, one git worktree with its own `composer install`. Each stage is useful alone. Before
every test run the owner is asked (harnesses, why, how long). A new harness `tests/seo-area.php` grows by
one section per stage (`--from=<SECTION>`), registered in the groups `kernel` and `backend`.

Durations: `testing.md` has measured the `kernel` + `js` groups together at 11 s wall; the single
harnesses named below are seconds each. The `backend` group is not measured there; it holds a browser
harness (`backend-shell-browser`, needs Chrome or Edge) and is estimated at 1 to 3 minutes.

| Stage | Deliverable (useful alone) | Files | Depends on | Harnesses (reason) | Not provable without a browser |
|---|---|---|---|---|---|
| **1 — Heading and the rule** | The menu heading «SEO» with «Metadaten» under it (fresh install); `PublicPages`; `AddressPath`; `SitemapSource`, `SitemapEntry`, `SitemapSources`; `CurrentAddresses`; `#[NoIndex]` printed in the head and on the starter's thank-you page | `kernel/core/data/framework/routing/navigation.d/kernel.json`; `kernel/shared/src/Seo/{AddressPath,PublicPages,SitemapSource,SitemapEntry,SitemapSources,CurrentAddresses}.php`; `kernel/shared/src/Attributes/NoIndex.php`; `kernel/core/src/Controller/AbstractBaseController.php`; `module-backend/…/Content/MetaDataController.php` (uses `PublicPages`); `module-frontend/…/Main/IndexController.php`, `partials/head/meta.tpl.php` (frontend, member); help and guide texts; `tests/navigation-seeds.php`; `tests/seo-area.php` section A | — | `seo-area` A (new: the rule, the source loader, the paths) · `navigation-seeds` (the seed changed) · `layout-module` (section F reads the metadata list's pages) · `frontend-starter-pages` (the thank-you page) · `site-identity` (head partials) · `meta-preview-image` (the metadata controller and its texts are touched) — seconds each; then the group `kernel` once (≈ 11 s with `js`) | the rail with the new heading; the crumb |
| **2 — Sitemap** | «Sitemap erstellen» on every door, the snapshot in the release, `/sitemap.xml`, `/robots.txt`, the screen's tab «Sitemap» | `kernel/shared/src/Seo/{SitemapStore,SitemapXml}.php`; `kernel/shared/src/Site/LiveDoor.php` (the rule taken out of `MailDoor`, which then asks it); `module-backend/src/Ui/Controllers/Seo/{SitemapController,SitemapFileController}.php`; `module-backend/res/view/templates/Seo/SitemapController/*`; `backendConfig.inc.php` (group `seo`, reserved routes, `controllers.seo`); `tests/seo-area.php` section B | stage 1 | `seo-area` B (new: publish, XML, hreflang, the snapshot lies in `var/state`, a release without one answers the current set and writes nothing) · `mail-redirect` (it reads `MailDoor`, whose rule moves) · `routing-alias-first` (reserved routes) · `error-pages` (a missing `.xml` / `.txt`) · `stateless-action` · `state-changing-get` (the new GETs) · `backend-access` (the role, GUEST on the file) · `listing` — seconds each; groups `kernel` (≈ 11 s) and `backend` (est. 1–3 min) | the toolbar, the tabs, the pending look of the button |
| **3 — Stock** | The stock filled at every publish on the live door and by an import on any door; the tab «Bestand»; the import window | `kernel/shared/src/Entities/KnownAddress.php`, `Repositories/KnownAddressRepository.php`; `kernel/shared/src/Seo/{AddressStock,StockImport}.php`; templates of the tab and the window; `tests/seo-area.php` section C | stage 2 | `seo-area` C (new: enters, never leaves, a staging publish adds nothing, a live publish of the same release adds, import limits, foreign host, DOCTYPE) · `persistence-file-merge` (collection writes under the lock) · `upload-component` · `state-changing-get` — seconds each; group `persistence` only if the file driver is touched | the upload field, the two-step window |
| **4 — Check** | «Prüfen» on every door, the states in the release's result, the tab «Abweichungen» read-only, the job `seo-refresh` (daily), the mail, the dashboard entry | `kernel/shared/src/Seo/{AddressCheck,SeoCheckMailer}.php`; `kernel/shared/src/Config/emailConfig.inc.php` (`seoCheck`), `kernel/shared/res/view/templates/emails/seoCheck.tpl.php`; `module-backend/src/Jobs/SeoRefreshJob.php`, `Dashboard/SeoDashboard.php`; `Seo/AddressCheckController.php` and its templates; `backendConfig.inc.php` (`jobs`, `dashboard`); `docs/topics/jobs.md` (the in-request exception); `tests/seo-area.php` section D | stage 3 | `seo-area` D (new: the three states, the result per release, two releases over one `data/` — the live one never sees the other's pages, a switch and a switch back —, the guard of the job, the mail only for new deviations and never from a button, transport `file`) · `mail-standard` and `mail-redirect` (a new mail entry; the door) · `backend-dashboard` · `project-health` (dashboard contributors) · `listing` — seconds each; group `backend` (est. 1–3 min) | the step box, the tile |
| **5 — Decisions and the 301** | The window «Adresse», «Ziel wählen», the selection bar, the tab «Entschieden», the redirect on the 404 path, the log | `kernel/shared/src/Entities/AddressDecision.php`, its repository; `kernel/shared/src/Seo/AddressDecisions.php`; `kernel/core/src/Exception/ExceptionHandler.php`; `kernel/core/src/Http/Response/RedirectResponse.php`; the controller's decision actions and templates; the addendum to ADR-005 and `routing.md`; `tests/seo-area.php` section E (over PHP's built-in server, as `error-pages`) | stage 4; the base rules of §14 confirmed | `seo-area` E (new: 301 only on a 404, a living page wins, a target missing from this release's snapshot does not redirect, chain, loop, query, unknown language, POST and fetch untouched, a corrupt file still answers 404) · `error-pages` (83 checks, the 404 path changed) · `uncaught-error-status` · `routing-alias-first` · `page-cache` · `security-headers` · `form-post-csrf` · `state-changing-get` · `core-js-windows-browser` and `modal-page` (the windows) — seconds each; groups `kernel` (≈ 11 s) and `backend` (est. 1–3 min) | the window's reveal of «Ziel», the picker above the window, the row answered in place |

Stages 1 to 4 change nothing for a visitor except the two new files and the `noindex` of a thank-you
page. Only stage 5 changes what an address answers.

**What no stage may do:** fetch a URL; write on a GET; accept a target that is not a listed own address;
delete a stock row; read a path for a redirect from config or a parameter; put the client's, a project's
or a person's name into the repository.

### The harnesses in one table — to put to the owner

Nothing is run without his word. `seo-area` is new and grows by one section per stage. Single harnesses:
seconds each, except where noted. Measured in `testing.md`: the groups `kernel` + `js` together 11 s wall
(before `meta-preview-image` joined `kernel`). Not measured there: `backend` (holds a browser harness,
needs Chrome or Edge), estimated 1 to 3 minutes.

| Stage | While building (single harnesses) | Why | Rough time |
|---|---|---|---|
| 1 Heading and rule | `seo-area` A · `navigation-seeds` · `layout-module` · `frontend-starter-pages` · `site-identity` · `meta-preview-image` | the rule and the source loader; the seed; the metadata list's pages; the thank-you page; the head; the metadata controller | under 1 min |
| 2 Sitemap | `seo-area` B · `routing-alias-first` · `error-pages` · `stateless-action` · `state-changing-get` · `backend-access` · `listing` · `mail-redirect` | publish and XML; reserved routes; a missing file; the session-free file; no GET writes; roles; the lists; `MailDoor`'s rule moves into `LiveDoor` | under 1 min |
| 3 Stock | `seo-area` C · `persistence-file-merge` · `upload-component` · `state-changing-get` | the stock and the import; collection writes under the lock; the upload field; no GET writes | under 1 min |
| 4 Check | `seo-area` D · `backend-dashboard` · `project-health` · `listing` · `mail-standard` · `mail-redirect` | states, two releases over one `data/`, the job's guard, the mail; the tile; dashboard contributors; the list; a new mail entry; the door | under 1 min |
| 5 Decisions and 301 | `seo-area` E · `error-pages` · `uncaught-error-status` · `routing-alias-first` · `page-cache` · `security-headers` · `form-post-csrf` · `state-changing-get` · `core-js-windows-browser` · `modal-page` | the redirect on the 404 path; the error answers it changes; the cache; the headers; the POSTs; the windows (browser) | 1 to 2 min |
| **Once at the end, on the merged tree** | group `kernel` · group `backend` | the area groups of everything touched; their summary tables go into the report | ≈ 15 s · est. 1 to 3 min |

Not in a group run, on purpose: `mail` (its long harnesses are the mailing and newsletter modules, which
this area does not touch; the two mail harnesses it needs are named above) and `finance` (nothing of it
is touched; `--changed` would pick it because `packages/kernel/*` changes — TEST-RUN-001 — so `--changed`
is not used here).

### Manual check list (one table per deploy; the rows of the stage that is deployed)

| What changed | Where to check | What to expect |
|---|---|---|
| The menu (1) | Backend menu «Webseiten», fresh installation | the group «SEO» after «Übersetzungen» and before «Navigation», with «Metadaten»; in an existing installation «Metadaten» where it was and «SEO» at the end |
| The thank-you page (1) | the contact form's thank-you page → page source | `<meta name="robots" content="noindex">` |
| The sitemap (2) | SEO › Sitemap → «Sitemap erstellen»; then `/sitemap.xml` and `/robots.txt` in the browser | the list of pages per language; the XML with the canonical host; the thank-you page and every backend page missing; `robots.txt` names the sitemap |
| The staging door (2) | the same screen on the `next` host → «Sitemap erstellen»; then `/sitemap.xml` on `next` and on the live host | works; «Vorschau-Stand» in the toolbar; `next` serves the new sitemap, the live host still its own |
| The switch (2–4) | after a release switch: SEO › Sitemap and SEO › Check on the live host | the sitemap and the check result made on `next` are there; the stock gains the new addresses after «Sitemap erstellen» or the next night |
| The stock (3) | tab «Bestand» after a publish on the live host; «Importieren …» with an old `sitemap.xml` (also on `next`) | every published address once; the import's count and its refused lines |
| The check (4) | switch a navigation entry off, SEO › Check → «Prüfen»; the dashboard | the address under «Erreichbar, nicht in der Sitemap»; an imported old address under «Fehlt»; the tile «Webseiten» with «… Adressen zu entscheiden» and the entries Metadaten, Sitemap, Check |
| The job (4) | Service › Jobs | «SEO: Sitemap und Check», daily |
| The mail (4) | Service › E-Mail: set the recipient of «Adressen ohne Ziel»; Service › Jobs → «Jetzt starten» with an undecided «Fehlt» address; start it again | one mail naming the address; no second mail for the same address |
| Prepared on staging (5) | decide a redirect on `next` for an address that is dead on the live site; open it on the live host | 301 at once when the target exists on live; nothing when the target exists only on `next` |
| The list (4) | SEO › Check | opens on «Zu entscheiden»; «Alle» adds «Erreichbar, nicht in der Sitemap», whose rows have no checkbox and no pencil |
| A decision (5) | an address under «Fehlt» → pencil → the window with «Ziel» filled → «Weiterleiten»; open the old address in a private window | 301 to the target, the query kept; tab «Entschieden» shows who and when |
| «404» (5) | the same window → «404 …», confirm | the address answers the 404 page and is gone from «Zu entscheiden» |
| A project's own page (5) | switch a detail page off in the project's own screen, open its address | 404 or its redirect at once; if the page still shows, the project's entity lacks `invalidatesCache` |
| A living page wins (5) | decide a redirect, then switch the page on again, open it | the page, no redirect; the row says «Wieder vorhanden» |
| Undo (5) | «Entscheidung entfernen …» | the address is a deviation again after «Prüfen» |

Invisible and left to the harness: the lock around the stock write, the chain and loop rules, the guard
of the job, the refusal of a foreign host, a `DOCTYPE`, a target that is not listed.

---

## 12. Where this plan touches META-PREVIEW-IMAGE-001 (built, on main at `11fdf97a`)

| Point | Consequence |
|---|---|
| The metadata edit window | holds «Vorschaubild» and «Bildbeschreibung»; this plan leaves the window and the entity alone |
| The metadata screen moves under «SEO» | only in the menu; its address, controller and templates stay (§9.1). The built texts, help and upgrade notes say «Webseiten › Metadaten»: stage 1 writes «Webseiten › SEO › Metadaten» |
| A Drive partition «SEO» under the module key `seo` (`Seo\PreviewFolder::MODULE_KEY`) | this plan adds no module with the key `seo`; `seo` is only a URL group of `module-backend` and a group key in the seed. Nothing collides |
| `MetaDataController` | stage 1 replaces its page filter by `PublicPages`; the picture code is not touched. `meta-preview-image` is among stage 1's harnesses for that reason |
| Pages without a navigation entry | a detail page passes its own picture through its controller; the same pages reach the sitemap through a source. Two hooks of the same module, independent |
| Head partials | the picture prints in `head/social.tpl.php`, `noindex` in `head/meta.tpl.php` |

---

## 13. Later — not in this plan

- An import from a pasted list.
- A sitemap index above 50 000 addresses; the stock in a document store or a table above 20 000.
- An HTTP probe of `missing` addresses as a job (§6.1).
- The host canonicalisation half of ROUTE-REDIRECT-001 (today in `.htaccess`).
- `Disallow: /` in `robots.txt` while the site-wide block is on (SEO-NOINDEX-001 v2).
- The metadata list as a standard list: its own job (owner 2027-01-02: the tree stays for now).

---

## 14. Base rules — to be walked through with the owner on a real case before they are fixed

Other code will build on these. CLAUDE.md (owner 2026-12-30): one real project case, in his words, step
by step, before a rule goes into an ADR or into code. **Done 2027-01-02: the owner confirmed every step
in chat** — what the sitemap holds; the stock; the check (no request over the net; «Fehlt» /
«Erreichbar, nicht in der Sitemap»); the decision and the redirect (only where the answer would be 404;
a living page always wins; the target is re-checked; chains followed, a loop stays 404); the door rule
with both consequences; no preview check on staging. B1 to B8 are fixed as they stand below. The case at hand: the 60 addresses of the old site,
11 of them gone.

| # | Rule | Who builds on it |
|---|---|---|
| B1 | **Relevant** = a switched-on navigation page of a public view area, that a guest may open, or an address a source names; `#[NoIndex]` on the action or the controller class keeps a page out (§3); `#[SlugRequired]` on the action says that its bare address is no page, only what a source names below it. A page behind a login is never relevant, decided by its role, not by a list | the sitemap, the stock, the check, the metadata list (`PublicPages`), every later SEO feature |
| B2 | **An address** = the path with its language prefix, without host, query and trailing slash; each language of a page is its own address (§2) | stock, import, decisions, the 404 path |
| B3 | **The stock** takes an address at a publish on the live door or at an import and never gives one back (§5). Confirmed by the owner on a project case 2027-01-02 as «every built or imported address»; the restriction «built on the live door» follows from B7 and is owed to him in one sentence | the check; the promise «frozen» |
| B4 | **«Exists»** = the current computation knows the address. The router and the web are not asked; a module that serves pages no source names gets false «Fehlt» rows (§6.1) | the check, every project's sources |
| B5 | **A redirect applies only where the request would end without a page**; a living page always wins (§7.2) | the kernel's error path, every project redirect that is moved over |
| B6 | **A target is a currently listed own address**; chains are followed to the end, a loop answers 404 (§7.2) | the decision window, the check |
| B7 | **Every door can do everything; stock and decisions are shared, sitemap and check result belong to their release; only the live door adds built addresses to the stock, runs the daily job and mails** (§4.0). Replaces «writes only at the canonical door», which the owner's case broke 2027-01-02: a project whose live site is still the old system could not have prepared anything | every screen of the area, the release practice, the 404 path (a target must be in the answering release's snapshot) |
| B8 | **Kept out by the action's `#[NoIndex]`**, not by the menu, not by a list of paths (§3.3) | every module with a thank-you, cart or checkout page |

Walk-through script for the main session, on the project's case: (1) «Sitemap erstellen» on the new
site: which of its pages appear, which do not, and is that right — B1, B8; (2) the project's detail
pages: they are missing until its source exists — B4; (3) import the old site's `sitemap.xml`: 60
addresses, which are skipped and why — B2, B3; (4) «Prüfen»: 49 in the sitemap, 11 «Fehlt»; the switched-off
detail pages with the proposal «their overview», the old URL shape with the proposal «start page» — B4,
B6; (5) decide one, open the old address: 301; switch that page on again: the page, no redirect — B5;
(6) the whole of it on the staging door while the old system is still live, then the go-live: what acts
at once (the decisions, the release's sitemap), what follows with the first live publish (its addresses
in the stock), and a later release beside the live one — B7. All six steps were confirmed by the owner
2027-01-02.

---

## 15. The owner's answers (2027-01-02)

| # | Question | Decision |
|---|---|---|
| Q1 | «SEO» as a group inside «Webseiten» or as its own area | **Gruppe** inside «Webseiten», with Metadaten, Sitemap, Check |
| Q2 | Kept out in code only, or also a backend switch | **Code** only (`#[NoIndex]`), no backend switch |
| Q3 | The check by itself, or by the button only | by itself **once a day** («Check 1mal täglich würde reichen») and by «Prüfen» |
| Q4 | Import of a start stock | **ja**, from an uploaded `sitemap.xml`; the server fetches nothing, one host per file, whichever it is (owner 2027-01-02) |
| Q5 | How he learns of deviations | a **mail to the administrator when there is work**, besides the mark in the backend. Settled by the main session, owner's look owed: the recipient is the `seoCheck` entry of Service › E-Mail; only new undecided deviations are mailed |
| Q6 | 410 as a choice | **nein**: a target or 404 |
| Q7 | An external target | **nein**: own, currently listed addresses only |
| Q8 | Who may use the area | **Admin** only |
| Q9 | A preview check on staging | **nein, now or later** («das ist nicht praktikabel, macht es komplizierter … der Entwickler muss schlau genug sein, um zu wissen, dass etwas verloren geht»). Instead: «SEO muss auf next voll bedienbar sein» — §4.0 |

**The two consequences of §4.0, confirmed by the owner 2027-01-02** (no question is open):

1. A page built on the staging release joins the list of known addresses only once that release is live
   (the next night at the latest) — not at the click on staging.
2. A redirect decided on staging is valid for the live site at once — where the live site answers 404
   anyway and the target exists there.

**Decided on the boards (2027-01-02):** the metadata list stays the tree; «SEO» after «Übersetzungen»
and before «Navigation»; «Bestand» as the second tab of «Sitemap»; the hint «Vorschau-Stand» on a door
that is not live; both action buttons green; «Abweichungen» opens on «Zu entscheiden».

**Settled by the plan, owner informed or his look owed on the built screens:** the metadata screen keeps
its address; in an existing installation «Metadaten» and the place of «SEO» are put right by hand
(ADR-050, add-only); a switched-off navigation entry is not relevant; no decision is always allowed;
nothing can be removed from the stock; a release without a snapshot answers `/sitemap.xml` from the
current set; the 301 is fresh for one day; the query string is carried over; the button runs in the
request and does not enqueue; no `lastmod` for navigation pages; `sitemap.xml` is served while the
site-wide block is on.

---

## 16. What in the code stands against the order as worded

1. **«Links, die nicht mehr existieren»** cannot be read from the router: for a detail page only its
   action knows, at request time. «Exists» therefore means «the sitemap computation knows it» (B4), and
   the real 404 is tested where it happens, at the redirect.
2. **«404 stays 404, no redirect»** (`routing.md` ROUTE-404-PAGE-001, ADR-005 «no redirect layer») is
   the standing rule; stage 5 amends it for decided addresses.
3. **The seeds are add-only** (ADR-050): in an existing installation «Metadaten» does not move by itself.
4. **`jobs.md`: a backend trigger enqueues.** The two buttons run in the request (§4.1).
5. **`data/` is shared by the release doors** (ADR-035), and the owner wants every button to work on
   staging. Hence B7 in its new form: what is a statement about CODE (the sitemap, the check result)
   lies in the release, what is a statement about the PUBLIC (the stock, the decisions) is shared, and
   a staging build adds nothing to the stock. The developer's case («the pages are suddenly gone») is
   seen on staging by «Prüfen» before the switch, if he presses it, and on live the next night with a
   mail. No separate preview exists or will.
6. **No per-page `noindex` exists**, and the starter's thank-you page is a navigation entry: without
   `#[NoIndex]` it would be in the sitemap.
7. **An unknown language prefix answers 400**, not 404: old addresses of a language the new site lacks
   need the redirect on that path too.
8. **An address with a query string** (`/index.php?id=5`) cannot be a stock address: the page cache, the
   canonical and the router all treat the query as no part of a page.
9. ROUTE-REDIRECT-001 says «no host canonicalisation»; the shipped `.htaccess` does redirect `www` and
   `http` (lines 11-16). The topic entry is corrected with this plan's pointer.

---

## 17. As built

### Stage 1 (2027-01-02)

Built as §3 and §10 say. Differences and additions:

- `SitemapSource` has `label()`: board SEO-2 shows the word («Projekte») and §3.2 had no place for it.
- A navigation entry whose controller class or action method the code no longer has is not known to the
  current set at all. Without this the owner's own case («die Projektseiten sind plötzlich weg») would never
  show as «Fehlt» as long as the menu entry exists. The metadata list is unchanged and still shows it.
- The layout is decided per controller, not per module; a source of a module without a layout of its own is
  placed by the module's default controller.
- `seo-sitemap` and `seo-check` are seeded with their screens (stages 2 and 4), not before: a menu entry
  without a page is a dead link. An installation that stops after stage 1 has an «SEO» heading with
  «Metadaten» only, an existing one an empty heading.
- The member area's `head/meta` already prints `noindex, nofollow` on every page and was not touched.
  Consequence and open question: `metadata.md` `## known issues`, «Member pages can be listed».
- Extra classes: `ListedAddress` (one row of the set and of the snapshot), `AddressSet` (the result),
  `SitemapSourceException` (names the source).

### After stage 3: two questions settled (2027-01-02)

- **`/sitemap.xml` is `application/xml; charset=utf-8`**: `SitemapResponse`, a named exception of the
  delivery rule that takes addresses only and writes the document itself; `security.md` `## rules`.
- **A page behind a login is never relevant**: rule B1 asks the role the page needs. The member area is
  a public view area (`public: true`, `moduleRole` guest); its account pages need `customer`, its forms
  are open to guests and always print `noindex`. The forms are kept out by `#[NoIndex]` on the area's
  base controller; the attribute now works on a class, inherited.

### Stage 2 (2027-01-02)

Built as §4 and §9.2 say, except:

- The tab «Bestand» comes with stage 3 (§5); until then the toolbar has the one tab «Sitemap», and
  publishing touches no stock.
- «Sitemap erstellen» does not run the check yet (stage 4), and the list has no step box «Check».
- `$this->bytes()` delivers XML as `text/plain` (DMS-ACTIVE-001); `metadata.md` SEO-SITEMAP-TYPE-001.
- The header also names a source whose addresses were unusable or which throws; the board shows only
  the difference.
- «Erstellt …» uses the login name, as versions, imports and jobs do.
- The fence in `tests/stateless-action.php` names the two new public actions.
- Found on the way: one more class loaded per page was enough to leave the plain 404 page without
  memory after a fatal «memory exhausted» (`tests/error-pages.php` C6, red since stage 1, whose test
  list did not hold it). `ExceptionHandler::handleShutdown()` now raises the limit by 8 MB first.

### Stage 3 (2027-01-02)

Built as §5, §5.1 and §9.2 say, except:

- **The stock is no file entity.** A collection save searches every row for every row; each publish
  writes `last_listed` into every listed row. Measured: 2000 rows 0.1 s, 5000 rows 0.6 s, so about ten
  seconds at the 20 000 of §5, under a lock others wait two seconds for. Now one file keyed by address,
  read and written once under the same lock.
- The row has no `mailed_at` yet; stage 4 adds it. Keys `AddressStock` does not know survive a write.
- The live door adds to the stock BEFORE it stores the sitemap, so nothing is public that the stock does
  not know.
- The check does not run after an import (stage 4); «Stand» is «nicht geprüft» for every address.
- «Importieren» writes only the file that was checked; another file is checked again first.
- «Importieren …» is a button, not a link: the window has no page form of its own.
- The list of refused addresses shows the first 100 and how many more there are.
- For stage 4: an imported `/` and this site's `/home` are two addresses in the stock; the check must
  know that `/` is served (`metadata.md` `## known issues`).

### Stage 4 (2027-01-02)

Built as §6 and §9.3 say, except:

- The result holds what was FOUND per address; the decisions are read beside it. A decision or its removal
  shows at once, not after the next check.
- «One served address» is a rule, not the one case `/`: every other address of a page that answers (a second
  alias, the technical path, the default language with its prefix) counts as that page.
- The chain: a target that is gone but was redirected itself is no «Ziel fehlt».
- The mark `mailed_at` is taken back as soon as an address needs no decision, so a page that goes, comes back
  and goes again is mailed again. The mail names fifty addresses of each kind.
- The sentence «Diese Nachricht wurde maschinell erstellt.» comes from the mail layout.
- The tab «Entschieden», the selection, the pencil and the bar come with stage 5.
- The job does nothing under DEBUG and without `canonicalBaseUrl`.

### Stage 5 (2027-01-02)

Built as §7, §8 and §9.3 say, except:

- The decisions are no file entity but ONE file keyed by address, like the stock and for its reason (a bulk decision touches many
  rows, a collection save grows with the square). `AddressDecisions` clears APCu and the page cache itself, as `invalidatesCache` does.
- No map in `DataCache`: a request that found no page reads `decisions.json`, the sitemap only when the address has a target.
  Nothing can be stale, and a 404 renders a page anyway.
- A target must stand in the current set AND in the sitemap of this release, not only in the current set (§7.2): otherwise a saved
  redirect would stay a 404 until the next publish. List, proposal and check of the posted value share this one rule.
- Chosen with «Ziel wechseln», as on the board, not «Wählen …» (§9.3).
- The list reloads after a decision instead of changing the row in place: the count, the paging and the other rows change with it.
- «Vorschlag übernehmen» is a page form and returns to the same search; the board has no confirm for it.
- An address travels as a short key (`AddressPath::key()`), fifty long ones would not fit into the address of the confirm.
- The entity token covers the confirm of several addresses too: it names all of them.
- «Entscheidung entfernen» keeps the sentence of the board («nach dem nächsten Check»); the address is back at once.

### After the review (2027-01-02)

Five low findings of an independent review, fixed with checks that were red before:

- The redirect sends only an own address in its one spelling, never the address asked for, whatever `decisions.json` and the
  sitemap hold.
- A 404 builds the object of its own row only. An unreadable row costs its own address the decision, and the check names it.
  Reading the file stays (0.8 ms for 1000 decisions, 3.3 ms for 5000): a copy in `DataCache` would not reach APCu from a 404,
  which ends before the flush, and saves little.
- «Leads back to the address» is judged under the write lock.
- Not `DataCache` for an hour (§4.2) but five minutes in the release's `var/cache`, the failure too: without APCu every guest
  request computed the set. A throwing source answers 503 with `Retry-After`, no longer 500.
- The page cache of the other door: no case of its own, recorded as CACHE-PAGE-DOORS-001 (`cache.md`).

Found on the way: in a release without a published sitemap no decided address was redirected when the routing had failed,
because the template helpers were not loaded then. Fixed in `CurrentAddresses::compute()`.
