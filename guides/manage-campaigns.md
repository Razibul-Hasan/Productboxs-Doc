---
description: Turn campaigns on and off, copy them, move them to another shop, and get back what you deleted.
---

# Manage your campaigns

**ProductBoxes → Campaigns** is the home of everything you made. You see what each campaign earned, where shoppers find it, and whether it is on.

<figure><img src="../.gitbook/assets/v3.0/campaigns-list.webp" alt="The Campaigns screen with the columns Campaign, Where it shows, and Sales, 30 days"><figcaption><p>Sales are those of the last 30 days.</p></figcaption></figure>

## Turn one on or off

Use the **Live** switch in the list. Shoppers no longer see the campaign, and your settings stay. Changed your mind? Click **Undo** in the message at the bottom.

| You see | It means |
| --- | --- |
| **Live** | Shoppers can buy it. |
| **Off** | You switched it off. |
| **Scheduled** | It starts on the date you set. |
| **Draft** | You haven't published it yet. |
| **Ended** | Its end date has passed. |

Use the filter above the list to see only one kind, or search by name.

## The menu of a campaign

Click **⋮** at the end of a line.

<figure><img src="../.gitbook/assets/v3.0/campaigns-row-menu.webp" alt="The menu of a campaign with View in the shop, Copy shortcode, Make a copy, Export and Move to trash"><figcaption><p>Everything you can do with one campaign.</p></figcaption></figure>

| Choice | What it does |
| --- | --- |
| **View in the shop** | Opens it as shoppers see it. |
| **Add to a page** | Shown when the campaign is on no page yet. |
| **Copy shortcode** | Ready to paste on a page. |
| **Make a copy** | A draft with the same settings. Handy for a new season. |
| **Export** | Saves it to a file. |
| **Move to trash** | Takes it out of the shop. You can get it back. |

## Several at once

Open the **⋮** menu above the list and choose **Select several**. Tick the campaigns, then choose **Turn on**, **Turn off**, **Copy**, **Export** or **Move to trash** in the bar below.

<figure><img src="../.gitbook/assets/v3.0/campaigns-select.webp" alt="Three campaigns are ticked, with a bar that says 3 picked and the actions beside it"><figcaption><p>Three campaigns, one click.</p></figcaption></figure>

## Move campaigns to another shop

Build a campaign on a test site and take it to your live shop, or share it between two shops.

{% stepper %}
{% step %}
### Export

In the first shop, choose **Export** in the menu of a campaign, or **Export all** in the menu above the list. You get a `.json` file.
{% endstep %}

{% step %}
### Import

In the other shop, open the **⋮** menu above the list and choose **Import**. Drop the file in the window.

<figure><img src="../.gitbook/assets/v3.0/campaigns-import.webp" alt="The Import campaigns window with a place to drop the file"><figcaption><p>Every campaign arrives as a draft, so nothing goes live by itself.</p></figcaption></figure>
{% endstep %}

{% step %}
### Check and publish

Open each draft, look at the products and publish it.
{% endstep %}
{% endstepper %}

Products are matched by their SKU, and if there is none, by their address. ProductBoxes tells you which ones it could not find in this shop.

{% hint style="info" %}
**Give your products a SKU.** It is the surest way to find the same product in another shop.
{% endhint %}

## Trash

A campaign you move to the trash stays there for 30 days. To get it back, open **Trash** in the **⋮** menu above the list.

<figure><img src="../.gitbook/assets/v3.0/campaigns-trash.webp" alt="The Trash screen with the campaign Summer sampler, a Restore button, and Empty the trash at the top"><figcaption><p>Restore brings a campaign back with all its settings.</p></figcaption></figure>

* **Restore** brings it back.
* **Delete for good** removes it. Past orders keep their details, and past sales stay in Analytics.
* **Empty the trash** removes everything in it.

{% hint style="warning" %}
**The 30 days are a WordPress setting.** If your site has no trash (`EMPTY_TRASH_DAYS` is `0`), campaigns are deleted right away. ProductBoxes asks you first.
{% endhint %}

{% content-ref url="cart-checkout-orders.md" %}
[cart-checkout-orders.md](cart-checkout-orders.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
