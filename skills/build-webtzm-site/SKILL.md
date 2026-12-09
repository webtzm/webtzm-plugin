---
name: build-webtzm-site
description: Write a small website with Webtzm forms built in and publish it at its own Webtzm address through the connected workspace. Use when the user wants a page or a small site that collects answers and has no hosting of their own.
---

# Build and publish a Webtzm site

1. **Call `site_guide` first.** It is the reference: a starter page on the
   Webtzm Kit, the Kit's themes and classes, the rules a page must follow,
   the form placeholder, the helper script, the exact library and font paths,
   and this workspace's limits. Follow it over anything here.
2. **Plan in a sentence or two** with the user: the pages, what each one
   collects, and the look. Pick the category from their words (landing,
   funnel, portfolio, business, restaurant, event, personal, blog, docs,
   catalog) and call `site_guide` with it for its sections and the theme
   presets; pick a theme that suits them and pass both to `create_site`.
   Use the facts they give; ask only for what you cannot infer. Never invent
   reviews, prices or numbers.
3. **Forms.** Ask once whether the user wants a Webtzm Form link (an address of its
   own to share) or a form on the site itself; when they are unsure, recommend
   the form on the site. Use an existing form (`list_forms`) or make one
   (`create_form`, each question's `key` a short descriptive snake_case name,
   never `q1`), and put `<div data-webtzm-form="frm_..."></div>` where it goes. Without
   Google connected, answers stay in the Webtzm Inbox: tell the user they read
   them in the Webtzm console. You cannot read what people submit.
4. **Images, best first.** They need the site, so make it with `create_site`
   first and publish once the pages use them. The user's own photos: give them the link from
   `create_site_upload_link`, then `get_site` lists each photo with a ready
   `<img>` tag. Then an image they attach or one you generate, saved with
   `add_site_image` and `file`. Then `find_images` and `add_site_image` with its
   `imageId`. Never link to an image on another website, give every image alt
   text, and leave credits to publishing, which writes them into the footer.
   A map is `<figure data-webtzm-map="the address"></figure>`.
5. **Build in one call.** `create_site` with `name` and every file in `files`.
   Show the owner the preview, ask what only they can say, and publish only on
   their yes: `publish: true` with `ownerApproved: true` in the same call, or
   `set_site_status` published afterwards. Publishing is its own call, so the
   owner's client may ask them to allow one more step: say so when you ask,
   and put every last file change in one `write_site_files` call just before
   it. If problems come back, each names a file and a line:
   fix them with `write_site_files` and call `set_site_status` published with
   the new `draftRevision`. A file over 1 MB goes alone with `write_site_file`
   in parts.
6. **Publishing is part of Pro.** On Free the site stays a private draft:
   give the upgrade link the tool returns and do not claim it is live. On Pro
   a site can also have its own name instead of its short code (`ownName`);
   mention it once, briefly, and only set one the user chose.
7. **Report** the site's address, written as plain text and never in bold or
   backticks, what each page does, which forms it uses
   and where their answers go, and any warnings. Do not send a test
   submission unless the user asks.

## Changing a site that already exists

A site made in the Webtzm console's Setup, uploaded by the owner or built in an
earlier chat is changed, never rebuilt. `get_site` lists its files and its
`draftRevision`; `read_site_file` returns one text file of the draft. Read each
file you will change, change only what the owner asked for, keep everything
else exactly as it is (their words, prices, pictures, links, form placeholders),
and write the changed files back with `write_site_files` and the
`draftRevision`. A site made in Setup is in the Webtzm look: a page with a
design of its own stops following Setup's theme and light or dark mode, so say
so in one sentence before you write one, and keep its `data-kit-section`
markers and use no colours of your own to keep the look. Then `check_site`,
show a preview, and publish only when the owner says yes.
