---
description: Place a campaign anywhere, with the block or the shortcode, and change how it shows in that one place.
---

# Shortcode and block

On the **Publish** step ProductBoxes puts a campaign on a page for you. To place it yourself, use the block or the shortcode. The products, the deal and the dates always come from the campaign.

## Block

1. Open a page in the WordPress editor.
2. Add the block **ProductBoxes Box Builder**.
3. Choose your campaign. Only active and scheduled campaigns are listed.

In the sidebar you can change how it shows on this page:

| Option | Choices |
| --- | --- |
| **Template** | One of the ten templates, or the one of the campaign |
| **Box summary** | **Auto**, **Panel**, **Bar** or **Both** |
| **Products per row** | **Auto**, 3, 4 or 5 |
| **Show the hero** | The sticker, headline and countdown above the products |

## Shortcode

Click **Copy shortcode** in the list of campaigns or on the **Publish** step. Paste it where your theme or page builder takes shortcodes.

```
[mmbb_box id="12"]
```

### Attributes

| Attribute | Values | Without it |
| --- | --- | --- |
| `id` | The number of the campaign | Needed |
| `layout` | `panel`, `bar`, `both` | As set in the campaign |
| `columns` | `3`, `4`, `5` | As set in the campaign |
| `hero` | `true`, `false` | `true` |
| `template` | One of the names below | As set in the campaign |

| Template | Name for the shortcode |
| --- | --- |
| Spotlight | `spotlight` |
| Clean list | `clean` |
| Guided steps | `steps` |
| Gift tray | `gift` |
| Color block | `bold` |
| Pastel | `pastel` |
| Editorial | `editorial` |
| Night | `night` |
| Split screen | `split` |
| Compact card | `compact` |

### Examples

Four products in a row:

```
[mmbb_box id="12" columns="4"]
```

The Night template, without the title, for a page that has its own:

```
[mmbb_box id="12" template="night" hero="false"]
```

The box in a bar at the bottom:

```
[mmbb_box id="12" layout="bar"]
```

{% hint style="info" %}
**Frequently bought together** shows on product pages only. It needs no block and no shortcode.
{% endhint %}

{% content-ref url="../guides/publishing.md" %}
[publishing.md](../guides/publishing.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
