---
description: What was added, improved and fixed in each release of ProductBoxes.
---

# Changelog

Everything that changed, newest first.

## 3.0.0

A simpler admin, a five-step editor, a seventh campaign type and eight full page designs. [Read the full release notes →](whats-new-3-0.md)

**New**

* **A simpler admin**, made of the parts WordPress itself uses. [One list of campaigns](guides/manage-campaigns.md) with their results replaces the Dashboard and the Boxes screen.
* **A campaign editor in five steps**: Products, Deal, Extras, Look and Publish. It asks one thing at a time, in plain words. [Use the campaign editor](guides/campaign-editor.md).
* [**Pick from each group**](guides/pick-from-each-group.md), the seventh campaign type. Shoppers choose a number of products from each group, in a list, tabs or steps.
* [**Eight full page designs**](guides/page-designs.md): Cocoa, Routine, Roastery, Gift studio, Crate, Atelier, Lookbook and Market. Every word, picture, colour and part can be changed.
* **A new look for all kinds of boxes**, in all ten templates. New campaigns use it. Older ones keep their look until you choose **Use the new look**, and you can go back.

**Added**

* Example prices next to the deal, worked out with your own products.
* Mistakes are explained, with a button that solves them or opens the right place.
* Every sentence shoppers read in the new look can be changed, under **Look → All other words**.
* The words next to a box in the cart, on orders and in emails can be changed in the settings.
* **Find a setting** in the editor, and a preview you can click to open the settings of a part.
* A warning when colours are hard to read, and one when another window saved the same campaign.
* An automatic number of products per row, and the labels **Most popular** and **Best value** on a deal.
* A box says how many of a product are left when a shopper asks for more.
* Pictures in the new look fit by themselves. Photos fill their place, and products on a white background are shown whole on a soft colour.

**Improved**

* Analytics, Settings and the start of a new campaign.
* Drafts save by themselves. Changes to a live campaign go live only when you choose **Save**.
* Works with more themes: the summary stops below a sticky header in Twenty Fourteen, Kadence, Elastra and other block themes, and the "back to top" button of OceanWP no longer covers **Add to cart** on phones.

**Fixed**

* Code in a product name could stop a box from loading in older versions of WordPress.

**For developers**

* Boxes with the new look have their own markup, script and style sheet. See [Two looks](reference/developers.md#two-looks).

Campaigns you already have keep their look, settings and prices.

## 2.3.0

**Added**

* Quick setup: answer up to three questions and get a finished box, ready to publish.
* Ready-made boxes ask only for what they need, such as your products.
* The preview shows example products from your shop until you pick your own.
* After publishing: view the box, copy its link or copy the shortcode.
* A clear "How many of the same product?" choice in place of a number.

**Improved**

* Each step shows the main settings first. The rest is under "More options".
* The Look step is one list, without tabs.
* A new box needs a name of its own before it goes live.
* "As many as they like" follows when you change a box size.

**Fixed**

* Box sizes without a discount could not be published.
* "&" in a box name showed as its HTML code when a user who can't save HTML had typed it.
* A countdown without an end date could block a box without saying where.
* Publishing through the REST API without a page address failed.
* Keyboard focus was lost after publishing.

## 2.2.0

**Added**

* [Subscription plans](guides/subscription-boxes.md), with WooCommerce Subscriptions.
* [Box sections](guides/extras.md#sections) with their own minimum and maximum.
* [Products with options](guides/products.md#products-with-options) in category and tag boxes, and on Frequently bought together pages.
* One card per product, with an options picker.
* Product search, and a link to share a filled box.
* [Import and export](guides/manage-campaigns.md#move-campaigns-to-another-shop) of boxes.
* [WPML and Polylang](reference/languages.md) support, and German, Spanish and French translations.
* A product list for search engines and visitors without JavaScript.
* More hooks for developers.

**Fixed**

* **Add to cart** failing on pages cached for more than a day.
* Shipping classes ignored for boxes sold as one line.
* Analytics revenue on stores with several currencies, and after partial refunds and reopened orders.
* The analytics event limit could be bypassed.
* Right-to-left styles missing from parts of the box.
* The button of the sticky bar on a row of its own in narrow columns, and on the Night template.
* Box styles loading on every page with classic themes before WordPress 6.9.

**Improved**

* Less than half the JavaScript on box pages.
* Fewer database queries on every page and in the cart.

## 2.1.1

* **Added:** Twenty Twelve, Twenty Nineteen and Twenty Twenty theme compatibility.
* **Fixed:** quiz text unreadable on the Gift template.
* **Fixed:** Frequently bought together names and button cut off in narrow product columns.
* **Fixed:** the position of the "Your box" panel on the Split and Editorial templates.
* **Fixed:** Clean, Steps and Compact templates on phones.
* **Fixed:** the required item toggle on Twenty Twenty-One, and the sticky bar under the WoodMart phone toolbar.
* **Fixed:** box scripts loading on pages that only show the shortcode as text.
* **Improved:** live preview in the box editor, with tablet and phone frames.

## 2.1.0

Three new campaign types and a step-by-step gift box flow. [Read the full release notes →](whats-new-2-1.md)

**Added**

* [**Product bundle**](guides/product-bundle.md), [**Frequently bought together**](guides/frequently-bought-together.md) and [**Product finder quiz**](guides/product-finder-quiz.md) campaign types.
* [**Step-by-step box building**](guides/step-by-step-flow.md): box size, items, gift note and review, one screen at a time.
* **To and From names** on gift messages, and a **packing slip without prices**.
* **Trash for boxes**, with restore and permanent delete.
* **CURCY** and **FOX (WOOCS)** currency switcher support.
* **Bricks, Flatsome, WoodMart, BestWebExpert, Twenty Ten, Twenty Sixteen** and **Twenty Twenty-One** theme compatibility.
* Compatibility with more cache, discount, wholesale, side cart, checkout and email plugins.

**Changed**

* Campaign types renamed: Tiered discount is now **Buy more, save more**, Fixed box size is **Build a box**, and Bundle price is **X for $Y deal**.

**Fixed**

* Picks lost when switching to a smaller box size.
* Boxes dropped from the cart when stock runs short.

**Improved**

* Box editor, live preview and Dashboard.
* Text and colours in dark templates.

No data changes.

## 2.0.4

* **Added:** Divi theme and Divi Builder compatibility.
* **Added:** a notice for products hidden for having no price.
* **Fixed:** Compact, Night, Split and Bold templates on phones.
* **Fixed:** SiteGround Optimizer JavaScript minification.
* **Fixed:** older React versions on the page.
* **Fixed:** fixed-cart coupons on boxes that do not allow coupons.
* **Fixed:** restocking refunded "One line" boxes.
* **Improved:** tax class for "One line" boxes, and Analytics and Boxes screen speed.

## 2.0.3

* **Fixed:** download links in customer emails for "One line" boxes.
* **Added:** Plugins page.
* **Improved:** box image thumbnails in the Boxes list and Dashboard, loading placeholders on admin screens, and a smaller plugin download.

## 2.0.2

* **Fixed:** downloads for "One line" boxes.
* **Added:** box image picker and the Live Preview demo store.
* **Improved:** product photo fallback for boxes, and a smaller plugin download.

## 2.0.1

* **Fixed:** WooPayments Multi-Currency prices in the cart.
* **Fixed:** shipping on boxes of virtual products.
* **Fixed:** Style tab options per template.
* **Added:** show or hide the headline and intro.
* **Added:** a single-size Fixed Box skips the size step.
* **Added:** Elastra, Extendable and Inspiro theme compatibility.

## 2.0.0

A major redesign.

* Redesigned WordPress admin dashboard and box management.
* New **three-step editor** with a guided publish flow.
* **Live, theme-aware preview** for desktop, tablet and mobile.
* **10 customizable, responsive storefront templates**.
* Redesigned analytics and settings.
* Local fonts and accessibility improvements.
* WooPayments Multi-Currency compatibility.
* Astra and Blocksy compatibility.
* Better responsive layouts, keyboard navigation and publishing validation.
* Existing campaigns, boxes, orders, analytics, hooks, blocks and shortcodes are preserved.

## 1.0.0

Initial release with tiered discounts, fixed-size boxes, bundle pricing, storefront builder, cart and checkout support, analytics and settings.

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](demos.md) · 📚 [All support options](support.md)
{% endhint %}
