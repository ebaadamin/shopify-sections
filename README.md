# Shopify Sections

Standalone sections for Shopify Online Store 2.0 by **[Ebaad Amin](https://github.com/ebaadamin) · Spectre Soft**.

Each section fits in one Liquid file. The collection uses warm neutrals, forest green accents and serif headings by default. The announcement bar uses a dark background for contrast.

## Customize the design

Use the theme editor to set each section’s colors, typography, alignment, width, corner radius and spacing. Choose separate vertical padding for desktop and mobile. Full width fills the available theme container. The Theme font option inherits the surrounding typography.

Sections with buttons offer solid, outline and text link styles. Image sections include crop and position controls. Choose contrasting foreground and background colors and check the result in your theme preview.

| Section | What it does | Theme editor controls |
| --- | --- | --- |
| [Spectre split hero](sections/spectre-split.liquid) | Pairs a feature image with editorial copy. Stacks image first below 750px and respects reduced motion. | Image, desktop position, mobile and desktop heights, zoom, eyebrow, heading, description and button |
| [Spectre announcement bar](sections/spectre-notices.liquid) | Displays up to three messages side by side on desktop and stacked on mobile. | Notices, optional links, spacing and separators |
| [Spectre FAQ](sections/spectre-faq.liquid) | Lets shoppers expand multiple answers at once using a keyboard or pointer. | Heading, question spacing, rich text, initial open state and single or multiple answers |
| [Spectre size guide](sections/spectre-size-guide.liquid) | Compares two measurements across sizes in a responsive table. | Caption, columns, size rows, missing value label, stripes and measuring instructions |
| [Spectre menu tiles](sections/spectre-menu-tiles.liquid) | Turns top-level menu links into a responsive grid and marks the current page. | Heading, menu, columns, spacing and arrows |
| [Spectre customer quote](sections/spectre-quote.liquid) | Highlights one customer quote and preserves line breaks. | Quote, attribution, type size, italic style and attribution line |
| [Spectre store hours](sections/spectre-hours.liquid) | Shows opening times and closures by day, stacking each pair on small screens. | Heading, day groups, hours, row spacing, stacking and note |
| [Spectre store search](sections/spectre-search.liquid) | Sends queries to Shopify search and retains the current search terms. | Search label, hint, button text, width and products-only filter |
| [Spectre care steps](sections/spectre-care.liquid) | Displays numbered product care instructions in a responsive grid. | Heading, step titles, instructions, columns and spacing |
| [Spectre policy summary](sections/spectre-policy.liquid) | Shows a short shipping or returns summary with an optional policy link. | Heading, rich text, link label, destination and stacking |
| [Spectre specifications](sections/spectre-specifications.liquid) | Displays product details as label and value pairs that stack on mobile. | Heading, labels, multiline values, spacing and stripes |
| [Spectre support banner](sections/spectre-support.liquid) | Gives shoppers a visible email address and a link to their email app. | Heading, support details, email address and stacking |
| [Spectre promotion strip](sections/spectre-promotion.liquid) | Highlights a collection or campaign with a single link. | Heading, supporting text, link label, destination and stacking |
| [Spectre journal feature](sections/spectre-journal.liquid) | Highlights a blog post with its publication date and linked title. | Post, image, date, excerpt and word limit |
| [Spectre product pick](sections/spectre-product-pick.liquid) | Features a product with its image, linked title, starting price and availability. | Product, intro, image position, price and availability controls |
| [Spectre product pairings](sections/spectre-pairings.liquid) | Shows up to four complementary products with linked titles, prices and availability. | Heading, products, mobile and desktop columns, spacing, price and stock controls |

## Install one section

1. Duplicate your theme and open **Edit code** on the copy.
2. Under **Sections**, create a file matching the linked filename, including the `.liquid` extension. Paste the entire source and save.
3. Open the theme editor, choose a template and select **Add section**. Search for the section name above.
4. Replace the sample copy and preview both desktop and mobile before publishing.

For an existing installation, replace the contents of the matching file in your duplicate theme. The original setting IDs and block types are preserved. Review the new defaults and preview before publishing.

## Setup notes

- **Split hero** — Choose a photo with useful alt text. Set both the button label and destination to display the button.
- **Announcement bar** — Add one block per message. Keep notices short and link only those with a destination. Choose contrasting text and background colors.
- **FAQ** — Add or reorder question blocks. A question appears only when both the question and answer are filled in.
- **Size guide** — Add the section to a product template. Replace the sample measurements, include units in the column labels and add one block per size. Blank size labels hide rows. Missing measurements display a dash.
- **Menu tiles** — Choose a menu with top-level links. Clear the heading to use the menu title. An empty menu hides the section.
- **Customer quote** — Enter a quote you have permission to publish. Add an attribution if desired and choose contrasting colors. A blank quote shows a prompt only in the theme editor.
- **Store hours** — Replace the sample schedule with your opening times. Group days with the same hours, enter Closed for days off and add a holiday or time zone note if needed. Incomplete rows stay hidden.
- **Store search** — Set the label and button text. Enable **Search products only** to exclude pages and articles. Preview a query in your store to check results.
- **Care steps** — Replace the sample laundry instructions with guidance for your product. Add one block per step and drag blocks to change their order. Steps without titles stay hidden.
- **Policy summary** — Add a short summary that matches your current policy. Set both the link label and destination to show a link to the full policy. The section appears once you add summary text.
- **Specifications** — Add one block per product detail. Fill both fields to display a row. Use a new line for each part of a longer value. The section is hidden on the storefront when all rows are incomplete.
- **Support banner** — Enter a public support email address and optionally add response hours or support details. A blank address shows a prompt in the theme editor only.
- **Promotion strip** — Set both a descriptive link label and a destination. Add supporting text if needed. An incomplete link hides the strip on the storefront.
- **Journal feature** — Select a published blog post. Enable the excerpt to show up to the selected word limit from its summary or opening text. The section stays hidden until a post is selected.
- **Product pick** — Choose a product and adjust the labels for your storefront language. The section uses the lowest variant price and shows the starting price label when prices vary. A product without an image displays text alone.
- **Product pairings** — Choose up to four products that go together. Place the section below Product Pick or on a product template. The selection is manual and applies to every page using that template.

## Testing

All 16 sections passed Shopify Theme Check in a minimal theme. Local Chromium checks used sample data and mock image and money filters at eight widths from 320 to 1440px, with default, customized and long-text layouts. Preview real images, prices and theme styles in Shopify before publishing.

[MIT license](LICENSE)
