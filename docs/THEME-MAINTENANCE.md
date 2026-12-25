# Theme Maintenance

How each part of Microblog Stream works, how to change it, and how to install it by hand. The [README](../README.md) is the overview. The [changelog](../CHANGELOG.md) says what each version changed. [Theme Data Boundary](../THEME-DATA.md) says what the theme may hold and what it does with Bonumark Stream's markup.

"Core" here means Bonumark Stream itself.

## The Design

The design is called First Light. The page is a road at dawn, and the road's center line is the timeline. It is drawn with CSS, the pictures in `assets/images/`, and one font, over markup that core owns.

### The Scene

- Pages open on a sunrise over pine ridges, with the site name standing over the trees. Home has the full scene, and inner pages have a shorter one.
- At rest, no tree touches a letter that stands on the line, on any page, at any width. Letters that hang below it, such as p and y, dip behind the treetops. `--sky` is the room above the name, and `--road` is the distance from its foot to the end of the artwork, which has to be enough to clear the tallest treetop. Letters end a quarter of their size above the foot of their box, so a smaller name needs more. On Home, a name Chrome has shrunk ends its box at the letters, which holds them at the same height.
- A long name takes another line, and the sky gets taller to hold it. A single word wider than the line shrinks to fit. Safari and Firefox cannot shrink text to fit yet, so in them the name on Home starts a little smaller on phones, and a word that is still too wide breaks onto the next line.
- On inner pages on computers, the site name always stands below the links, so no name can run into them.
- A long tagline runs on down the road.
- On a Profile, the owner's cover photo is the scene. A Profile without one keeps its name and photo, on a dark page.
- Until the artwork arrives, Home opens on a sunrise over a flat, dark horizon.

### The Timeline

- Posts sit along the center line. The newest one carries the profile photo, a pinned one gets an orange diamond, and older ones get amber reflectors.
- Each post paints its own stretch of the line, so every marker lands in a gap between dashes.
- On screens at least 1250 pixels wide, the dates move to the other lane. On narrower ones, a date sits above its post, or under the author's name on Following.
- A single post and the Account page carry the photo on the line too.

### The Signs

- The post count is a green highway sign at the roadside. It holds any count up to 9,999 at one size. A count of 10,000 or more can touch its border.
- Featured items on a Profile are highway signs too.
- A preview puts up an orange sign that says Preview, where the post count stands.
- Messages on the Account page and in comments sit on a plate in the column, each kind with its own color and road sign shape: a green square for success, a red octagon for an error, an amber diamond for a warning, and a plain dot for information.

### Following and Conversation

- Both run along the same road as Home. Each post shows its author's name, handle, and date, with their photo on the line, or their initial.
- Content warnings open and close, and deleted posts go dark. One photo or several always show whole, and a photo that fails to load shows its description.
- Core supplies both pages, and only to the signed-in owner, once ActivityPub is on.

### The Composer

It is a journal page, with ruled paper and ink. Only the owner sees it.

### The End of the Page

The road runs out into the night, with one lit window.

### The Type

One font, Overpass, inspired by the lettering on American highway signs. The theme ships it as one variable WOFF2 file, regular to black, cut down to Latin characters. Overpass draws its | sign 1.4 times the text size, so the theme's copy cuts that sign to the height of the brackets.

### Motion

- The sun comes up once when Home opens. After that, the scene moves only as you scroll, and each reflector lights up as it comes up the road.
- The name moves at about half the page's speed, so it sets behind the trees as you scroll.
- The bar behind the links fades in as you scroll, before the name gets to it.
- With reduced motion on, nothing moves. The bar still fades in, because a fade is not motion.
- The scroll effects need a browser with scroll timelines: Chrome 115, Safari 26, or Firefox 159, or newer. In an older one, the scene stays put, and the bar is there from the start, the color of the night sky.

### Phones and Tablets

- The artwork comes in three sizes: one for computers, one for tablets and phones on their side, and one for phones held upright. A browser loads only the size it needs.
- On a phone, a row of links that does not fit scrolls. It fades at its edge, and an arrow points the way until the last link.

### Reading and Access

- Text contrast is at least 4.5 to 1, or 3 to 1 for large text. The exception is a long site name on a computer, where it reaches the sun: more than 99.9% of its lettering is 3 to 1 or better.
- Every control shows keyboard focus, in amber on the road and in ink on the journal page.

## Settings

The theme has two settings, under **Theme settings** in Admin:

- **Show post count** puts up the post count sign. On by default.
- **Show page updated date** shows the updated date under a Page's title. Off by default.

## Compatibility

The minimum core version is v0.7.2, set in v2.1.4 when the earlier broad v0.5.120+ claim was narrowed to cores the theme was checked against. Following and Conversation appear only where the core supplies them: v0.7.2 has neither, and v0.8.1 shows them to the signed-in owner once ActivityPub is on.

The theme uses Bonumark Stream Theme Architecture 2.0. Profile, Stream Card, and Home use validated JSON composition. Site Header intentionally remains on the legacy core composition, because only that header follows the Show post count setting and carries the word Preview on a preview.

Older Microblog Stream theme packages that included PHP templates or JavaScript will not install on Bonumark Stream v0.4.x because themes are now code-free presentation packages.

## Files

```text
microblog-stream-theme/
  theme.json                the version, the settings, and every file the site loads
  README.md
  CHANGELOG.md
  THEME-DATA.md
  LICENSE
  docs/
    THEME-MAINTENANCE.md    this guide
    images/                 the README's screenshots
  layouts/
    home.json
    profile.json
    stream-card.json
  assets/
    css/
      theme.css
    fonts/
      overpass-400-900.woff2  the one font: regular to black, Latin characters
      OFL-Overpass.txt        its license
    images/
      desktop-clouds.webp   the scene on computers: sky,
      desktop-ridge.webp      ridges,
      desktop-front.webp      road and trees
      phone-clouds.webp     the same scene for tablets, and phones on their side
      phone-ridge.webp
      phone-front.webp
      small-clouds.webp     the same scene, cut to the width of a phone held upright
      small-ridge.webp
      small-front.webp
      night-desktop.webp    the end of the page on computers,
      night-phone.webp        on tablets, and phones on their side,
      night-small.webp        and on phones held upright
      grain.webp            the grain over the whole page
      screenshot.png        the picture on the Admin's Themes page
```

The scene and the night are original artwork. `theme.json` declares every image and font the page loads.

## Theme Boundary

Bonumark Stream core owns rendering, routing, permissions, publishing, comments, profiles, media, feeds, import/export, upgrades, and all application behavior.

This theme provides presentation only:

- metadata
- settings schema
- validated Layout Schema 1 JSON composition
- CSS
- images
- one font
- screenshot

It does not include PHP, JavaScript, HTML templates, SVG files, routes, database logic, or helper files.

## Changing the Design

Edit `layouts/*.json` to change the composition of the declared Profile, Stream Card, and Home surfaces. Edit `assets/css/theme.css` to change colors, typography, spacing, the scene, the timeline, the signs, media display, comments, profiles, and other visual presentation. The palette and the main measures are custom properties at the top of the file.

Declare every image and font the page loads in `theme.json`, or Install Theme leaves it out. Give a changed picture or font a new file name: the stylesheet loads those files itself, so a browser that has the old one keeps it.

Do not add PHP, JavaScript, arbitrary HTML, templates, expressions, routes, or application logic. Bonumark Stream validates the declared layouts and continues to own all component markup and behavior.

Install Theme refuses a whole package for one file it does not allow, a name that starts with a dot included. Keep such files out of this repository, because its ZIP is the package.

## Versions

The version is in `theme.json`, the first lines of `assets/css/theme.css` and `THEME-DATA.md`, and the changelog. A change to a file the site loads, to a layout, or to `theme.json` gets the next version, with a changelog entry that says what changed, what was checked, and what was not. A ZIP that was delivered or installed keeps its number, so one number never means two different themes. A change to the documents alone has merged without a new version.

## How a Version Is Checked

Checks run on throwaway Bonumark Stream sites with sample content, and on saved copies of public pages. They never run on a real site.

- The package goes in through Install Theme, on a new site and over the version before it. Theme Health must say Safe to activate, with no errors.
- Core's own page tour visits the public pages, and the owner's tools on them, at computer and phone widths. Each screen is compared with the version before it, and every difference has to be one the version meant to make. The tour takes its pictures with animations switched off, so the bar behind the links is missing from a screen that is scrolled down.
- The site name is drawn with and without the trees, long and short, on Home and on an inner page, at phone, tablet, and computer widths, to measure the gap between each letter and the treetop under it. A tree that touches a letter standing on the line is a failure, however little it covers.
- Text is read for contrast, every control is reached by keyboard, and the pages are run and looked at again with reduced motion on.
- The links are read against what passes behind them, at every step of a scroll.
- Chromium runs everything. Firefox and WebKit, the engine Safari is built on, run the main pages. Use the current Firefox from Mozilla as well as a test tool's own copy, which can be months behind.

Not every check is repeated for every version. The changelog entry says which ones ran.

## Installing by Hand

Use Install Theme when you can. The [README](../README.md#run-it) has the steps. It recognizes the theme's ZIP and splits it into the two folders a theme lives in, so it is the simplest and safest way. Admin's Upgrade page is for Bonumark Stream itself, not for a theme.

If theme ZIP installation is unavailable on an intentionally locked installation, deploy with the existing site owner workflow. Do not change server permissions simply to install this theme. The mapping is:

| ZIP content under the theme's folder | Site destination |
| --- | --- |
| `theme.json`, `README.md`, `CHANGELOG.md`, `THEME-DATA.md`, `LICENSE`, `layouts/` | `_bonumark_stream/themes/microblog-stream/` |
| `assets/css/theme.css` | `assets/themes/microblog-stream/assets/css/theme.css` |
| `assets/fonts/overpass-400-900.woff2` | `assets/themes/microblog-stream/assets/fonts/overpass-400-900.woff2` |
| every file in `assets/images/` | `assets/themes/microblog-stream/assets/images/` |

`docs/` stays out of the site. Install Theme copies the declared files, `README.md`, `CHANGELOG.md`, and `LICENSE`, so `THEME-DATA.md` and `assets/fonts/OFL-Overpass.txt` stay in the package. The font file carries its own copyright notice and license link.

Do not blindly unzip this single-folder package over the website root. Update both theme locations together, preserve the site's ownership model, and run Theme Health before activation. Only declared public assets belong in the public directory. Bonumark Stream's [manual theme deployment guide](https://github.com/jimlunsford/bonumarkstream/blob/main/docs/server/MANUAL-THEME-DEPLOYMENT.md) covers the rest.

## Rolling Back

For a theme-only rollback, restore both backed-up theme directories together and retain the existing theme slug/settings. This does not roll back Bonumark core or its database migrations. A core upgrade has its own backup and recovery workflow.

## README

`README.md` follows the project README standard. Its sections stay in this order: the title and an opening paragraph, Screenshots, What It Does, How It Was Built, Run It, Status, Documents, License and Credits, About the Maintainer. Headings are in title case, with no em or en dashes.

- A change to anything the README states updates the README in the same pull request. Each claim links the document that backs it, so a fact no document holds goes into the right one first.
- The README does not type the current version, because nothing in this repository would catch an old one. It links `theme.json`. The minimum core version is typed once, under Run It. Change it there when `minimum_core_version` changes.
- The counts in How It Was Built belong to the commit and the date they name. Change them together.
- The screenshots are WebP files in `docs/images/`, and every file there is shown. Five show the live JimLunsford.net as a visitor sees it, or, for the composer, as the owner does. The Profile picture stops above About. Following shows a throwaway site with invented content, because that page is private and holds other people's posts. The README gives the date of the live ones and the version the other one shows. Pictures that share a row share one width.
- About the Maintainer is the same in every project README. It changes only when Jim says so.
