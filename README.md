# Microblog Stream Theme

Microblog Stream is a theme for [Bonumark Stream](https://github.com/jimlunsford/bonumarkstream), software for running your own microblog. It was made for JimLunsford.net, and anyone with a Bonumark Stream site can use it. Its design is called First Light. The page is a road at dawn: your name stands in the sunrise, the road's center line is your timeline, and your posts sit along it. The sunrise, the road signs, and the motion are made with styles, pictures, and one font. The theme has no PHP and no JavaScript, and it loads nothing from another site.

Live website: [JimLunsford.net](https://jimlunsford.net/).

## Screenshots

These show the live [JimLunsford.net](https://jimlunsford.net/) on December 25, 2026, except for Following. That page is private to a site's owner, so its screenshot shows version 3.0.4 on a test site with invented sample content.

![Home at desktop width: the site name, Jim Lunsford, standing over a line of pines in front of a sunrise; a winding road below it, with a green highway sign that says 694 posts; and the road's yellow center line running down the page past two posts, the newest one marked with Jim's round profile photo, and the one under it, marked with an amber reflector, with a link preview card](docs/images/home-desktop.webp)

<table>
<thead><tr><th>A Profile</th><th>The composer, which only the owner sees</th></tr></thead>
<tbody><tr><td valign="top"><img src="docs/images/profile-desktop.webp" alt="The top of a Profile at desktop width: the owner's cover photo, a road running toward a low sun between dark hills, across the top of the page and fading into the dark; over it, the round profile photo, the name, Jim Lunsford, the username, a headline, a place, and a short bio" width="384"></td><td valign="top"><img src="docs/images/composer-desktop.webp" alt="Home at desktop width, signed in as the owner: under the sunrise, the site name, and the tagline, the composer, a cream journal page with ruled lines that asks What is happening?, with buttons for photos, scheduling, a place, and more options, and an orange Post button" width="384"></td></tr></tbody>
</table>

| Home on a phone | Following on a phone (test site) | The end of the page on a phone |
|---|---|---|
| <img src="docs/images/home-phone.webp" alt="Home on a phone 390 pixels wide: the links, the site name over the trees in front of the sunrise, the post count sign, the tagline, and the newest post, with the owner's photo on the center line" width="240"> | <img src="docs/images/following-phone.webp" alt="Following on a phone 390 pixels wide: a post from Wren Abbott, with the author's photo on the center line, the handle, the date, and a drawing of a crate of apples, over Conversation, Remote post, Reply, Like, and Boost; and the start of a post from Marlow Finch" width="240"> | <img src="docs/images/end-phone.webp" alt="The end of Home on a phone 390 pixels wide: the last lines of a post, the Load More button, a Back to top link, and then a night sky over dark pines, with one small house, its window lit, above the site's copyright line" width="240"> |

## What It Does

This describes `main`. The [changelog](CHANGELOG.md) says what each version changed, and the [theme maintenance guide](docs/THEME-MAINTENANCE.md) says how each part works.

**The scene.** Home opens on a sunrise over pine ridges, with the site name standing over the trees. The sun comes up once. After that, the scene moves only as you scroll, and the name sets behind the trees. A long name takes another line, and the sky gets taller to hold it. On a Profile, the owner's cover photo is the scene. Details: [The Scene](docs/THEME-MAINTENANCE.md#the-scene) and [Motion](docs/THEME-MAINTENANCE.md#motion).

**The timeline.** Posts sit along the road's center line. The newest one carries the profile photo, and a pinned one gets an orange diamond. The rest get amber reflectors that light up as they come up the road. On wide screens the dates move to the other lane. Details: [The Timeline](docs/THEME-MAINTENANCE.md#the-timeline).

**The signs.** The post count is a green highway sign at the roadside, and Featured items on a Profile are highway signs too. A preview puts up an orange sign that says Preview. Messages use road sign shapes: a green square when something worked, a red octagon when it didn't, and an amber diamond for a warning. Details: [The Signs](docs/THEME-MAINTENANCE.md#the-signs).

**Other people.** When the owner turns on ActivityPub, Following and Conversation run along the same road. Each post carries its author's photo on the line, or their initial. A content warning stays closed until you open it, and a photo that fails to load shows its description. Details: [Following and Conversation](docs/THEME-MAINTENANCE.md#following-and-conversation).

**Writing.** The composer is a journal page, with ruled paper and ink. Only the owner sees it. Details: [The Composer](docs/THEME-MAINTENANCE.md#the-composer).

**The end of the page.** The road runs out into the night, with one lit window. Details: [The End of the Page](docs/THEME-MAINTENANCE.md#the-end-of-the-page).

**Phones.** Phones and tablets get their own artwork, cut to their width, so a small screen doesn't load a big picture. A row of links too long for the screen scrolls, and an arrow points the way. Details: [Phones and Tablets](docs/THEME-MAINTENANCE.md#phones-and-tablets).

**Reading and access.** Text contrast is at least 4.5 to 1, or 3 to 1 for large text, except where a long site name on a computer reaches the sun. Every control shows keyboard focus. With reduced motion on, nothing moves. Details: [Reading and Access](docs/THEME-MAINTENANCE.md#reading-and-access) and the [3.0.0 checks](CHANGELOG.md#v300-validation).

**No code.** Bonumark Stream renders every page and owns its markup, and the theme only arranges and styles it. Its layout files place the parts of Home, a post, and a Profile, and Bonumark Stream checks each one before it uses it. There are two settings: one shows the post count, and one shows the date a Page was updated. Details: [Settings](docs/THEME-MAINTENANCE.md#settings), the [theme data boundary](THEME-DATA.md), and Bonumark Stream's [Theming](https://github.com/jimlunsford/bonumarkstream/blob/main/docs/THEMING.md) guide.

## How It Was Built

Jim Lunsford directs the project. He decides how the theme should look and what each change must do, tries the builds on his own sites, and approves every merge. AI tools write the code and the documents, and Claude drew the artwork, with code. By the Git history at commit `50483e3` (December 25, 2026), 58 commits:

- **Claude (Anthropic)**, through Claude Code and in a Claude chat, November 26 to December 24, 2026: 51 commits, from version 2.1.5 to 3.0.4.
- **Codex (OpenAI)**, September 13, 2026: 1 commit, which put version 2.1.4 in this repository.
- **Jim**, October 12, 2026: 1 commit, which added the license.
- **Merges:** 5 merge commits, each a merged pull request, from November 30 to December 25, 2026.

First Light was designed in the chat and finished in Claude Code. Then Jim opened it on his phone and found a site name running off the screen. Version 3.0.1 fixed that, and 3.0.2 made room on the sign for bigger post counts. Then he tried it on an iPhone, where the trees hid the bottom of his name. Version 3.0.3 raised it, but he could still see treetops cutting into the letters, so 3.0.4 stands it clear of every tree, on every screen. He tried that one on an iPhone, a Pixel, and three browsers on a laptop before he approved the merge.

Version 2.1.4 and the ones before it were made outside this repository, and its history doesn't say which tools wrote them. The name goes back further: the first Microblog Stream was a [WordPress theme for JimLunsford.net](https://jimlunsford.com/why-i-built-bonumark-stream/), before there was a Bonumark Stream.

Versions are checked on throwaway Bonumark Stream sites, at computer and phone widths, and installed the way an owner would install them. Since 3.0.0 the checks run in Firefox and WebKit as well as Chromium, and the [changelog](CHANGELOG.md) says what was checked for each version and what was not. The [guide](docs/THEME-MAINTENANCE.md#how-a-version-is-checked) says how. A pull request merges only when Jim says so.

## Run It

**What you need:** a Bonumark Stream site, version 0.7.2 or newer, as [theme.json](theme.json) states.

To install it:

1. Download the theme's [ZIP file](https://github.com/jimlunsford/microblog-stream-theme/archive/refs/heads/main.zip). Don't unzip it.
2. On your site, open **Admin → Settings → Themes** and choose **Install Theme**.
3. Choose the ZIP. Check **Activate after install** to use the theme right away. If you already have an older copy, check **Update existing theme** too.
4. Choose **Install Theme**.

If your server doesn't let PHP write theme files, Install Theme says so. [Installing by Hand](docs/THEME-MAINTENANCE.md#installing-by-hand) has the steps for that, and [Rolling Back](docs/THEME-MAINTENANCE.md#rolling-back) says how to return to the version before.

## Status

- **Version:** [theme.json](theme.json) names the version `main` carries, and the [changelog](CHANGELOG.md) opens with what it changed.
- **Releases:** there is no packaged release. The theme installs from this repository. The one tag, `v2.1.4`, marks the version the repository began with.
- **Live:** on [JimLunsford.net](https://jimlunsford.net/). `main` can be ahead of it.
- **Not covered by the checks:** Safari itself, real phones, screen readers, and posts arriving live from other sites.
- **Known limit:** the post count sign has room for any count up to 9,999. A bigger one can touch its border.

## Documents

- [Theme maintenance](docs/THEME-MAINTENANCE.md): how each part works, how to change it, and how to install it by hand
- [Theme data boundary](THEME-DATA.md): what the theme may hold, and what it does with Bonumark Stream's markup
- [Changelog](CHANGELOG.md): what each version changed
- [theme.json](theme.json): the version, the settings, and every file the site loads
- [LICENSE](LICENSE), and the font's license, [OFL-Overpass.txt](assets/fonts/OFL-Overpass.txt)
- In Bonumark Stream's repository: [Theming](https://github.com/jimlunsford/bonumarkstream/blob/main/docs/THEMING.md), [Declarative Layouts](https://github.com/jimlunsford/bonumarkstream/blob/main/docs/DECLARATIVE-LAYOUTS.md), and [manual theme deployment](https://github.com/jimlunsford/bonumarkstream/blob/main/docs/server/MANUAL-THEME-DEPLOYMENT.md)

## License and Credits

Copyright (C) 2026 Jim Lunsford. Microblog Stream is free software, licensed under **AGPL-3.0-or-later**: the GNU Affero General Public License, version 3 or any later version. [LICENSE](LICENSE) holds the license text. The artwork is original and part of the theme.

The font, Overpass, has its own license. It is Copyright 2021 [The Overpass Project Authors](https://github.com/RedHatOfficial/Overpass), under the [SIL Open Font License, Version 1.1](assets/fonts/OFL-Overpass.txt). The theme ships it as one variable file, cut down to Latin characters.

A [Phoenix 2:33 LLC](https://phoenix233.com) Project by [Jim Lunsford](https://jimlunsford.com).

## About the Maintainer

Jim Lunsford builds and maintains web applications, browser games, and publishing software, using AI workflows he built for coding and publishing. He writes the requirements and the build plan, directs the implementation with AI, tests what comes back, and decides what ships.

Featured projects:

- **[Free Country](https://github.com/jimlunsford/freecountry):** A free-to-play browser game for phones. Columbus, Indiana, has fallen to an invasion, and you stayed to fight to take it back. Each day you patrol, fight, and level up, working toward the bosses who hold the town. In development. Launching at [freecountrygame.com](https://freecountrygame.com/). [How it's built](https://jimlunsford.com/free-country-the-game-im-building/).
- **[Bonumark Stream](https://github.com/jimlunsford/bonumarkstream):** An open-source microblogging and independent publishing platform built with PHP and MariaDB. Features include content portability, customizable themes, and optional ActivityPub federation. [Project website](https://bonumark.org/).
- **[Legend of the Green Dragon: Resurrection](https://github.com/jimlunsford/legend-of-the-green-dragon-resurrection):** The preservation and modernization of a classic browser-based role-playing game. Updated for modern PHP and database environments, with substantial security improvements and a redesigned responsive interface. [Live website](https://legendofthegreendragon.com/).
- **[Only Empowerment](https://github.com/jimlunsford/only-empowerment):** A free, privacy-focused interactive educational platform built around four original personal development frameworks. Developed with TypeScript, Preact, and Vite, with an emphasis on accessibility and user privacy. [Live website](https://onlyempowerment.com/).
- **[Proof](https://github.com/jimlunsford/proof):** A custom WordPress theme developed specifically for independent authorship, long-form content, books, and digital publishing. [Live website](https://jimlunsford.com/).

Work with Jim: [Work With Jim](https://jimlunsford.com/work-with-jim/), or his [contact page](https://jimlunsford.com/contact-jim-lunsford/).
