---
layout: default
title: Audiences
parent: Core Concepts
nav_order: 9
---

# Audiences

One page, two or three kinds of visitor, each seeing the blocks meant for them: private and business customers, members and visitors, developers and business, markets, A/B variants. Declare the audiences once in settings, and every block and block group gets a **Shown to** setting. No template changes.

## Settings

```ts
// templates/settings.ts
content: {
  audiences: {
    label: 'Shown to', // optional: the setting's name in the admin
    options: [
      { value: 'developers', label: 'Developers' },
      { value: 'business', label: 'Business' }
    ],
    default: 'business' // the audience a visitor sees before choosing; defaults to the first
  }
}
```

Run `npx sailor db:update` after adding it. One audience setting per site.

## Editing

- **Shown to** sits under the anchor in each block's and group's settings (the settings icon). Tick the audiences it's for; none ticked shows it to everyone, which is also what a new block gets.
- Blocks and groups for some audiences only show those audiences as tags.
- The **audience menu** in the editor's header, after the language, shows only what the chosen audience sees, in the page route and the editor. Blocks keep their page numbers, so the gaps show where the other audiences' blocks are.
- Blocks belong to their translation, so each language sets its audiences on its own blocks.
- MCP: `describe_type` lists the audiences, `get_item` returns `audiences` as a list, and `update_item` takes one (`[]` for everyone). An unknown audience is refused.

## The site: visitors pick their audience

The default. Every audience's blocks go out in the page, so it's the same HTML for everyone and caches as one response. Spread `blockAttrs` on each block's wrapper and `blockGroupAttrs` on each group, as for [anchors](templates.md#anchors):

```svelte
<section {...blockAttrs(block)}><MyBlock {block} /></section>
```

They add `data-audiences="developers"` to blocks for some audiences only. `handleSailorHooks` then adds to every page:

- `data-audience="<default>"` on `<html>`, and CSS that hides blocks for the other audiences. Without JavaScript, and for search engines, the default audience shows.
- A script in `<head>` that picks the audience from `?for=<audience>` or the `sailor_audience` cookie before the page is drawn, so there's no flash of the wrong audience.
- A script at the end of `<body>` that gives the visible audience's blocks the plain anchor ids (below).

The scripts take SvelteKit's CSP nonce when there is one.

Switch audiences with `sailorcms/utils/audience`:

```svelte
<script>
  import { audience, setAudience, watchAudience } from 'sailorcms/utils/audience';
  watchAudience(); // once, in the root layout
</script>

<button aria-pressed={audience.current === 'business'} onclick={() => setAudience('business')}>
  Business
</button>
```

- `audience.current`: the audience showing, reactive. While the page hydrates it's the default, as the server rendered it, then the visitor's.
- `setAudience(audience)`: shows that audience at once, remembers it in the cookie, takes `?for=` out of the address bar and fires `sailor:audience` on `window`, for block scripts (a video, scroll tracking) that should act only while their block shows.
- `watchAudience()`: follows `?for=` on every navigation, client-side ones and links in content included, and takes it out of the address bar.
- `audienceHref(audience)`: a link to the page showing that audience, `/?for=developers`, to share or link from elsewhere.
- `imageLoading(block)`: `'lazy'` for blocks shown to some audiences only. Lazy images in hidden blocks never load; ones already in view load right away.

```svelte
<img {src} {alt} loading={imageLoading(block)} />
```

**Hide only with CSS.** Don't filter blocks by audience in a component: the server doesn't know the visitor's audience, so the browser would render different blocks than the server sent, and hydration breaks.

**Anchors.** Blocks for different audiences can share an anchor (`#features` on both). The visible audience's block gets the plain id and the others get the audience added (`features--developers`), so `/#features` lands on the one showing. `blockAttrs` keeps the ids right when Svelte renders the block again.

## The site: the site picks the audience

For members and visitors, markets, A/B tests: pick the audience on the server, from the session, a cookie, a geo header or a sticky random pick.

```ts
// src/hooks.server.ts
handleSailorHooks(event, resolve, {
  resolveAudience: (event) => (event.locals.user ? 'members' : 'visitors')
});
```

Sailor sets `event.locals.audience` to the audience (the default when the hook returns something else) and adds none of the scripts or CSS. Render only that audience's blocks:

```ts
import { visibleBlocks } from 'sailorcms/utils/blocks';

const blocks = visibleBlocks(page.blocks, event.locals.audience);
```

`visibleBlocks` leaves out groups along with their blocks, and clears the audiences on what it keeps, so anchors render as plain ids.

## Good to know

- **Not access control.** When visitors pick, every audience is in the HTML. Anything private needs a server-side check.
- **Caching.** Visitors pick: one cached page. The site picks: the page differs per visitor, so set `Vary` on what `resolveAudience` reads, or cache it privately.
- **Search engines** see every audience when visitors pick, every audience's headings included; it's one page, so mixed snippets are expected. When the site picks, they see the audience `resolveAudience` gives them, usually the default.
- **Markets or languages.** Use a [translation](content-translation.md) when the words differ (`en-GB`, `en-US`), and an audience when only prices, shipping or contact details do.
- **Search** indexes every audience's text with its page.
