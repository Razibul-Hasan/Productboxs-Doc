---
description: Show add-on items under Add to cart on product pages, with a discount that grows with each extra item.
---

# Frequently bought together

**Frequently bought together** adds a compact block to your product pages. Shoppers tick the extras they want and add everything to the cart in one click. Each extra item raises the discount, so the block nudges a bigger order without a separate page.

{% hint style="info" %}
**New in 2.1.** Unlike other box types, this one lives on **product pages**, not on a page of its own.
{% endhint %}

<figure><img src="../.gitbook/assets/v2.1/fbt-storefront.webp" alt="A product page with the Frequently bought together block under Add to cart"><figcaption><p>The block under Add to cart. The product on the page is always included.</p></figcaption></figure>

## Set it up

{% stepper %}
{% step %}
### Create the box

Go to **ProductBoxes → Boxes**, click **Create box**, and choose **Frequently bought together**.
{% endstep %}

{% step %}
### Choose suggestions

On **Suggestions**, decide where the suggested items come from:

| Option | What happens |
| --- | --- |
| **Automatic** | ProductBoxes uses the product's **cross-sells**, then its **upsells**, then other products from the **same category**. Each product page gets its own suggestions. |
| **Pick products** | You choose the items. The same products are suggested on every page, in the order you set. |

<figure><img src="../.gitbook/assets/v2.1/fbt-editor-suggestions.webp" alt="The Suggestions step with Pick products selected and three suggested products listed"><figcaption><p>With Pick products, reorder suggestions with the arrows. The preview shows a real product page.</p></figcaption></figure>
{% endstep %}

{% step %}
### Set the discount

On **Discount**, set the block options and the discount tiers.

| Setting | What it does |
| --- | --- |
| **Most suggestions** | How many extras shoppers can add: 2, 3 or 4. |
| **Block title** | The heading above the list. Leave it as *Frequently bought together* or write your own. |
| **Discount tiers** | The discount at each item count. The count **includes the product on the page**. |

For example, *2 items = 5% off* and *3 items = 10% off* means the product plus one extra saves 5%, and the product plus two extras saves 10%.

<figure><img src="../.gitbook/assets/v2.1/fbt-editor-discount.webp" alt="The Discount step with block settings and discount tiers"><figcaption><p>Block settings at the top, discount tiers below.</p></figcaption></figure>
{% endstep %}

{% step %}
### Choose the product pages and publish

Click **Publish**. Under **Show on these product pages**, search for and tick each product whose page should show the block, then publish.

<figure><img src="../.gitbook/assets/v2.1/fbt-publish-pages.webp" alt="The Publish dialog listing Espresso Roast and Pour-Over Blend as the product pages"><figcaption><p>Pick the product pages the block appears on.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## What shoppers see

* The product on the page is listed first, marked **This item**, and is always included.
* Each suggestion has a checkbox, ticked by default.
* A running line such as **saving 10% now** shows the current discount, with the old and new totals.
* **Add 4 items to cart** adds the product and every ticked extra together.

{% hint style="success" %}
**Start with Automatic** if you already fill in cross-sells and upsells in WooCommerce. Switch to **Pick products** when you want the same hero add-ons everywhere, like a mug with every coffee.
{% endhint %}

## Good to know

* The Boxes list shows **2 product pages** (or however many you picked) in the **Shown on** column, instead of a page link.
* The block follows your template's colours, so it matches your other boxes.

{% content-ref url="campaign-types.md" %}
[campaign-types.md](campaign-types.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
