---
description: What a box looks like in the cart, at checkout, on the order and in emails, and how stock is counted.
---

# Cart, checkout and orders

A box is one thing for your shopper and several products for your stock. ProductBoxes takes care of both.

## In the cart

<figure><img src="../.gitbook/assets/v3.0/shop-cart.webp" alt="The cart with a gift box for $34.30, its contents, the box discount, gift wrap, the names, the message and an Edit box link"><figcaption><p>One line for the box, with everything the shopper chose.</p></figcaption></figure>

Shoppers see the contents, what they save and the gift details. With **Edit box** they open the box again, change it and update the cart.

{% hint style="info" %}
**Edit box** is there for every box shoppers fill themselves, and for a product bundle. Add-ons from **Frequently bought together** and the result of a **quiz** have no such link, because there is no box to open again.
{% endhint %}

### One line or every item

You decide under **Settings → Cart**, with **How a box looks in the cart**.

| Choice | What shoppers see | Good for |
| --- | --- | --- |
| **One line** | The box and its price, with the items under the name | Most shops |
| **Every item** | Each item on its own line, with its own price | Shops that need a price for each item, such as for returns |

## At checkout

<figure><img src="../.gitbook/assets/v3.0/shop-checkout.webp" alt="The checkout with the same gift box in the order summary"><figcaption><p>The same details, down to the packing slip without prices.</p></figcaption></figure>

ProductBoxes works with the **Cart and Checkout blocks** and with the classic cart and checkout. Prices are always worked out by your shop, not by the browser, and checked again in the cart.

## On the order

You find everything on the order in WooCommerce:

* **Contents**: every item and how many
* **Box discount**: the saving, in percent and in money
* **Gift to**, **Gift from** and **Gift message**
* **Packing slip: Prices hidden**, if the shopper asked for it
* **Your answers**, for a quiz
* **Free gift**

Gift wrap is part of the price of the box and has no line of its own. See [Where do I see the gift wrap?](gift-boxes.md#where-do-i-see-the-gift-wrap)

## In emails

| Setting | What it does |
| --- | --- |
| **List the items in each box** | Shows the contents in order confirmations and invoices. |
| **Send me the gift message** | Shows gift details in your new-order email. The customer's email never has them, so a surprise stays a surprise. |

## Stock

With **Take the items out of stock** on, every item in a box is counted. Sell a box with two teas, and the stock of that tea goes down by two. If you cancel an order, the items go back.

What if something sells out while it is in the cart? ProductBoxes checks every box again. If there is stock for only some of the boxes, it keeps as many as it can. If there is none, it takes the box out. Either way the shopper reads why.

## Coupons

Each campaign has its own **Allow coupons** switch on the **Deal** step. It is off at the start. See [Coupons](discounts-and-rules.md#coupons).

## Shipping and downloads

* **Downloads** in a box keep their own download limits and expiry. Customers find them in their order and under **My account → Downloads**.
* **Only virtual products?** Then the box needs no shipping, unless there is gift wrap or a real product in it.
* **Different shipping classes** in one box? A box on one line can have only one class. When its items have different ones, it gets none. A developer can [choose the class](../reference/developers.md#send-mixed-boxes-in-one-shipping-class).

## Change the words

**Edit box**, **Contents**, **Box discount**: all of these can say what you want. Go to [Settings → Words](../reference/settings.md#words).

{% content-ref url="analytics.md" %}
[analytics.md](analytics.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
