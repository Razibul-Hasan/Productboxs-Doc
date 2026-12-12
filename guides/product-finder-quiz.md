---
description: Ask shoppers a few questions, then recommend a set of products picked for them.
---

# Product finder quiz

A **Product finder quiz** asks shoppers a few quick questions, one at a time, and then shows a set of products chosen from their answers. Taking the whole set earns a discount. It works well for gifts, skincare, coffee and any catalogue where shoppers ask *"which one is right for me?"*

{% hint style="info" %}
**New in 2.1.** No product feeds or AI services are involved. Your answers map to your own categories, tags, attributes and prices, and everything runs on your store.
{% endhint %}

{% columns %}
{% column width="58%" %}
<figure><img src="../.gitbook/assets/v2.1/quiz-storefront-question.webp" alt="Quiz question Who is the gift for? with four answer cards"><figcaption><p>One question at a time, with progress at the top.</p></figcaption></figure>
{% endcolumn %}

{% column width="42%" %}
<figure><img src="../.gitbook/assets/v2.1/quiz-mobile.webp" alt="The same quiz on a phone, with answers stacked"><figcaption><p>On phones, answers stack into big tap targets.</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Build a quiz

{% stepper %}
{% step %}
### Create the box

Go to **ProductBoxes → Boxes**, click **Create box**, and choose **Product finder quiz**.
{% endstep %}

{% step %}
### Write your questions

On **Questions**, add **two to four** questions. Each question needs a title and at least two answers. For each answer you can set:

| Field | What it does |
| --- | --- |
| **Label** | The words on the answer card, for example *A coffee lover*. |
| **Image** | Optional. Turns the answer into a picture card. |
| **Shows** | The categories, tags or attributes this answer points to, for example *Coffee & tea*. |
| **Price range** | Optional **From** and **To** prices, for a budget question. |

Use the arrows to reorder questions and answers.

<figure><img src="../.gitbook/assets/v2.1/quiz-editor-questions.webp" alt="The Questions step with question 1 and its answers, each showing the category it points to"><figcaption><p>Each answer shows what it points to, for example Shows: Coffee &amp; tea.</p></figcaption></figure>
{% endstep %}

{% step %}
### Shape the result

On **Result**, choose what shoppers get at the end.

| Setting | What it does |
| --- | --- |
| **Products in the result** | How many products are in the recommended set (1 to 6). |
| **Discount type** | **Percent** or **Amount off**. |
| **Taking the full set saves** | The discount shoppers get when they take every product in the result. |
| **Intro line** | Shown under each question. Leave empty for the standard line. |
| **Fallback products** | Used to fill gaps so the result is never empty. |
| **Fixed results** | Optional. For one exact set of answers, pick the products yourself. |

<figure><img src="../.gitbook/assets/v2.1/quiz-editor-result.webp" alt="The Result step with Products in the result set to 3 and a 10 percent full-set saving"><figcaption><p>Shoppers see: 10% off, when they take the whole set.</p></figcaption></figure>
{% endstep %}

{% step %}
### Choose a look and publish

Pick a template on **Look**, then **Publish**. The quiz goes on a page like any other box.
{% endstep %}
{% endstepper %}

## What shoppers see at the end

<figure><img src="../.gitbook/assets/v2.1/quiz-storefront-result.webp" alt="The quiz result Picked for you with three products, the chosen answers with Change links, and Add all 3 to cart"><figcaption><p>The result shows the answers that picked it, so shoppers can change one without starting over.</p></figcaption></figure>

* **Picked for you**: the recommended products, each ticked **In your set**.
* **Their answers**, each with a **Change** link, plus **Retake the quiz**.
* The saving for taking the whole set, the old and new totals, and **Add all 3 to cart**.

## How products are picked

1. If the answers match a **fixed result** exactly, those products are shown.
2. Otherwise, products that match **every** answer come first, best sellers first.
3. Next come products that match the most answers.
4. Any gaps are filled from your **fallback products**, then your best sellers.

Only products that can go in a box are used: published, in stock and purchasable. The same answers always give the same result, so shoppers and your team see consistent recommendations.

{% hint style="success" %}
**Write questions about the shopper, not the product.** *"Who is the gift for?"* and *"What's your budget?"* convert better than *"Which category do you want?"*
{% endhint %}

## Limits

| | Most allowed |
| --- | --- |
| Questions | 5 (2 to 4 work best) |
| Answers per question | 6 |
| Products in the result | 6 |
| Fallback products | 20 |

{% content-ref url="campaign-types.md" %}
[campaign-types.md](campaign-types.md)
{% endcontent-ref %}

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
