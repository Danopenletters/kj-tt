# Kjøtt Supply Co. — site redesign

A redesign concept for [kjottsupplyco.com](https://www.kjottsupplyco.com): hand-cut, hand-stitched leather goods.

It's a static site with no build step. `index.html` is the whole site, so it deploys straight to Cloudflare Pages.

## What's in it
- **Home**: hero, Christmas gift edit, featured products, a section on the leathers, the making process, the bespoke band, care/balm, and an Instagram strip
- **Shop** (`#/shop`): each model is listed once with leather swatches, instead of one listing per colour. Filters include Under £20 and Under £50
- **Product pages** (`#/product/<id>`): gallery, leather choice, thread colour, free monogram, quantity, and a link into bespoke
- **Bespoke builder** (`#/bespoke`): pick a piece (or describe a new one), leather, thread, logo and monogram, then add notes, a reference photo and a needed-by date. A live SVG preview updates as you choose. The commission goes into the bag with every choice attached
- **Bag drawer**: saved in the browser

## Not wired up yet
- **Checkout** opens a placeholder. Next it needs connecting to a real checkout: Shopify Buy Button, Stripe Payment Links / Checkout, or Snipcart.
- **Bespoke requests** need to reach the maker by email or as an order, for example through a Cloudflare Pages Function plus an email service, or Formspree.
- **Product images** currently load from the existing Wix media URLs. Copy them into `/images` before the Wix site is switched off.
- **Products** are a `P` array near the top of the `<script>`. Edit prices, stock and variants there.

## Deploy (Cloudflare Pages)
Connect this repo in Cloudflare → Workers & Pages → Create → Pages → Connect to Git. There's no framework preset or build command. Set the output directory to `/`.
