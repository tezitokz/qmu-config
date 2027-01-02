# QMU Config

Public, versioned data package for Kumo. It contains company profiles, labels,
logos, avatars, Email card artwork, GEO/language matrices, workflow links and the
slot image catalog. Optional email layouts are inert HTML data. It contains no
executable code and no private user drafts or personal settings.

## Install

Open **Settings → Config → Update config**. For a manual installation,
download [`qmu-company-config.zip`](https://github.com/tezitokz/qmu-config/releases/latest/download/qmu-company-config.zip)
and choose **Install from ZIP**.

The current package version is **13**. Kumo keeps drafts and personal settings
when this package is installed, replaced or reset.

## Package layout

- `qmu/config.json` — versioned configuration and public image references;
- `qmu/profiles/` — company-specific logos, avatars and bundled card artwork;
- `qmu/email-games/` — default Email game images;
- `qmu/bell-icons/` — configurable notification artwork;
- `qmu/core-layouts/` — company Email reference layouts;
- `qmu/catalogs/` — slot image catalog;
- `qmu-company-config.zip` — ready-to-install package.

## January 2, 2027 — PIN-UP report filters (v3.0.49)

All nine PIN-UP Tableau links now select only the COM license.
Country selections, including Kazakhstan, stay separate. PINCO and
Zazino keep their own report filters. Refresh the package through
**Settings → Config → Update config**. Format 13 is unchanged.

## January 2, 2027 — Project documents (v3.0.48)

Update Kumo first, then choose **Settings → Config → Update config**.
Each project now opens its own Jira dashboard, BO, reference sheets and
filtered Tableau reports. PIN-UP and PINCO have separate segment pages.
Zazino has no legacy segment link. Bell, Toast and Pop-up open directly,
and WhatsApp and Telegram share a single report.

The package keeps format 13. PIN-UP uses the top-level defaults. PINCO and
Zazino supply their own lists. The previous shared list is migration data
for updating saved cards in PIN-UP. Home pins follow the active project.
The installer and Workspace checks cover upgrades, reinstalling the ZIP
and switching between the three catalogs.

## December 27, 2026 — Zazino avatar (v3.0.47)

The Zazino robot appears closer against a blue twilight sky. Its shoulders now extend to the bottom edge and the cloud antenna fits inside the circular portrait.

Only the Zazino default image changed. This update keeps format 13 and all avatar IDs.
Choose **Settings → Config → Update config** to refresh the artwork. Your profile photo and saved avatar choices stay in place.

## December 27, 2026 — PIN-UP avatar (v3.0.46)

The default PIN-UP portrait now shows a vinyl cloud wearing sunglasses, a red hoodie and a green jacket.
Only this image changed. PINCO and Zazino keep their current portraits.

The package keeps format 13, the existing avatar IDs and all alternative portraits.
Choose **Settings → Config → Update config** in Kumo to install the new artwork.
Custom profile photos and personal avatar selections stay in place.

## December 27, 2026 — Project avatars (v3.0.45)

The default PINCO avatar is a plush bunny with a target on its headphones.
The illustrated Zazino robot now fits its cloud antenna inside the circular portrait.

The package keeps format 13, the existing avatar IDs and all alternative portraits.
Choose **Settings → Config → Update config** in Kumo to install the new artwork.
Custom profile photos and personal avatar selections stay in place.

## December 27, 2026 — Zazino SMS wrapper domains (v3.0.44)

The Zazino profile adds 34 SMS wrapper domains in the order shown in BO.
The list supplies choices without changing the selected domain or adding
country restrictions. Configuration format 13 remains compatible.

Update Kumo to 0.23.514 or later. Then choose **Settings → Config → Update config**
to refresh the package.

## December 22, 2026 — Notification artwork (v3.0.43)

Use Kumo 0.23.452 or later and reinstall via **Settings → Config → Update from GitHub**.
The Zazino profile adds 11 Bell icons (50 × 50), 12 Toast images (176 × 176)
and 48 Pop-up images (496 × 400) across Casino, Sport and E-Sport.
Every selection includes a transparent PNG and WebP pair below 200 KB per file.
Images retain their proportions. The format remains 13.

## December 21, 2026 — Tournament artwork (v3.0.42)

Kumo 0.23.435 uses the optional trophy image on BO tournament prize panels.
Refresh **Settings → Config → Update from GitHub** for the artwork.
Format 13 remains compatible. Campaign banners are selected separately.

## December 21, 2026 — BO Email (v3.0.41)

Use Kumo 0.23.434 or later. Refresh **Settings → Config → Update from GitHub**
even if the existing package uses format 13. The format is unchanged.

The additional BO profile includes four country settings, five email
languages, a separate Russian mail.ru layout, regional currency formatting,
test variants and card artwork. Reinstalling preserves settings and drafts.
Enable **Settings → Email → Kumo in BO** for the selected project and reload BO.

## December 18, 2026 — Configuration 13 (v3.0.40)

Update Kumo to **0.23.430** and install format **13** in Settings → Config.
The PINCO profile adds English to Russian and Kazakh for Poker notifications
targeting RU and KZ together. The rule covers Push, NC Bell, NC Toast and
Pop-up. It uses the English source copy. Other products, single-country
tasks, SMS and Email keep their existing language settings.

## December 12, 2026 — Configuration 12 (v3.0.39)

Kumo **0.23.384** requires format **12**. Update Kumo, then use
Settings → Config to download and install the current ZIP. The package
update keeps saved work and settings.

The format marker advances from 11 to 12. The other 624 package entries
retain the v3.0.38 bytes.

## December 8, 2026 — PINCO Pop-up artwork (v3.0.38)

PINCO Pop-up can select from 181 public PNG/WebP image pairs across Casino,
Sport, E-Sport, Poker, SMM, Random, Canada and Thematic. The catalog uses the
496 × 400 Pop-up variants from the public image CDN. Kumo 0.23.371 shows the
gallery when Image has no Drive folder. A selected image supplies both formats
to the unsaved BO draft.

This is a compatible addition to format 11. The other 624 ZIP entries are
byte-identical to v3.0.37. Download and reinstall the latest ZIP through
Settings → Config after updating Kumo.

## November 11, 2026 — PINCO regional currency profiles (v3.0.37)

PINCO currency profiles follow the task's country. Russian copy for Central
Asia offers the corresponding local currencies; Turkish copy in the Azerbaijan
profile uses AZN. Standalone Turkey continues to use TRY. USD and EUR are
available alongside each profile's local currencies. Existing inactive values,
language copies, templates and artwork are retained.

Currency formatting uses the configured units and positions: RUB, KZT, AZN,
KGS, UZS and TJS after the amount; TRY, CAD, USD and EUR before it. UZS uses
`SO’M`. These compatible data changes retain configuration format **11**.
All **624 other ZIP entries** are byte-identical to v3.0.36.

Kumo **0.23.304** also aligns the automatic NC Bell, Toast, Pop-up and Push
language plan with the eight supported PINCO countries. Native aliases are
KK for KZ, KY for KG and TG for TJ. AZ uses RU/AZ/TR; Canada uses exact EN/FR
without substituting EN-CA/FR-CA. Those workflow changes require the updated
extension; installing configuration alone does not update code.

Download and **reinstall the latest ZIP through Settings → Config**, then
reload the updated extension and BO page. Tested installation and reinstallation
preserve settings, tasks, drafts, notes, saved emails and editor recovery.
Authenticated native language/CMS catalogs were read without saving a campaign;
import and currency creation workflows are checked in isolated MV3 fixtures.

## November 10, 2026 — Configuration 11 (v3.0.36)

Kumo **0.23.297** requires configuration format **11**, as requested by the
owner. Update Kumo first, then download and reinstall this package through
Settings → Config. Older packages remain stored and show an update request;
settings, tasks, drafts, notes, saved emails and editor recovery are preserved.

Only the format marker changes from 10 to 11. All profiles, language/currency
data, templates and artwork remain unchanged. The other **624 ZIP entries**
are byte-identical to v3.0.35, including the **111 Bell** and **104 Toast**
PINCO image pairs. Installing this package does not update extension code.

## November 10, 2026 — Updated PINCO notification artwork (v3.0.35)

The PINCO libraries now contain **111 Bell** and **104 Toast** PNG/WebP pairs.
Current Casino, Sport, E-sport, Poker, AWOL and event artwork replaces the basic
icons and expands the picker. Names and category aliases support search; ordinary
FS, FB, quiz and cashback names resolve before seasonal variants. Existing saved
image IDs remain valid, including four earlier choices without a current replacement.

The source library's second collection is **NC Toast**. It is connected to Toast;
Pop-up continues to use the campaign's explicit banner artwork. These collections
do not replace each other's images. The primary project's libraries are unchanged.

All pairs satisfy the native BO limits: at most **50 × 50** for Bell and
**176 × 176** for Toast, below **200 KB** per file. Twelve oversized source files
were reduced proportionally with transparency preserved. Other source bytes and
all unrelated package data remain unchanged. Images are bundled in the ZIP;
selecting or filling them does not require a Drive request.

This is a compatible data update: format remains **10**. Download the latest ZIP,
**reinstall it through Kumo Settings → Config → Install config**, and reload BO.
A compatible-format badge does not automatically install new library contents.
Settings, tasks, drafts, notes, saved emails and editor recovery remain intact.

Validation covers all 422 replacement/new image files, package boundaries and
hashes, the supported MV3 installer/reinstaller, all gallery images, search and
keyboard selection, selection recovery, PNG/WebP file assignment and repeat
idempotence in isolated BO fixtures. Native BO size validation was inspected;
the new library was not submitted through a production campaign.

## November 7, 2026 — Configuration 10 (v3.0.34)

Kumo **0.23.284** requires configuration format **10**. Update Kumo first,
then download and reinstall this package through Settings → Config. Older
packages show an update request without deleting drafts or preferences.

This release changes only the format marker from 9 to 10, as requested by
the owner. All profiles, language/currency data, templates and artwork are
preserved. The other 244 ZIP entries are byte-identical to v3.0.33. Installing
the configuration replaces only its own record; tasks, notes, saved email
projects and editor recovery buffers remain.

## November 6, 2026 — India / Bangladesh promo emails (v3.0.33)

Select IN / BD under Email GEO for the primary company profile. English
supplies the layout. Hindi and Bengali use their own copy and localized
unsubscribe text. For a currency variable, India uses INR (Indian Rupee)
and Bangladesh uses BDT (Taka). English serves both countries.

Install the ZIP through Kumo Settings → Config and reload BO. Format **9**
is compatible with the current installer. Core 0.23.280 adds the English
layout and coupon checks and formats the two currencies in lakh/crore groups.
The package adds language and profile data to the existing configuration.
All 244 other ZIP entries retain their previous bytes.

## November 5, 2026 — WL Bell and Toast libraries (v3.0.32)

The WL/PINCO profile adds 11 Bell and 14 Toast PNG/WebP pairs supplied by the
owner. Original image bytes, transparency and sizes are retained: Bell 50 × 50,
Toast 176 × 176. The existing primary-profile collections and every other
configuration value are preserved. No executable code is included.

Use local Kumo **0.23.273** or later for installed WL libraries. Bell uses the
existing picker and selection rules; Toast has its own picker and saved choice.
Task icon folders are no longer read during source import. Pop-up still uses
its explicit design-folder link. The communication Admin gate remains required.
This optional addition keeps configuration format **9**.

Reload the updated unpacked extension, download the latest ZIP and **reinstall
it in Kumo Settings → Config**, then reload the work page. Installation replaces
only configuration data and preserves personal settings, tasks, drafts, notes,
saved email projects and BO editor buffers. Installing config does not update
extension code. Production campaign saving/scheduling is not exercised.

Validation: all 50 delivered images decode in isolated MV3. Gallery search,
keyboard choice, recovery, intentional removal and paired native-file uploads
pass. The supported installer/reinstaller preserves tested user buffers. The
primary Toast collection and Pop-up copy/unsaved Fill path pass separately.
All 194 pre-existing non-config ZIP entries remain byte-identical.

## October 28, 2026 — Canada social destinations (v3.0.31)

WL/PINCO Canada supplies scoped BO Internal link destinations for the existing
`%%fb%%` Facebook and `%%inst%%` Instagram macros. The updated BO constructor
keeps these macros in HTML and fills their destinations after Content Update
when the corresponding icons are enabled. Application keeps `/mobile`.
Existing manually filled BO destinations remain intact. Other GEOs and profiles
are unchanged. Reload the updated Kumo extension and reinstall this package.
This is an optional data addition; package format remains **9**.

## October 28, 2026 — Canada USD (v3.0.30)

WL/PINCO Canada adds USD after CAD to Currency fields for both English and
French source translations and their existing EN-CA/EN/FR-CA copies. CAD uses
C$ and USD uses $, with ISO currency codes for Subject/Preheader rules. This
compatible data update retains format **9**, the existing language mapping,
Canada GEO and all previous profiles, catalogs, templates and artwork.

Reinstall the latest ZIP through **Kumo Settings → Config**. Installation keeps
settings, tasks, drafts, notes, saved emails and separate BO buffers. Local Kumo
**0.23.216** also preserves regional composed state after Update, supports the
Canada/PIN-UP AZ Custom value mode and defaults Canada to a custom banner URL.
These editor fixes require the updated extension as well as this data package.

## October 27, 2026 — Four additional slot catalog entries (v3.0.29)

The slot catalog adds the supplied names, game IDs and existing PNG artwork:

- AFRICAN BUFFALO 5000 — 134507;
- APHRODITES BLESSING — 134510;
- CLEOPATRA'S FORTUNE WAYS — 108998;
- MR DIAMOND DELUXE — 134509.

This compatible data update keeps configuration format **9**. The catalog now
contains 505 slots; all previous entries, profiles, templates, currencies and
bundled artwork are preserved. All four supplied images return PNG at 250 × 197.
Reinstall the latest ZIP in **Kumo Settings → Config** to load the new entries.
Installation preserves settings, tasks, notes, saved emails and editor buffers.

## October 27, 2026 — TUK additional RUB currency (v3.0.28)

WL/PINCO TUK adds Russian Ruble (RUB) after TJS, KGS and UZS in Email
Currency fields, including the linked Subject/Preheader amount. RUB remains
available alongside each selected existing translation. GEO selection and
independent RU/TJ/KG/UZ copy keep their existing rules; Russia is not selected
by this additional currency. Existing inactive amounts remain recoverable.

This compatible data update keeps configuration format **9**. Use local Kumo
**0.23.202** or later containing the TUK currency fix, reload the extension and BO, then
reinstall the latest ZIP in **Kumo Settings → Config**. Installing configuration
preserves settings, tasks, notes, saved emails and separate editor buffers.
Other profiles, catalogs, templates and artwork are unchanged.

## October 27, 2026 — Scheduled release configuration (v3.0.27)

Configuration 9 accompanies the scheduled Kumo 0.23.178 feature release on
27 October 2026 at 14:00 UTC. Install that core build first, then reinstall this
ZIP through Settings → Config. The prepared core accepts this package before
activation; older core versions requiring format 8 do not.

All three profiles, catalogs, templates, avatars and the 32 Toast PNG/WebP pairs
are preserved. The compact profile now owns its VK artwork URL instead of the
core bundle. The format requirement advances to 9 at the owner's request.
Installation replaces only configuration-owned data and preserves user work.

## October 24, 2026 — PIN-UP Toast artwork (v3.0.26)

The PIN-UP profile adds 32 Toast image pairs with English names and searchable
Russian aliases: 15 supplied Extra artworks at their original 176 × 176 size
and 17 standard artworks resized from 120 × 120 to 176 × 176. PNG/WebP files
retain transparency. Resizing preserves the original design without generating
new detail. Other profiles and the Bell collection are unchanged.

This compatible optional data update keeps configuration format **8**.
The Toast picker requires Kumo **0.23.162** or later; installing configuration
does not update extension code. Download the latest ZIP and reinstall it in
**Settings → Config**. User drafts and preferences are preserved.

## October 17, 2026 — Configuration 8 (v3.0.25)

Kumo 0.23.64 requires configuration version 8 at the owner's request. This
release increments the required package version; the existing profiles,
catalogs, templates, artwork and defaults are unchanged.

Update Kumo first, then download the latest ZIP and reinstall it through
**Kumo Settings → Config → Install config**. Installation replaces configuration
only and preserves personal settings, tasks, drafts, notes and saved emails.

## October 16, 2026 — PIN-UP Send Test GEO groups (v3.0.24)

PIN-UP now configures optional Send Test groups for KG/TJ, Africa (NG/KE/CD),
LATAM (CL/MX/EC/BO/GT/HN/NI) and IN/BD. Each test keeps its country, exact
authored language and matching currency. Africa includes local-currency and
USD variants. Regional Spanish/English/French codes stay separate; variants
absent from the actual BO email are never added to the send plan.

Use **Kumo 0.23.57 or later** for the additional groups. The original seven
KZ/UZ/AZ variants remain in the base matrix so earlier compatible cores can
install this package and retain their existing Send Test scope. Format remains
**7**. PINCO, ZAZINO, artwork, templates and all other configuration values
are unchanged. Reinstall the latest ZIP through Kumo Settings, then reload BO.
Personal settings, tasks, notes, projects and editor recovery are preserved.

Validation covers package parsing/materialization, original non-config ZIP
entry bytes, compatibility with the previous core parser, isolated MV3
installation/reinstallation, old and new BO dialog components, explicit
country scopes, exact native-language filtering, mocked request bytes,
failure/retry and responsive long lists. Production catalogs were inspected
without sending mail; delivery and recipient rendering are outside this check.

## October 13, 2026 — PIN-UP AZ CTA weight (v3.0.23)

The PIN-UP AZ profile now declares `features.ctaWeight: 400`: new administration
Email buttons use Regular in RU, AZ and EN. Other profiles retain the core's
Medium (500) default. Kumo **0.23.26** reads this optional setting and fixes the
Weight control so an explicit change follows Sync all into every prepared
language and exported HTML. Existing authored emails retain their chosen styling.

This is a compatible data update; configuration format remains **7**. Every
other configuration value and all 130 other ZIP entries are preserved.
Reinstall the latest ZIP through **Kumo Settings → Config → Install config**,
then reload the updated local extension and BO page. Installation and
reinstallation preserve user settings, drafts, notes, saved projects and BO
buffers. Older compatible cores ignore this optional default.

Validation: supported package parsing/materialization, exact archive comparison,
Kumo Node regressions and isolated MV3 installation/reinstallation and BO builds
for standard and AZ profiles, with exact synthetic source, rendered font weights,
all-language synchronization and exported HTML. Authenticated production BO and
email-client delivery are outside these checks.

## October 13, 2026 — Required configuration format 7 (v3.0.22)

The package now declares configuration format **7**, matching **Kumo 0.23.20**.
Only the version integer changes inside the ZIP. Every profile, language,
currency, asset, layout and other configuration value from v3.0.21 is preserved.

Download the latest ZIP and reinstall it through **Kumo Settings → Config →
Install config**. Installation retains settings, drafts, notes, saved projects
and BO working buffers. Older Kumo builds requiring format 6 reject this package.

Validation: all 131 ZIP entries checked; only qmu/config.json differs from the
previous release. The supported validator and an isolated MV3 installation check
verify format-7 compatibility, dismissal of the update request and preservation
of user work. No production campaign or Chrome Web Store rollout is exercised.

## October 12, 2026 — Selected-language variable scopes (v3.0.21)

BO currency and GEO rules now follow the selected COM translations. Central Asia
keeps KZT for Kazakh, UZS for Uzbek, KGS for Kyrgyz and TJS for Tajik; ordinary
Russian copy does not add an extra country. Africa keeps only the countries of
its selected English, French and Swahili versions. Regional BO documents such
as ES-MX and EN-KE have explicit country scopes. Existing PINCO RU-only and
Mail.ru rules remain unchanged.

Use Kumo 0.23.18 or later for regional-document scopes. Configuration format
remains **6**; this compatible data update introduces an optional inert catalog
field. Earlier format-6 cores can install the package and ignore that field.
Reinstall the latest ZIP through Kumo Settings. Stored amounts for languages
that are temporarily unselected remain in local drafts and are omitted from
export/import. All artwork, layouts, other profiles and default values are
preserved; no credentials or executable code are included.

## October 9, 2026 — Required configuration format 6 (v3.0.20)

By explicit owner request, configVersion advances from **5 to 6** together with
Kumo's required version. Use **Kumo 0.22.104 or later**. The data schema and every
profile, language, currency, asset, layout and PINCO test matrix from v3.0.19
are preserved; only the version integer changes inside the ZIP.

Kumo now reminds operators in Jira, BO and Workspace to update an incompatible
configuration after a core update. The action opens Settings → Config; Later
keeps a compact menu entry on the work page. Installing the required ZIP clears
the reminder across open surfaces. Previous configuration and user work are
retained until replacement; installing replaces only configuration-owned state.

Reinstall the ZIP through **Kumo Settings → Config → Install config** after
loading core 0.22.104. Earlier cores requiring format 5 reject this package.
Validation: supported validator, 131 stored ZIP entries, actual isolated MV3
install/reinstall and 5→6 reminder checks with user-data preservation. No
production campaign or Chrome Web Store rollout was exercised.

## October 9, 2026 — PIN-UP Kyrgyzstan and Tajikistan (v3.0.19)

The Central Asia Email pack now offers **RU, KZ, UZ, KG, TJ** in that order.
KG uses BO language **KY** and currency **KGS / Som / ⊆**; TJ uses **TG** and
**TJS / Somoni / SM**. The PIN-UP variable catalog includes Kazakhstan,
Uzbekistan, Kyrgyzstan and Tajikistan and all four currencies. Kyrgyz and Tajik
footer copy keeps PIN-UP branding and the existing unsubscribe/link structure.
PINCO language catalogs, Send Test matrices, artwork, layouts and all other
package data remain unchanged.

Use **Kumo 0.22.103 or later** for KG/TJ task parsing, Pop-up/NC currency fields
and bidirectional main BO editor language synchronization. Configuration format
remains **5**. Reinstall this ZIP through **Kumo Settings → Config → Install
config**; user-owned settings, tasks, drafts, notes, saved projects and recovery
buffers are retained.

Validation: supported package validation and an isolated unpacked MV3 installer
read all 131 Store-compressed entries, including install/reinstall preservation.
Only qmu/config.json differs inside the ZIP. Isolated editor checks cover five
independent language versions, native KY/TG, shared KGS/TJS amounts, GEO fields,
all-language BO Update, Workspace editing, source import and native variable
drawers. The authenticated PIN-UP language menu was read to confirm KY/TG.
No production campaign was changed or scheduled; email-client delivery is
unverified.

## October 8, 2026 — PINCO Send Test variants (v3.0.18)

Adds a separate Send Test matrix for RU/KZ, AZ/TR, TUK and Canada. Ordinary
RU/KZ tests are RU/RU, KZ/RU and KZ/KK. An optional Poker group adds RU/EN
and KZ/EN. AZ also supports TR, while TR uses TR; TUK uses native UZ, KY,
TG and RU codes. Canada uses EN, EN-CA and FR-CA. Each country keeps its
own currency. Only language versions present in the selected BO email are
shown. Email names select their own GEO before a shared campaign's countries.

Use **Kumo 0.22.87 or later** for the new Send Test controls. Configuration
format remains **5**; older compatible cores ignore the optional field. This
matrix is independent from editor language/import catalogs. Existing profiles,
artwork, layouts, assets and user settings/recovery data are preserved.
Reinstall the latest ZIP through **Kumo Settings → Config → Install config**.

Validation: the supported validator and an isolated unpacked MV3 installer
read all 131 Store-compressed entries and preserve user-owned state on install
and reinstall. Only qmu/config.json differs inside the ZIP. Real PINCO BO menus
were read to confirm EN/KK/RU, AZ/EN/RU/TR, KY/RU/TG/UZ and EN/EN-CA/FR-CA.
Isolated Send Test checks cover clicks, keyboard toggles, native language
filtering, optional English, partial failures/retries and exact mocked gRPC
requests. No production test email was sent; email-client delivery is unverified.

## October 8, 2026 — Optional PINCO English (v3.0.17)

The ordinary PINCO RU/KZ email pack now offers RU, KZ, optional EN, then the
standalone mail.ru version. EN uses the existing RU/KZ country and RUB/KZT
currency catalogs. mail.ru remains exclusive; all other profiles, footers,
artwork, layouts and original asset bytes are preserved.

Configuration format remains **5**. This is a compatible data update; older
compatible cores can read the added language. Use **Kumo 0.22.84 or later** for
Mail.ru-owned automatic dates and the independent English Pacific date values.
Reinstall the latest ZIP through **Kumo Settings → Config → Install config**.
User settings, tasks, drafts, notes, saved email projects and BO recovery buffers
are retained.

Validation: the supported validator materializes all 131 Store-compressed entries;
only qmu/config.json differs from v3.0.16. An isolated MV3 verifies installation
and reinstallation with user-data preservation. Workspace builds RU/KZ/EN from
this actual ZIP and checks mail.ru exclusivity. Isolated BO checks Mail.ru and
RU/KZ/EN date ownership, Pacific daylight/standard time, native GEO imports,
Undo/Redo and recovery. Campaign Save/Schedule counters remain zero. Production
BO and delivery through email clients are outside these checks.

## October 6, 2026 — Company workflow data in configuration (v3.0.16)

Company workflow defaults now live in this package rather than in the Kumo core:
four document/link groups with 33 links, 31 notification-artwork entries with
their 62 original PNG/WebP files, and three original Email reference layouts.
The optional top-level fields are `defaultDocuments`, `bellImages` and
`emailCoreLayouts`. All existing profiles, GEO/language routes, artwork, catalogs,
regional Spanish mappings and six shared reference templates are preserved.

Use **Kumo 0.22.68 or later** to read these optional fields. Older compatible
cores ignore them. Configuration format remains **5**; this is a compatible data
update. Reinstall the latest ZIP through **Kumo Settings → Config → Install
config** to receive the company defaults. Existing drafts, document edits,
favorites, notes and personal settings are retained. No company credentials or
private user content are added to this public package.

Validation: the package retains Store compression, all bundled assets are
materialized by the Kumo validator, and original artwork/layout bytes are checked
against their source. Installation replaces only the configuration-owned record.
An isolated unpacked MV3 browser verifies installation and reinstallation,
preservation of existing user records, and configured Workspace/project defaults.
Authenticated company sites and email-client delivery are outside this check.

## October 5, 2026 — LATAM BO regional Spanish (v3.0.15)

One source ES email now fills only ES-CL, ES-MX, ES-EC, ES-BO, ES-GT, ES-HN
and ES-NI in BO. Generic ES is no longer a destination. Independent EN remains
optional. ES stays available as the source language in both Kumo editors;
country/currency catalogs, logo URLs and other GEO routes are preserved.

Reinstall the latest ZIP in Kumo Settings → Config. Format remains **5** and
existing drafts and personal settings are retained. Existing compatible cores
use the updated destinations; local Kumo **0.22.50** also lists them in the BO
language step. On a successful import, an old generic ES tab is backed up and
removed by the existing extra-language cleanup. Failed imports retain the tab.

Validation: 88 focused Kumo language/import/routing and configuration regressions,
package parsing/materialization and Store compression checks, plus isolated
unpacked Chromium LATAM imports with ES-only and ES+EN sources. Authenticated
production BO is not covered.

## October 5, 2026 — ZAZINO reference layouts (v3.0.14)

Collected all seven exact HTML exports from the supplied ZAZINO Stripo account.
Six ready examples are installed once into **Reference layouts** in the shared
Workspace/BO email library: base, single bonus, dual bonus, dual bonus with timer,
timer without a bonus image, and Android. The seventh base-2 example remains in
`qmu/profiles/company-3/email-templates/originals/` as a reference. The manifest
records source URL, names, export options and SHA-256 for each unmodified original.
Adapted layouts preserve the authored tables, responsive styles, Outlook buttons,
logo, banner, timer and footer. Blank campaign URLs gain editable placeholders;
unsubscribe uses `{{{unsubscribe}}}` and Android uses `%%Android%%`.

ZAZINO now has its own RU/KZ/KG/AZ language profile, removing inherited PIN-UP GEO
routes. AZ is available for future supplied copy; no AZ example or translation
has been fabricated. Templates contain the original placeholder/mixed-language
campaign copy. The supplied Russian legal footer is retained in every language
until reviewed translations are provided. Instagram, Telegram, Viber, VK and X retain their supplied artwork and selectable destinations.
A bonus image can be added or removed independently of its title, description
and CTA. Company design, shell and template HTML are optional format-5 data.

Use **Kumo 0.22.48 or later**. Older compatible cores ignore these optional fields.
Reinstall the latest ZIP in Kumo Settings → Config, select ZAZINO and its new
language profile, then reload the updated local extension. Existing edits, trash,
folders and recovery buffers remain intact; references are never overwritten on
reinstallation. Native ZAZINO BO host integration requires a verified origin and
is not added by this package. The BO editor surface is checked in an isolated
extension profile; production BO and email-client delivery are not verified.

Validated by package parsing/materialization, original-file hashes, 737 Kumo
node tests and real unpacked Chromium scenarios in both email editors. Countdown
slots and their original URLs are preserved; the timer service itself is not
live-tested. Other companies' artwork, configuration and language routes remain
unchanged. The package retains Store compression and configuration format **5**.

## October 3, 2026 — PINCO Canada audit (v3.0.13)

Adds the exact AWOL and deposit-match card backgrounds observed in Finished
emails 102587/102601 and 102532. Automatic matches are scoped to compact-ca
through optional geoKeywords. Other PINCO GEO matches and all PIN-UP assets
are unchanged. French inherits the artwork selected by primary English.

Use local Kumo 0.22.40 or later for automatic GEO matches. Older compatible
cores ignore geoKeywords and leave these new assets available for manual use.
Format remains 5. Reinstall the latest configuration in Kumo Settings.

## October 3, 2026 — PINCO AZ/TR audit (v3.0.12)

Adds the exact `fs124.png` combined FS/bonus artwork observed in Finished
email 103065. Its complete `100 spin + %100 Bonus` keyword avoids replacing
ordinary FS cards. Kumo 0.22.37 selects the most specific configured match;
Turkish singular `spin` also recognizes existing FS assets.

Existing Bonus Money and Sport FB artwork now has explicit `nakit/cash/кэш` and `freebet/ФБ` keywords. These select standard semantic artwork; a Welcome design without a send ID still needs a visual match.

The data format remains version 5. Reinstall the latest configuration through
Kumo Settings → Config. Existing profiles, languages, currencies, drafts and
personal settings are preserved. Production campaign copy and dates are not
modified by installing this package.

## October 2, 2026 — PINCO BO Email (v3.0.11)

PINCO binds to `https://bo.pincowin.tech`; PIN-UP binds to its existing BO host.
PINCO AZ adds optional Turkish last (RU / AZ / EN / TR); standalone TR and TUK
languages are preserved. Internal KG/TJ map to native KY/TG. One Canadian EN
fills both EN-CA and EN; independent, optional FR fills FR-CA. NC remains disabled
for PINCO.

The Central Asia profile is named TUK. Its existing internal ID is preserved
for saved projects and draft recovery.
TUK uses selected TJ/KG/UZ currencies (TJS/KGS/UZS). Its shared Russian translation
does not add RUB or a Russian GEO; historical shared native variables are not
treated as the TUK currency catalog.

Selected translations control exported Currency/GEO values. Without TR in AZ,
TRY/TR are omitted; without TJ in TUK, TJS/TJ are omitted. Saved inactive values
remain recoverable. PINCO defines its observed currency units, with prefixes
for CAD/TRY; already authored symbols, ISO codes and HTML entities are retained.
RU/KZ use VK/Telegram social presets, Canada uses Instagram/Facebook. Other
PINCO profiles have no automatic social presets; authored blocks are preserved.

All eight PINCO Currency labels were read in native BO: RUB — Russian Ruble,
KZT — Kazakhstani Tenge, KGS — Som, TJS — Somoni, UZS — Uzbekistan Sum,
AZN — Azerbaijanian Manat, CAD — Canadian Dollar, TRY — Turkish lira.
PIN-UP retains its own KZT label Tenge. Native destination labels are Main
Casino game ID and Internal link; Android uses /mobile.

Requires Kumo 0.22.29 for the host integration. Format remains 5 and all six
existing Email game images are preserved. The package uses Store compression.
Verified by config validation, 662 core node tests, eight isolated unpacked MV3
PINCO import scenarios (including omitted FR/TR/TJ and social presets) and native
Currency/GEO drawer fixtures. Ten examples per GEO and live catalogs were read
without saving or scheduling campaigns.

Download the latest release ZIP and **reinstall it in Kumo Settings → Config**.
Existing drafts and personal settings are preserved. Updating config does not
update extension code; reload the updated extension and BO page separately.

PIN-UP and PINCO artwork are deliberately stored as separate profile
collections. PINCO card references are additionally grouped by vertical in
`qmu/config.json`.

## September 22, 2026 — PINCO language packs

PINCO retains RU / KZ and standalone mail.ru. TUK adds RU (primary), TJ, KG and UZ. AZ adds RU (primary), AZ and EN without the other brands' crypto-banner requirement. Canada is visible but disabled until its language list is confirmed. TJ uses HTML language `tg` and KG uses `ky`; no unknown TG option is introduced.

This is a compatible data update; configVersion remains 3. Install the refreshed ZIP through Kumo Settings. Drafts and personal settings are preserved.

## Email card URL repair

All 25 primary-project card assets now reference the original public HTTPS images. Email artwork must remain remotely addressable; packaged UI artwork can stay local. Compatible update: configVersion remains 3. Reinstall this package and use Kumo 0.21.92 to repair embedded backgrounds in existing Kumo-owned cards.

## PINCO footer translations

PINCO includes the ten exact footer variants from `New footer` in the supplied WL Translations of footer sheet (RU, KZ, AZ, UZ, TR, EN, KG, TJ, CA-FR, CA-EN), with surrounding cell whitespace removed. Canada is enabled with EN primary and FR secondary; TR is enabled separately. `emailFooterCopy` is optional profile data and `features.footerLocales` selects Canadian wording without changing AZ English. Requires Kumo 0.21.93 to apply configured footer copy. Format version remains 3. Package ZIP entries use Store compression.


## September 24, 2026 — Configuration format 4

This release originally used configuration format 4. It has been superseded
by v3.0.5 for compatibility with the currently published Kumo extension.

The PIN-UP profile defines `boEmailDestinations` for BO Email import: exact
visible destination labels, internal action keys and the mobile site path.
These are data only. Other profiles do not inherit PIN-UP destinations and need
their own verified mappings before using BO promolink automation. This package
does not add support for other BO hosts.

BO destination mappings are optional data used by Kumo builds with BO Email
import support.

## September 25, 2026 — Temporary format 3 compatibility

Release v3.0.5 restores `configVersion: 3` so users of the currently published
Kumo extension can install the package while the new extension build awaits
publication. Existing package data and optional BO destination mappings are
preserved. This was the temporary compatibility download; drafts and personal settings are not
changed by configuration installation.

## September 26, 2026 — Format 4 restored

The main-branch package now declares format 4, matching the current Kumo build.
BO destination mappings and all artwork/data are preserved. Use the ZIP linked
above with a Kumo build requiring format 4; older format-3 builds must be updated
first. This updates the repository package, not the historical release assets.

## September 28, 2026 — LATAM BO variables

The PIN-UP profile adds LATAM GEO defaults for logos, country/currency catalogs,
and copies one Spanish email into ES and ES-CL/MX/EC/BO/GT/HN/NI. Dates and
regional prize values use GEO; content-provided currency values use Currency.
The current Kumo BO implementation is required. Configuration format remains 4.

Download the latest release ZIP and **install it in Kumo Settings**. Reloading
the extension alone does not replace the installed company package. Existing
drafts and preferences are preserved.


## September 28, 2026 — BO variable catalogs for all GEO profiles

Version v3.0.7 adds country and currency catalogs for KZ/UZ, AZ, the compact RU/KZ, TUK, AZ, Canada and Turkey profiles, and prepares the Africa catalog. LATAM catalogs and regional language copies are available for both relevant brands; brand-specific logo defaults are not copied between brands. Africa remains unavailable in the BO editor until supported by Kumo core.

Compatible data update: configuration format remains 4. Install the latest ZIP through Kumo Settings. These catalogs require the updated BO variable editor; installing config does not update extension code. Existing drafts and personal settings are preserved.

## September 28, 2026 — Africa BO support (v3.0.8)

Africa adds USD alongside NGN, KES and CDF for both configured brands. BO language
copies match the supplied campaign: EN → EN / EN-KE / EN-NG, FR → FR-CD, SW → SW.
KES is the currency code; authored amounts may use KSH. This requires the updated
Kumo BO core with Africa enabled and selection-to-date support. Format remains 4.
Install the latest package in Kumo Settings and reload the updated extension and BO
page. Reinstallation preserves drafts and personal settings.

## September 28, 2026 — BO currency names (v3.0.9)

Match the current BO picker labels: CDF → Franc Congolais, AZN → Azerbaijanian
Manat, BOB → Bolivian Boliviano. Other configured currencies visible in the
inspected BO picker match their existing labels. CAD and TRY were not available
in that account's picker and are not claimed as live-verified. Format remains 4;
reinstall the latest ZIP in Kumo Settings. Drafts and personal settings are preserved.

## September 29, 2026 — Configuration 5

Kumo 0.22.10 requires configuration version 5. Reinstall the updated ZIP through Settings → Config. Existing drafts and personal settings are preserved.

## October 1, 2026 — Email games 5 and 6 (v3.0.10)

The default Email game image collection now includes Gates of Kumo (5) and
Book of Kumo (6), with the approved large digits and slot-specific artwork.
All six images use the existing 250 × 197 JPEG format. The original four images
are preserved. Both company profiles receive the shared collection.

Compatible data update: configuration format remains 5. Download the latest
release ZIP and reinstall it through **Kumo Settings → Config → Install config**.
Existing drafts and personal settings are preserved. A Kumo build supporting
1–6 games is required to use positions 5 and 6.
