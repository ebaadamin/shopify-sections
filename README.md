# Shopify Sections

Standalone sections for Shopify Online Store 2.0 by **[Ebaad Amin](https://github.com/ebaadamin) · Spectre Soft**.

Each section fits in one Liquid file. No app, JavaScript or external stylesheet required for the launch pair.

| Section | What it does | Theme editor controls |
| --- | --- | --- |
| [Spectre split hero](sections/spectre-split.liquid) | Pairs a feature image with editorial copy. Stacks image first below 750px and respects reduced motion. | Image, desktop position, eyebrow, heading, description, button and palette |
| [Spectre announcement bar](sections/spectre-notices.liquid) | Displays up to three messages side by side on desktop and stacked on mobile. | Reorderable notices, optional links and colors |

## Install one section

1. Duplicate your theme and open **Edit code** on the copy.
2. Under **Sections**, create a file matching the linked filename, including the `.liquid` extension. Paste the entire source and save.
3. Open the theme editor, choose a template and select **Add section**. Search for the section name above.
4. Replace the sample copy and preview both desktop and mobile before publishing.

For the hero, choose a photo with useful alt text. The button appears only when both its label and destination are set. For the bar, add a notice block per message. Keep messages short and set a destination only for actionable notices. Choose contrasting text and background colors.

## Testing

The launch pair passed Shopify Theme Check in a minimal theme and local Chromium layout checks at 320, 390, 749, 750 and 1440px using sample Liquid data and mock image tags. Check image cropping, keyboard focus and theme-specific styles in your own storefront.

[MIT license](LICENSE)


## [Spectre FAQ](sections/spectre-faq.liquid)

Install as above and select **Spectre FAQ**. Set the heading and accent color, then add or reorder question blocks. Each answer supports rich text and links. Incomplete entries stay hidden. Native disclosures work without JavaScript and allow several answers to stay open together.


## [Spectre size guide](sections/spectre-size-guide.liquid)

Follow the installation steps above and add **Spectre size guide** to a product template. Replace the sample measurements before publishing. Set the column labels and units, add one block per size and explain how to measure in the optional note. Empty size labels hide the row. Missing measurements display a dash.
