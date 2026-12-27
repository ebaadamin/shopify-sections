# Shopify Sections

Standalone sections for Shopify Online Store 2.0 by **[Ebaad Amin](https://github.com/ebaadamin) · Spectre Soft**.

Each section fits in one Liquid file.

| Section | What it does | Theme editor controls |
| --- | --- | --- |
| [Spectre split hero](sections/spectre-split.liquid) | Pairs a feature image with editorial copy. Stacks image first below 750px and respects reduced motion. | Image, desktop position, eyebrow, heading, description, button and palette |
| [Spectre announcement bar](sections/spectre-notices.liquid) | Displays up to three messages side by side on desktop and stacked on mobile. | Reorderable notices, optional links and colors |
| [Spectre FAQ](sections/spectre-faq.liquid) | Lets shoppers expand multiple answers at once using a keyboard or pointer. | Heading, accent color, reorderable questions and rich text answers with links |
| [Spectre size guide](sections/spectre-size-guide.liquid) | Compares two measurements across sizes in a responsive table. | Caption, column labels, units, size rows and measuring instructions |
| [Spectre menu tiles](sections/spectre-menu-tiles.liquid) | Turns top-level menu links into a responsive grid and marks the current page. | Heading and Shopify menu |
| [Spectre customer quote](sections/spectre-quote.liquid) | Highlights one customer quote and preserves line breaks. | Quote, optional attribution, background and text colors |
| [Spectre store hours](sections/spectre-hours.liquid) | Shows opening times and closures by day, stacking each pair on small screens. | Heading, reorderable day groups, hours and optional note |
| [Spectre store search](sections/spectre-search.liquid) | Sends queries to Shopify search and retains the current search terms. | Search label, button text and products-only filter |
| [Spectre care steps](sections/spectre-care.liquid) | Displays numbered product care instructions in a responsive grid. | Heading, reorderable step titles and optional instructions |
| [Spectre policy summary](sections/spectre-policy.liquid) | Shows a short shipping or returns summary with an optional policy link. | Heading, rich text, link label and destination |
| [Spectre specifications](sections/spectre-specifications.liquid) | Displays product details as label and value pairs that stack on mobile. | Heading, reorderable labels and multiline values |
| [Spectre support banner](sections/spectre-support.liquid) | Gives shoppers a visible email address and a link to their email app. | Heading, support details and public email address |
| [Spectre promotion strip](sections/spectre-promotion.liquid) | Highlights a collection or campaign with a single link. | Heading, supporting text, link label and destination |
| [Spectre journal feature](sections/spectre-journal.liquid) | Highlights a blog post with its publication date and linked title. | Blog post and optional excerpt |
| [Spectre product pick](sections/spectre-product-pick.liquid) | Features a product with its image, linked title, starting price and availability. | Product, intro and price and availability labels |
| [Spectre product pairings](sections/spectre-pairings.liquid) | Shows up to four complementary products with linked titles, prices and availability. | Heading, product selection and price and stock labels |

## Install one section

1. Duplicate your theme and open **Edit code** on the copy.
2. Under **Sections**, create a file matching the linked filename, including the `.liquid` extension. Paste the entire source and save.
3. Open the theme editor, choose a template and select **Add section**. Search for the section name above.
4. Replace the sample copy and preview both desktop and mobile before publishing.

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
- **Journal feature** — Select a published blog post. Enable the excerpt to show up to 36 words from its summary or opening text. The section stays hidden until a post is selected.
- **Product pick** — Choose a product and adjust the labels for your storefront language. The section uses the lowest variant price and shows the starting price label when prices vary. A product without an image displays text alone.
- **Product pairings** — Choose up to four products that go together. Place the section below Product Pick or on a product template. The selection is manual and applies to every page using that template.

## Testing

The split hero, announcement bar, FAQ, size guide, menu tiles, customer quote, store hours, store search, care steps, policy summary, specifications and support banner passed Shopify Theme Check and local Chromium layout checks with sample data. The hero tests used mock images. Preview image cropping, keyboard focus and theme-specific styles in your storefront.

[MIT license](LICENSE)
