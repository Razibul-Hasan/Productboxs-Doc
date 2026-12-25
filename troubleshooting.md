---
description: Find the message you see, and fix it. Help for a campaign that does not show, a missing product, a locked button, coupons, gifts and more.
---

# Troubleshooting

{% hint style="info" %}
**Look at the page while you are logged in.** When a campaign can't be shown, ProductBoxes leaves a note in its place that only shop managers can read. Shoppers see nothing.
{% endhint %}

## What the note on the page means

| The note says | What to do |
| --- | --- |
| *This campaign is not live, so shoppers see nothing here.* | Click **Edit campaign** in the note and publish it, or switch on **Live** in the list. |
| *Box builders are disabled in the plugin settings.* | Go to **Settings** and switch on **Show campaigns in the shop**. |
| *This box builder points to a campaign that no longer exists.* | The number in the shortcode is wrong, or the campaign was deleted. Copy the shortcode again, or look in the [trash](guides/manage-campaigns.md#trash). |
| *2 products are hidden because they have no price.* | Give these products a price in WooCommerce. |

## The campaign does not show

### There is no note either

1. **Look at the right page.** On the **Campaigns** screen, the column **Where it shows** has the address.
2. **Clear your cache**: the cache plugin, the cache of your host, and your browser.
3. **Check the block or shortcode.** It has to be on the page itself, such as `[mmbb_box id="12"]`.

### It was there yesterday

Look at the status in the list. **Ended** means the end date has passed. Open the **Publish** step and choose other dates. **Off** means that somebody switched it off.

### Frequently bought together is missing

This type shows nothing, and no note, when there is nothing to offer. Check that:

* you are on one of the **product pages** you chose, and
* there is at least one add-on that is in stock. With **Chosen for you**, these are the cross-sells and upsells of the product, then products of the same category. [See how it works](guides/frequently-bought-together.md).

## A product is missing

| Is it… | Then |
| --- | --- |
| **without a price?** | It can't be sold. Add a price in WooCommerce. |
| **sold out?** | It is marked **Sold out**, or it is not in the list if **Hide sold-out products** is on. |
| **a product with sizes or colours, from a category or tag?** | Switch on **Include products with options** in the **Products** step. |
| **a version that leaves an option open**, such as *Any size*? | Edit the product and set every option. ProductBoxes can't know which one to pack. |

More in [Select products](guides/products.md).

## The button to the cart stays locked

The box is not complete yet. The line beside the button tells shoppers what is missing. It can be:

* **Too few items.** For **Buy more, save more**, the number is **Fewest to check out** in the **Deal** step.
* **An empty place** in a box with a set size.
* **A group or a section** that still needs a pick.

## "This page has expired. Reload it and try again."

ProductBoxes normally solves this by itself, so shoppers rarely see it. If they do, your cache keeps handing out an old copy of the page. Clear the cache. If it comes back, set your cache to keep this page for less than 12 hours, or leave the page out of the cache.

## A coupon does not work

Coupons are off for each campaign at the start. Open the campaign, go to the **Deal** step and switch on **Allow coupons**. The switch in **Settings** does not change a campaign you already have. See [Coupons](guides/discounts-and-rules.md#coupons).

## There is no "Edit box" link in the cart

* Is **Let shoppers edit a box in the cart** on? You find it in **Settings**.
* **Frequently bought together** and the **quiz** never have the link.
* The link needs a published page to open: the page you chose when you published the campaign. If there is none, choose a **Main campaign page** in **Settings**.

## Gift wrap is not on the order

The price of the wrap is part of the total of the box, without a line of its own. There are two ways to [see it at a glance](guides/gift-boxes.md#where-do-i-see-the-gift-wrap).

## The subscription does not show

Plans need the **WooCommerce Subscriptions** plugin. Until it is active, shoppers can only buy the box once. See [Subscription boxes](guides/subscription-boxes.md).

## It looks different from my shop

* **The colours or fonts don't fit.** Switch on [Match my theme](guides/design-and-templates.md#match-your-theme) in the **Look** step.
* **An older campaign looks different from a new one.** Campaigns from before 3.0 keep their old look until you choose [Use the new look](guides/design-and-templates.md#campaigns-from-before-3.0).
* **The preview is right, but the shop is not.** Click **Save**. Changes to a live campaign wait for you. Then clear your cache.

## Analytics shows only zeros

Check that **Count visits and sales** is on in [Settings](reference/settings.md#data). A new campaign also needs its first visitor.

## "Copy didn't work"

Your browser did not allow it. Select the text and copy it by hand.

## Still stuck?

Find out if another plugin is the cause:

1. Use a test copy of your site, so shoppers notice nothing.
2. Switch to a standard theme, such as Twenty Twenty-One, and switch off all plugins except WooCommerce and ProductBoxes.
3. Does it work now? Switch them on again one by one until the problem is back. The last one is the cause.

Then tell us what you found. [What to have ready →](support.md#what-to-have-ready)

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](demos.md) · 📚 [All support options](support.md)
{% endhint %}
