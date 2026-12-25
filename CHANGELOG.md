# Changelog

Every version of Microblog Stream since 2.0.2, newest first. The entries since 3.0.0, and the one for 2.1.4, also say what was checked and what was not. "Unreleased" means the version was never published as a packaged release. The theme installs from this repository.

## v3.0.4: Clear of Every Tree

December 24, 2026. Unreleased. Built for review; not a published release.

- At rest, no tree touches a letter of the site name that stands on the line, on any page, at any width. In v3.0.3, treetops still cut into "Jim Lunsford": by up to 7 pixels at most phone sizes, and 21 on a computer. That version passed a name when most of each letter showed, which was the wrong test. Letters that hang below the line, such as p and y, still dip behind the treetops.
- On Home, the name stands 12 to 20 pixels higher on phones, and 30 on computers. Tablets had the room already. On inner pages, the header is taller to make room: 15 pixels on computers, and 6 on phones and tablets.
- As you scroll, the name sinks faster than it did, so it still sets behind the trees from higher up.
- With reduced motion on, the bar behind the links was a dark band across the top of every page. It now fades in as you scroll, as it does with motion on. Nothing moves.
- In a browser without scroll timelines, the bar is still there from the start, the color of the night sky instead of near black.
- On computers, the center line ends on a whole dash after Load More. The footer used to cut the next one short. The clouds sit 10 pixels higher, so none of them runs along the foot of the name.
- No layout, setting, slug, or capability changed, and the minimum core version stays v0.7.2. CSS and metadata only; the theme still contains no code.

### v3.0.4 Validation

Run on disposable sites with core v0.8.11, on PHP 8.3 and MariaDB 10.11, and on saved copies of public pages:

- Thirteen site names, from two characters to 47, one of them a single word of 39 letters, at 20 widths from 320 to 1920 pixels on Home and 13 on a post, in Chromium 159, Firefox 155, and WebKit 26.6: 429 drawings in each. Each was drawn with the trees, without them, and without the name, to measure the gap between every letter and the treetop under it. No tree touches a letter that stands on the line in any of them. The same check finds one touching in 261 of the 429 on v3.0.3, in Chromium.
- The names, taglines, counts, and menus from v3.0.3's check, on Home, a post, and a Profile, at 17 widths from 320 to 1920 pixels and a pixel density of 3, in all three browsers: 1,241 pages in each. Nothing is cut off, overlaps, or scrolls sideways.
- The links, every 10 pixels for the first 200 of a scroll, on Home and on a post, with motion on and with it reduced, in Chromium and WebKit. Against what passes behind them, their contrast is never under 8.7 to 1.
- Firefox 162, the current release, on Home at 1920 and 411 pixels wide. The sunrise plays, and the scene, the bar, and the reflectors follow the scroll. With reduced motion on, only the bar changes.
- Core's public page tour at 1440 and 390 pixels wide, all 100 screens, compared with v3.0.3 below the header. The content of inner pages sits lower by the height their header gained. The one other difference is the end of the center line on computers.
- The package installs and activates through Settings, Themes, Install Theme, both over v3.0.3 and on a site without the theme. Theme Health says Safe to activate.

After these checks, Jim tried it on an iPhone, a Pixel, and Firefox, Chrome, and Edge on a laptop. All of them passed.

Not verified: live federation. Cores v0.8.1 and v0.7.2 were not run again.

## v3.0.3: The Name Clears the Trees

December 24, 2026. Unreleased. Built for review; not a published release.

- On a phone's Home, the site name stands on the ridge again, and only the treetops cross its feet, as on a computer. In v3.0.2 the trees covered the bottom of the letters. It was found on an iPhone, where the foot of the L in "Jim Lunsford" was gone.
- Letters end a quarter of their size above the foot of their box, and the name was placed by its box, so smaller letters sat lower. Safari and Firefox start the name about 10% smaller on phones, which made it worst there. On the narrowest phones it happened in every browser. The name is now placed by its feet, at one height for every size.
- On Home at any width, a long word that Chrome shrinks to fit no longer sinks into the trees as it gets smaller, and the scene stays put instead of sliding up behind it.
- Nothing else moves. In Chrome, the header is 1 or 2 pixels shorter under a name that takes a second line.
- No layout, setting, slug, or capability changed, and the minimum core version stays v0.7.2. CSS and metadata only; the theme still contains no code.

### v3.0.3 Validation

Run on disposable sites with core v0.8.11, on PHP 8.3 and MariaDB 10.11, and on saved copies of public pages:

- Thirteen site names on Home, from two characters to 47, one of them a single word of 39 letters, drawn with and without the trees at 16 widths from 320 to 1440 pixels, in Chromium 159, Firefox 155, and WebKit 26.6. At the 12 phone widths, at least 95% of the letters in a name's last line show in every case in Firefox and WebKit, and in 154 of 156 in Chromium, where the least is 93%. In v3.0.2, more than 5% was covered in 138 cases of 156 in Firefox, 139 in WebKit, and 124 in Chromium.
- The names, taglines, and counts from v3.0.2's check on Home, at 17 widths from 320 to 1920 pixels and a pixel density of 3, in all three browsers, and the inner pages and Profiles from that check in Chromium. Nothing is cut off, overlaps, or scrolls sideways.
- Core's public page tour at 1440 and 390 pixels wide: 88 of 100 screens are the same as on v3.0.2. The other 12 are Home on a phone, where only the name moved.
- The package installs and activates through Settings, Themes, Install Theme, both over v3.0.2 and on a site without the theme. Theme Health says Safe to activate.

Not verified: this version on a real phone, an iPhone included, and live federation. Cores v0.8.1 and v0.7.2 were not run again.

## v3.0.2: Room for Four Digits

December 24, 2026. Unreleased. Built for review; not a published release.

- The post count sign has room for any count up to 9,999, in every browser. v3.0.1 left that to the browser's own shrinking. Chrome skips the shrink when a line is only a few pixels too wide, which happens most on phones, and Safari and Firefox do not have it. Many counts from 1,000 up ran onto the sign's white border.
- To make the room, the sign is 104 pixels wide instead of 92 on computers, and 72 instead of 66 on phones and tablets, and the number is a little smaller. The sign is the same height at every count.
- A count of 10,000 or more can still touch the border.
- No layout, setting, slug, or capability changed, and the minimum core version stays v0.7.2. CSS and metadata only; the theme still contains no code.

### v3.0.2 Validation

Run on disposable sites with core v0.8.11, on PHP 8.3 and MariaDB 10.11, and on saved copies of public pages:

- Every count from 1 to 9,999, in Chromium 159 at ten widths from 320 to 1920 pixels and pixel densities from 1 to 3, and in Firefox 155 and WebKit 26.6 at 390 and 1440 pixels. None touches the border.
- The names, taglines, and menus from v3.0.1's check, again at a pixel density of 3, in all three browsers. Nothing is cut off, overlaps, or scrolls sideways.
- Core's public page tour at 1440 and 390 pixels wide. Only the sign differs from v3.0.1.
- The package installs and activates through Settings, Themes, Install Theme, over v3.0.1. Theme Health says Safe to activate.

Not verified: Safari itself, real phones, and live federation. Cores v0.8.1 and v0.7.2 were not run again.

## v3.0.1: Long Names and Lighter Artwork

December 24, 2026. Unreleased. Built for review; not a published release. Supersedes the v3.0.0 build, which was delivered for review and not released.

- A site name too long for one line takes another, and the sky gets taller to hold it. v3.0.0 kept every name on one line, so a long one ran off the side of a phone. A single word wider than the line shrinks to fit.
- Safari and Firefox cannot shrink text to fit yet. In them, the name on Home starts about 10% smaller on phones, so a word of 13 letters or so still fits. A longer word breaks onto the next line.
- A long Profile name breaks into even lines. On phones it is a little smaller, so most names fit in two.
- The font's | sign is as tall as its brackets. Overpass draws that sign 1.4 times the text size, and in a heading it ran through the lines above and below.
- On inner pages on computers, the site name always stands below the links, so no name can run into them. This replaces the rules v3.0.0 had for a long row of links.
- A long tagline runs on down the road instead of climbing into the trees, and the road's lines stop short of its letters.
- A post count in the thousands shrinks toward its sign. That was not enough, and v3.0.2 finishes it.
- Phones held upright get the artwork cut to their width, without the parts the road hides. The font leaves out the light weights, which the theme does not use, and the grain is a smaller file. The artwork and font a phone loads come to 101 KB instead of 193 KB.
- Until the artwork arrives, Home opens on a sunrise over a flat, dark horizon, instead of a block of orange.
- No layout, setting, slug, or capability changed, and the minimum core version stays v0.7.2. CSS, images, one font, and metadata only; the theme still contains no code.

### v3.0.1 Validation

Run on disposable sites with core v0.8.11, on PHP 8.3 and MariaDB 10.11, and on saved copies of public pages:

- The package installs and activates through Settings, Themes, Install Theme, both over v3.0.0 and on a site without the theme. Theme Health says Safe to activate.
- Core's public page tour at 1440 and 390 pixels wide, with reduced motion on: 96 of 100 screens look the same as on v3.0.0. The other four are Profiles on phones, where the name is smaller.
- Twelve site and Profile names, from two characters to 47, one of them a single word of 39 letters; long, short, and missing taglines; and menus of three, six, and eight links, at 17 widths from 320 to 1920 pixels, in Chromium 159, Firefox 155, and WebKit 26.6. Nothing is cut off, overlaps, or scrolls sideways. The only count in the thousands tried was 1,204, at a pixel density of 1, and that missed what v3.0.2 fixes.
- With the same name, the sunrise and the scroll effects match v3.0.0 at every point checked.
- Lighthouse 13.9 scores a phone's Home at 97 on a server that sends stylesheets and scripts uncompressed over HTTP/1.1. v3.0.0 scores 94 there. With compression on, v3.0.1 scores 99.

Not verified: Safari itself, real phones, and live federation. Cores v0.8.1 and v0.7.2 were not run again; their header markup is the same as v0.8.11's.

## v3.0.0: First Light

December 24, 2026. Unreleased. Built for review; not a published release.

- A new design, First Light, replaces the compact dark cards; the [theme maintenance guide](docs/THEME-MAINTENANCE.md#the-design) describes it. The stylesheet is new, and it is about 3,000 lines instead of about 5,400.
- The theme ships its own font and artwork for the first time: Overpass and nine pictures. Nothing loads from another site.
- Following and Conversation run along the same road as Home. Each post shows its author's name, handle, and date, with their photo or initial on the line. Content warnings open and close, and deleted posts go dark. One photo or several always show whole, and a photo that fails to load shows its description. Audio and video links, active Like and Boost, delivery errors, and empty pages have their own styles.
- Replies from other sites in a post's comments keep long names, addresses, and code inside the column.
- Messages on the Account page and in comments sit on a plate in the column, each kind with its own color and road sign shape: a green square for success, a red octagon for an error, an amber diamond for a warning, and a plain dot for information.
- A link to a post's comments lands with the heading clear of the bar behind the links.
- Profile Details sets each number apart from its label. A Profile without a cover photo keeps its name and photo, and a person without a photo gets their initial.
- A preview shows an orange Preview sign where the post count stands.
- A long row of links gets room. With seven or more, inner pages have a taller sky on computers, so the links and the site name do not meet. On phones, a row that scrolls fades at its edge, and an arrow points the way until the last link.
- The bar behind the links stays off the site name. With reduced motion on, or in a browser without scroll timelines, the bar is there from the start, so inner pages have the taller sky with any number of links, and on phones and tablets the bar ends above the name.
- The road starts clear of the photo's ring on a single post and on the Account page, with or without a message above it.
- Add a Place has the theme's buttons.
- Removes three settings that do nothing in this design: Show header status, Header status label, and Menu button label. Show post count and Show page updated date stay.
- Every control shows keyboard focus, in amber on the road and in ink on the journal page.
- Every fix listed under v2.2.0 still holds. The pinned post's orange border is now its orange diamond.
- No layout, slug, or capability changed, and the minimum core version stays v0.7.2. CSS, images, one font, and metadata only; the theme still contains no code.

### v3.0.0 Validation

Run on disposable sites with core v0.8.11 (`f397869`), v0.8.1, and v0.7.2, on PHP 8.3 and MariaDB 10.11:

- The package installs and activates through Settings, Themes, Install Theme on a new v0.8.11 site. Theme Health says Safe to activate on all three cores, with no errors and no warnings.
- Core's public page tour, plus long names and handles, several photos, content warnings, deleted posts, delivery errors, empty pages, long addresses and code, and replies from other sites, on v0.8.11 at 1440, 1280, 1024, 834, 390, and 360 pixels wide. No text is cut off at either edge, and no page scrolls sideways.
- Text contrast is at least 4.5:1, or 3:1 for large text, at 1440 and 390 pixels wide. Every control the tour reaches shows keyboard focus. With reduced motion on, no animation or transition runs.
- Chromium 159 for all of the above. Firefox 162 and WebKitGTK 2.52 for Home, a post, Profile, Following, Conversation, and the composer, at 1440 and 390 pixels wide.
- Home, a post, Profile, a Page, the Account page, the composer, and a preview on v0.8.1 and v0.7.2, and Following and Conversation on v0.8.1, at 1440 and 390 pixels wide.

Not verified: Safari, Playwright's own Firefox and WebKit builds, real phones, Apache and Nginx, and live federation. Posts from other sites were seeded, not received.

## v2.2.0: Bonumark Stream v0.8.8 Pass

December 13, 2026. Unreleased. Built for review; not a published release.

- A pinned post's card draws its orange accent border; a later card rule had replaced it with the ordinary card border. The border measures 3.2:1 against the page.
- Gallery photos fill their tiles the way core lays them out (`--bms-media-gallery-object-fit`). A wide photo no longer leaves part of its tile empty, and a tall one no longer shows only its top.
- Code blocks in posts, pages, and the Profile About scroll sideways inside a bordered box. A long code line no longer widens Home's cards, a Page, or the Profile, or makes the page scroll sideways.
- When liking a post fails, core's message opens in a small panel above the action row. The like button keeps its size and its count, instead of growing across the row and pushing Comments onto a new line.
- Nested lists in posts, pages, and the Profile About indent 20 pixels per level at 520 pixels wide and narrower, instead of the browser's 40. Wider screens are unchanged.
- Long addresses in comments and in the Account page's activity list wrap instead of running past the card on a phone.
- In the Profile's side rail on wide screens, the Details stats stack in one column so their labels fit.
- In the Profile editor, Add buttons that core hides stay hidden. On v0.8.7 the Add Photo button showed at the four-photo limit.
- Videos in posts and pages, and images and videos in the Profile About, fit their column instead of widening the page.
- Removes 31 rules that nothing core renders can match and 226 declarations that a later declaration always overrides. Nothing drawn changes; the stylesheet is 493 lines shorter than v2.1.6's.
- No layout, setting, slug, or capability changed, and the minimum core version stays v0.7.2. CSS and metadata only; the theme still contains no code.

## v2.1.6: Post Comment Button and Remember This Device

November 30, 2026. Unreleased. Built for review; not a published release. Supersedes the v2.1.5 build, which was delivered for review and not released.

- The Post Comment button uses the theme's primary pill, the same treatment as the composer Post button and the Account buttons: `#111827` text on the `#f97316` accent (6.3:1). It replaces cream text on an orange gradient, which measured 2.1:1 to 2.6:1. The button is 44 pixels tall at every width, keyboard focus shows the theme's orange outline and ring, and it dims while a comment is being posted.
- On the sign-in form, the Remember this device checkbox sits beside its label at checkbox size, instead of filling its own line above the label.
- No layout, setting, slug, or capability changed. CSS and metadata only; the theme still contains no code.

## v2.1.5: Account Buttons and PNG Screenshot

November 30, 2026. Unreleased. Built for review; not a published release.

- Styles the Account page form buttons (Save account details, Change Password, Sign out all other devices, Sign In, Create Account, Reset Password, Send Reset Link, and Resend Verification Email) with the theme's primary pill, the same treatment as the composer Post button, instead of the browser default. Text is `#111827` on the `#f97316` accent, and keyboard focus shows the theme's orange ring. At 760 pixels wide and narrower the buttons span the form. The Logout pill and the Profile editor buttons keep their existing styles.
- Replaces the SVG screenshot with `assets/images/screenshot.png`, a faithful raster of the previous SVG, because Bonumark Stream core no longer accepts SVG files in theme packages. An installed v2.1.4 with the SVG screenshot keeps working on newer core; Theme Health lists the SVG as a warning until this package replaces it.
- No layout, setting, slug, or capability changed. CSS and metadata only; the theme still contains no code.

## v2.1.4: ActivityPub Presentation Compatibility

Adds presentation for the Following and Conversation views that Bonumark Stream v0.8.1 supplies. It does not upgrade core or enable ActivityPub.

- Styles the core-owned Following timeline and Conversation view in the existing dark, orange-accented Microblog Stream design.
- Wraps long remote names and handles while preserving their full text.
- Gives Following actions a minimum 44-pixel height, visible keyboard focus, active Like/Boost states, and two-column mobile arrangement.
- Styles native content-warning disclosure controls, summaries, deleted-post notices, empty states, and delivery errors.
- Preserves complete single-image and gallery frames with `object-fit: contain`. Single images have a bounded height, galleries use two desktop columns and one narrow-screen column.
- Keeps the remote reply composer on the existing core Stream composer styling.
- Contains long federated comment handles, links, and code blocks on local posts.
- Preserves the three declarative layouts, screenshot, settings keys/defaults, supported capability declarations, and `microblog-stream` slug.
- Leaves the legacy core header in place, including the status chip, post count, and menu.

All pre-existing CSS rules are retained. New rules are scoped to Following/Conversation or comments containing the core federated-content wrapper. Core retains routing, sanitization, visibility, permissions, actions, media links, and form submission.

### v2.1.4 Validation

Completed locally against the supplied v0.7.2 and v0.8.1 source packages:

- JSON and declared-file checks, package file allowlist, and preserved slug/settings/layout checks.
- Layout components, counts, nesting, and document structure checked against both supplied core registries.
- CSS token/declaration parsing, selector parsing, and new-rule scope checks. Existing browser-specific details-marker and file-button selectors are retained and excluded from the generic selector compiler.
- Static selector/cascade checks on representative Following and Conversation markup at 360, 390, 680, and 1280 pixels: action minimum height and automatic height, remote-name wrapping, and full-frame image fitting.

These are source and static cascade checks, not browser layout measurements. The cloud browser rejected the local fixture URL under its security policy. PHP was unavailable locally, so the native installer and Theme Health were not executed. Live federation delivery was not tested.

## v2.1.3

Mobile Action Row Micro-Pass:

- keeps feed-card actions unchanged
- changes only narrow single-post action controls to an intentional two-column layout when Likes, Comments, Back to stream, and Post options are present
- places Likes and Comments on the first row, with Back to stream and Post options on the second row
- lets Back to stream span the row when no Post options menu is available
- preserves the normalized compact control heights, comment-form treatment, Profile composition, Stream Card composition, Home composition, and all core-owned behavior from v2.1.2

No declarative layout JSON changed in this pass. This is the final targeted responsive-control adjustment after the Density & Finish Pass.

## v2.1.2

Density & Finish Pass:

- tightens the Profile cover-to-identity overlap and reduces excess spacing inside the mobile identity hero without changing component order or ownership
- trims Profile rail and Featured spacing so the mobile Profile keeps its hierarchy without feeling padded section by section
- tightens Stream Card body rhythm and the spacing between header, content, previews, media, dividers, and actions on narrow screens
- normalizes Likes, Comments, Back to stream, and the Post options control to a common compact control height and visual weight
- slightly reduces compact mobile link-preview dimensions while preserving the readable thumbnail-and-copy treatment introduced in v2.1.1
- refines the mobile comment form density while keeping the full-width primary Post Comment action
- verifies that Profile photo placeholders seen in full-page mobile captures are not created by theme hiding/opacity rules; Bonumark Stream core intentionally lazy-loads Profile gallery images with low fetch priority, so this pass preserves that performance behavior

No declarative layout structure changed in this pass. Profile, Stream Card, and Home keep the v2.1.1 composition, and Site Header remains on the legacy core composition.

## v2.1.1

Visual Hierarchy & Responsive Composition Pass:

- binds the core-owned Profile cover and identity components into one declarative `microblog-profile-intro` group so the identity panel can overlap the cover edge without putting text on photography
- keeps About as the primary Profile story while consolidating Now, Interests, Links, and optional Details into one visually unified supporting rail
- gives Featured and Photos stronger destination-level hierarchy while keeping orange as an accent rather than a surface color
- preserves the established Stream Card identity on desktop but changes the narrow-screen composition so the avatar anchors the header row and the post body, previews, media, and actions recover the full card width
- replaces oversized stacked mobile link-preview images with compact thumbnail-and-copy cards while keeping the existing horizontal desktop preview
- tightens mobile Profile spacing and preserves a predictable single-column reading order
- leaves Site Header on the legacy core composition so Live microblog and published-post count settings remain available

All Profile data, media delivery, link-preview data, stream behavior, comments, actions, accessibility behavior, and application logic remain in Bonumark Stream core.

## v2.1.0

Migrates Microblog Stream onto Bonumark Stream Theme Architecture 2.0 without throwing away the theme's established identity:

- adds validated Declarative Layout Schema 1 composition for Profile, Stream Card, and Home
- keeps Site Header on the legacy core composition so the Live microblog status chip and post-count chip remain available
- turns the Profile into a deliberate desktop composition with a strong identity hero, About as the primary story, a compact supporting rail for Now/Interests/Links/Details, and full-width Featured and Photos sections
- preserves a predictable single-column Profile on smaller screens
- makes the classic avatar-left/content-right Stream Card structure explicit through declarative composition instead of depending on the legacy fixed wrapper
- separates Home into publish and timeline zones while leaving the composer, pinned-post behavior, feed rendering, and pagination in core
- reduces repetitive orange wash on every post card while keeping orange strong on identity, links, active controls, and avatar edges
- improves single-post reading rhythm and fully styles the core-owned comment form, including the Post Comment button and focus state
- targets Bonumark Stream v0.5.120 so the theme is aligned with the current declarative layout and Profile media contracts

No PHP, JavaScript, arbitrary HTML, SQL, routes, expressions, or application behavior were added to the theme.

## v2.0.12

Polishes the custom theme's Profile editor presentation for Bonumark Stream v0.5.87:

- enlarges editor labels, helper text, fields, and control hit areas so the expanded Profile form is easier to read and use
- improves spacing and internal rhythm across Identity, Featured Work, Photos, Links, Profile Settings, and Profile Portability
- gives Save Profile and Download Profile ZIP clear theme-consistent button styling
- strengthens Featured Work and Photos editor rows so they read as editable sections rather than cramped utility panels
- improves upload-control presentation, textarea padding, and mobile editor behavior without changing any core Profile behavior

All Profile storage, uploads, metadata, privacy, portability, permissions, and routing remain in Bonumark Stream core.

## v2.0.11

Updates the custom theme for the Profile system completed through Bonumark Stream v0.5.87:

- styles the current Profile identity hierarchy, including cover image, identity hero, headline, location, About, Now, Interests, Links, and optional Details
- styles the Profile editor sections for identity media, flexible links, settings, and owner controls
- styles deliberate Featured work cards and the Featured work editor without adding content-selection behavior
- styles the core-owned one-to-four Profile Photos contract, captions, full-image viewer links, photo editor previews, reordering controls, and responsive layouts
- styles the Profile portability section while leaving export generation and security in core
- removes the obsolete `profile_layouts` support declaration because Profile layouts are not a universal core capability
- top-aligns the public site shell so short pages, including an empty Stream, do not stretch into a large vertical gap
- preserves the theme's compact dark surfaces, circular avatar treatment, orange accent, and mobile behavior

All Profile storage, privacy, metadata, featured-item resolution, photo uploads, responsive image generation, viewer behavior, portability, routing, permissions, and Stream behavior remain in Bonumark Stream core.

## v2.0.10

Adds presentation support for the unified front-end publishing workflow completed in Bonumark Stream v0.5.49:

- styles the compact composer More options control and its Save draft, Continue in full editor, and Advanced options menu
- styles the Advanced metadata panel while keeping it hidden until deliberately opened
- styles the front-end Quick edit textarea, status area, Save button, and Cancel button
- expands the Post options menu cleanly for Quick edit, Open full editor, pinning, and recoverable trash
- gives Move to trash a restrained destructive treatment so it is not confused with normal editing actions
- preserves the compact composer layout on desktop and mobile
- declares support for the core-owned multi-photo gallery presentation already used by the theme

All draft saving, publishing, revisions, permissions, conflict detection, editing, trash recovery, and permanent deletion remain in Bonumark Stream core. The theme contains presentation-only CSS and metadata.

The theme still installs on Bonumark Stream v0.5.5 and newer. The unified composer, Quick edit, and recoverable front-end trash styling become active when the matching Bonumark Stream v0.5.49 markup is present.

## v2.0.9

Updates the front-page composer preview for Bonumark Stream v0.5.44 and newer:

- removes the legacy one-file flex layout that overrode the core multi-photo preview grid
- displays two to four selected photos in the core two-column preview layout
- lets preview thumbnails fill their cards without fixed 64-pixel sizing
- preserves the theme's dark surfaces, orange focus treatment, rounded controls, and remove-button warning state
- keeps upload handling, photo ordering, validation, publishing, and preview behavior in Bonumark Stream core

The theme remains compatible with Bonumark Stream v0.5.5 and newer. Multi-photo preview styling becomes active when the newer core gallery markup is present.

## v2.0.8

Adds presentation support for Local Places in Bonumark Stream v0.5.36 and newer:

- matches the Local Places composer panel to the existing scheduled-post panel
- styles the saved-place picker, nearby search, selected-place state, and add-place dialog
- styles public check-in location details inside stream cards
- keeps orange as an accent for active controls and hover states instead of tinting the entire panel
- contains presentation-only CSS, with all location permissions, storage, matching, and publishing behavior remaining in core

The theme still installs on Bonumark Stream v0.5.5 and newer. Local Places styling becomes active only when the core Local Places feature is present.

## v2.0.7

Tightens the vertical rhythm of the core-owned Post options dropdown:

- reduces excess space between Edit and Pin to Stream / Unpin from Stream
- keeps the two actions left-aligned and easy to tap
- contains presentation-only CSS, with no core behavior changes

## v2.0.6

Adds presentation support for the core-owned pinned-post and post-options work in Bonumark Stream v0.5.13 and newer:

- styles the Pinned area above the normal stream without adding pinning logic
- styles the three-dot Post options control and its Edit and Pin to Stream / Unpin from Stream actions
- lets the dropdown escape the post card cleanly and layer above the next card
- keeps the menu actions left-aligned and usable on mobile

The theme does not include PHP, JavaScript, database logic, routes, permissions, pin queries, or public visibility rules.

## v2.0.5

Adds presentation support for the scheduled-post front-end composer in Bonumark Stream v0.5.5 and newer:

- compact media and schedule toolbar controls
- inline schedule date/time panel
- active scheduling state for the submit button
- timezone and cancel-schedule presentation
- mobile schedule-panel layout
- hidden accessibility-only composer help text, matching the current core composer model

## v2.0.4

Adds a subtle matching orange header glow so the header feels connected to the post cards without turning the full header into a heavy accent block.

## v2.0.3

Tightened the header-to-feed spacing so logged-out views do not leave a large empty gap between the header and the first card.

## v2.0.2

Kept the stronger avatar treatment while reducing the orange card wash, border intensity, and glow so orange returns to being an accent instead of dominating every card.
