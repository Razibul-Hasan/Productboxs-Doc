---
description: Install and activate ProductBoxes in under a minute.
---

# Install ProductBoxes

## Before you begin

| Requirement | Minimum |
| --- | --- |
| WordPress | 6.6 (tested up to 7.2) |
| WooCommerce | 9.0 (tested up to 11.2) |
| PHP | 7.4 |

{% hint style="warning" %}
**WooCommerce comes first.** ProductBoxes needs WooCommerce to be installed and active. WordPress tells you if it is missing.
{% endhint %}

## Install

{% tabs %}
{% tab title="From WordPress.org" %}
{% stepper %}
{% step %}
### Open Add New Plugin

In your WordPress admin, go to **Plugins → Add New Plugin**.
{% endstep %}

{% step %}
### Search

Search for **ProductBoxes** and find *ProductBoxes – Mix & Match Box Builder for WooCommerce*.
{% endstep %}

{% step %}
### Install and activate

Click **Install Now**, then **Activate**.
{% endstep %}

{% step %}
### Open ProductBoxes

**ProductBoxes** is now in your admin menu.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Upload a ZIP" %}
1. Go to **Plugins → Add New Plugin → Upload Plugin**.
2. Choose the `productboxes-mix-and-match-box-builder.zip` file and click **Install Now**.
3. Click **Activate Plugin**.
{% endtab %}

{% tab title="Manual (FTP)" %}
1. Unzip the plugin on your computer.
2. Upload the `productboxes-mix-and-match-box-builder` folder to `/wp-content/plugins/`.
3. Activate it on the **Plugins** screen.
{% endtab %}
{% endtabs %}

## Check that it worked

Open **ProductBoxes** in the admin menu. On a new shop you see **Create your first campaign**.

<figure><img src="../.gitbook/assets/v3.0/campaigns-first.webp" alt="The first screen: Create your first campaign, with a Create campaign button and an Import from a file link"><figcaption><p>The first screen on a new shop. From here you create a campaign or import one from a file.</p></figcaption></figure>

{% hint style="info" %}
**No products yet?** Add a few to WooCommerce first, each with a price. ProductBoxes builds every campaign from the products in your shop.
{% endhint %}

## Which version do I have?

Go to **Plugins → Installed Plugins** and look under ProductBoxes. These guides describe **3.0**. If you have 2.x, read [Update from 2.x to 3.0](update-to-3.md).

## Next step

{% content-ref url="quick-start.md" %}
[quick-start.md](quick-start.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
