---
description: What stays the same, what changes, and how to give your campaigns the new look when you are ready.
---

# Update to 3.0

Updating is safe. Your campaigns, orders, analytics, blocks and shortcodes keep working, and shoppers see **no change** until you choose one.

## What stays the same

* **The look of your campaigns.** Each one keeps the look it has today.
* **Settings and prices.** Nothing is recalculated or reset.
* **Pages, blocks and shortcodes.** `[mmbb_box id="12"]` keeps showing the same campaign.
* **Orders and analytics.** Past sales stay where they are.

## What changes

* **The admin.** All your campaigns and their results are in one list: **Campaigns**. See [A tour of the admin](admin-tour.md).
* **The editor.** Five steps in plain words: Products, Deal, Extras, Look and Publish. See [Use the campaign editor](../guides/campaign-editor.md).
* **New campaigns** use the new look from the start.

## Update the plugin

{% stepper %}
{% step %}
### Make a backup

Take a backup, or try the update on a staging site first. This is good practice for any plugin update.
{% endstep %}

{% step %}
### Update

Go to **Plugins → Installed Plugins** and click **Update now** under ProductBoxes, or upload the new zip and choose to replace the current version.
{% endstep %}

{% step %}
### Clear your cache

If you use a caching plugin or a CDN, clear it once so shoppers get the new files.
{% endstep %}

{% step %}
### Look at one campaign

Open a campaign page in your shop, fill a box and add it to the cart. It should look and behave as before.
{% endstep %}
{% endstepper %}

## Give a campaign the new look

You do this one campaign at a time.

1. Go to **ProductBoxes → Campaigns** and open a campaign.
2. Open the **Look** step. It says **This campaign keeps its old look.**
3. Click **Use the new look** and check the preview on desktop, tablet and phone.
4. Click **Save**.

<figure><img src="../.gitbook/assets/v3.0/old-look.webp" alt="The Look step of a campaign, with the note This campaign keeps its old look and a Use the new look button"><figcaption><p>The switch sits at the top of the Look step. Nothing changes for shoppers until you save.</p></figcaption></figure>

{% hint style="info" %}
**Does it have a gift message?** With the old look, the names and the packing slip without prices need the [Step by step](../guides/step-by-step-flow.md) flow. With the new look they work on one page too.
{% endhint %}

{% hint style="success" %}
**Changed your mind?** Open **Look** again and choose **Use the old look again**.
{% endhint %}

{% hint style="warning" %}
**You added your own CSS?** The new look has different markup, so check **Look → Custom CSS**, and any box styles in your theme, after you switch. Developers find the details under [Two looks](../reference/developers.md#two-looks).
{% endhint %}

{% content-ref url="../whats-new-3-0.md" %}
[whats-new-3-0.md](../whats-new-3-0.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
