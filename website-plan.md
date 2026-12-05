# Larkline Estates, website plan (prototype v2)

## Design direction

Calm, warm and personal, like a good boutique hotel site: you want to keep scrolling, but nothing shouts. Warm sand backgrounds, a refined serif for headings (it echoes the serif in the logo), a clean sans for body text, generous whitespace and real street-level photography. The logo orange is kept, but used sparingly: the main button, small details and the thin orange "line" from the logo, which returns as a visual motif (section rules, the selling timeline, hover underlines).

Where the inspiration site is loud (condensed uppercase titles, hard grid, white), Larkline is softer: sentence-case serif headings, rounded photos, layered compositions and a warm dark section for the agents.

The site is built around what Claire said in the call:

- Sellers first. One main action everywhere: ask what your home is worth.
- Not a volume game. A short, curated list of homes, sold homes included as proof.
- Real people who know the streets. Agents with their neighborhoods and a direct phone and WhatsApp line.
- Help buyers decide: neighborhood and condo / townhome / single-family guidance.
- Buyers want an answer now: property pages put the agent's phone and WhatsApp next to the home, not a form.

## Sitemap

| Page | Type | Why |
| --- | --- | --- |
| Home | Page | One long page: selling, homes, neighborhoods, agents, journal and the valuation request. Most visitors only need this page. |
| Property | Template | One design for every listing. Each listing belongs to one agent, who is shown with direct contact options. |
| Homes archive | Template (built in v2: homes.html) | Full list with type and status filters, and a direct line to the agents. |
| Article | Template (built in v2: article.html) | One design for the journal articles. The example text is a sample until the real articles are found. |
| Valuation confirmation | State | Shown after the valuation form is sent (built into the home page in v1). |

Team and contact are sections on the home page instead of separate pages. The brief asks for a team page; a later version can add an agent page template if each agent needs more room.

## Structure

### Home

1. Header: logo, Homes, Neighborhoods, Agents, Journal, main button "What's my home worth?".
2. Hero: big serif headline for sellers, short intro, one button, then a wide street-level photo with proof figures.
3. Why Larkline: Claire's story (one agent from the first coffee to the closing) with the real office photo.
4. Selling with Larkline: three steps on the orange line, then proof (recently sold) and the main button again.
5. Featured home: one listing shown large.
6. Homes on our books: all twelve listings with simple type filters. Sold and under contract stay visible as proof.
7. Neighborhoods: the Miami Lakes aerial photo, every neighborhood and the agent who knows it, plus a short condo / townhome / single-family guide.
8. Agents: four agents with their neighborhoods and direct call and WhatsApp buttons.
9. Journal: three articles.
10. Valuation request: three-step form, with reassurance next to it, and a confirmation state.
11. Footer: office, phone, email, links, logo.

### Property (template, example: Loch Lomond Classic)

1. Header.
2. Title block: name, street and neighborhood, price, status.
3. Photo gallery: one large photo and four smaller ones.
4. Key facts: beds, baths, size, type.
5. Description and features, with the agent card next to it (sticky on desktop): photo, phone, WhatsApp, email.
6. About the neighborhood.
7. More homes from the same agent.
8. Quiet seller prompt: "Own a home nearby? Ask what it's worth."
9. Footer.

## Technical notes

- Built with the LWPR CSS framework (variables and classes), project classes at the end of the stylesheet.
- Title scale: modular, ratio 1.2 on mobile and 1.333 on desktop (48px to 90px for title-1).
- Fonts: Newsreader (headings) and Instrument Sans (body), from Google Fonts.
- CSS-only interactions: filter chips, multi-step form, mobile menu, scroll reveal and hover states. Reduced motion is respected.

## Changes in v2

- Hero: full-width street photo with the header on top of it, headline, one main button and a smaller stats row that counts up when it comes into view.
- Every action button has a round arrow icon.
- Section heads stacked: eyebrow, title and text close together, no paragraphs pushed to the far right.
- New agent photos.
- Neighborhoods: scroll-scrubbed video with three captions (video made from the two Miami Lakes aerial photos).
- Town of Miami Lakes sign beside the valuation form.
- New pages: homes archive (homes.html) and article template (article.html).
