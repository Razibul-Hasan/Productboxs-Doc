---
description: Every hook with its arguments, the two looks, ready recipes, the data of a box, and how to build the plugin.
---

# Hooks and REST API

How to extend ProductBoxes from your own plugin or theme. Every hook starts with `mmbb_`.

{% hint style="info" %}
The hooks on this page are the way to extend the plugin. PHP classes under `MixMax\BoxBuilder` are internal and may change in any release, unless this page names them. The source code is on [GitHub](https://github.com/Razibul-Hasan/productboxes-mix-and-match-box-builder).
{% endhint %}

## Words used here

| Word | Meaning |
| --- | --- |
| **Campaign** | One offer as the shop owner set it up. A post of the type `mmbb_campaign`. |
| **Box** | What a shopper filled in. It lives on a cart line, and later on an order line. |
| **Container product** | The hidden WooCommerce product a box is sold as. One for each campaign. |
| **Minor units** | Money as a whole number: 12.50 is `1250` in a shop with two decimals. |

A campaign has one of these types:

| Type | In the editor |
| --- | --- |
| `tiered` | Buy more, save more |
| `fixed` | Build a box |
| `groups` | Pick from each group |
| `bundle` | X for $Y deal |
| `curated` | Product bundle |
| `fbt` | Frequently bought together |
| `quiz` | Product finder quiz |

The browser never decides a price or a rule. The server checks and prices each box when it is added, and again whenever WooCommerce calculates the cart.

## Hooks

### Boxes, the cart and orders

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_validate_box` | filter | `$error`, `$items`, `$campaign` | Refuse a box for your own reason. Return an error code, or `null` to accept. |
| `mmbb_box_errors` | filter | `$errors` | Give your error codes a message and an HTTP status. |
| `mmbb_pricing_quote` | filter | `$quote`, `$config`, `$items`, `$options` | Change the price of a box. |
| `mmbb_box_shipping_class` | filter | `$class_id`, `$item_classes`, `$items`, `$container` | Choose the shipping class of a one-line box. |
| `mmbb_subscriptions_available` | filter | `$available` | Return `false` to keep subscription plans off. |
| `mmbb_box_added_to_cart` | action | `$cart_item_key`, `$box`, `$campaign`, `$edited` | React when a shopper adds or updates a box. |
| `mmbb_box_ordered` | action | `$item`, `$box`, `$order` | Save your own data when a box becomes an order line. |

`mmbb_validate_box` and `mmbb_pricing_quote` run on every cart calculation, so keep them quick.

`mmbb_box_ordered` runs before WooCommerce saves the order. Meta you add to `$item` or `$order` is kept without calling `save()`. It runs for orders only, not for the subscription made along with one.

### What shoppers see

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_storefront_campaign` | filter | `$campaign` | Change or translate the texts of a box. Prices and rules still come from the saved campaign. |
| `mmbb_storefront_payload` | filter | `$payload`, `$campaign`, `$args` | Change the data the box is drawn from. It is printed in the page, so never add anything private. |
| `mmbb_storefront_setting` | filter | `$text`, `$key` | Translate a text from the settings, such as `word edit` or `word gift`. |
| `mmbb_page_layout` | filter | `$layout`, `$post` | Return `false` to keep the page template of your theme on a page with a page design. |
| `mmbb_structured_data` | filter | `$data`, `$campaign` | Change the schema.org list printed after a box. Return an empty array for none. |

### Campaigns

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_campaign_config_defaults` | filter | `$defaults` | Set what a new campaign starts with. |
| `mmbb_templates` | filter | `$templates` | Add your own starts to the **New campaign** screen, with their `title` and `description`. A campaign made from one takes the deal and the look from its `config`. |
| `mmbb_ensure_container_product` | filter | `$result`, `$campaign_id` | Stop a publish by returning a `WP_Error`. |
| `mmbb_page_marker` | filter | `$marker`, `$page`, `$campaign_id` | Change what is put on an existing page when a campaign is published there. |
| `mmbb_campaign_saved` | action | `$id`, `$config` | React when a campaign is created or saved. |
| `mmbb_box_page_created` | action | `$page_id`, `$campaign_id` | Set up the page the plugin made for a campaign. |

### Analytics

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_track_events` | filter | `$enabled` | Return `false` to turn all analytics off. |
| `mmbb_events_address_limit` | filter | `$limit` | Change how many events one network address may send in an hour. 3000 to begin with, `0` for no limit. |
| `mmbb_order_exchange_rate` | filter | `$multiplier`, `$order` | Correct the rate that turns the amounts of an order into the shop currency. |

### Currencies and languages

WPML, Polylang and the [supported currency switchers](compatibility.md#plugins) need no code. These hooks are for others.

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_convert_amount` | filter | `$amount`, `$kind` | Convert a campaign's own amounts. `$kind` is `price`, `discount` or `fee`. |
| `mmbb_products_cache_context` | filter | `$context` | Keep cached product lists apart for visitors who see different prices or languages. Append to the text you get. |
| `mmbb_display_product_id` | filter | `$id` | Show a translation in place of a product. |
| `mmbb_canonical_product_id` | filter | `$id` | Find the original behind a translated product. |
| `mmbb_canonical_term_ids` | filter | `$ids`, `$taxonomy` | The same for categories and tags. |
| `mmbb_display_term_ids` | filter | `$ids`, `$taxonomy` | The categories a visitor sees in place of a product's own. |
| `mmbb_before_catalog_query`, `mmbb_after_catalog_query` | action | none | Switch to the default language around the plugin's catalogue searches, and back. |

{% hint style="warning" %}
`mmbb_canonical_product_id` decides what a box accepts. Only ever return a translation of the id you were given.
{% endhint %}

### Other plugins, themes and emails

| Hook | Type | Arguments | Use it to |
| --- | --- | --- | --- |
| `mmbb_compatibility_integrations` | filter | `$classes` | Add an integration class, or remove one of ours. |
| `mmbb_is_page_builder_request` | filter | `$is_builder` | Return `true` inside the editor of a page builder, where the box shows as a placeholder. |
| `mmbb_email_begin` | action | `$order`, `$sent_to_admin`, `$plain_text`, `$email` | Fire it before an email plugin prints order lines, so boxes are laid out for email. |
| `mmbb_email_end` | action | The same four, usually `null, false, false, null` | Fire it when that email is done. |
| `mmbb_our_plugins` | filter | `$plugins` | Change the list on the **More plugins** screen. |

## Two looks

Version 3 draws boxes in a new look. A campaign made before keeps the old one until its owner clicks **Use the new look**. The look is saved as `design.layout_version`: `3` is the new look, `1` and `2` are the old one.

Each look has its own markup, script and style sheet, and a page loads only what it needs.

| | Old look | New look |
| --- | --- | --- |
| **Source** | `src/storefront` | `src/storefront3` |
| **Script and style handle** | `mmbb-storefront` | `mmbb-storefront-3` |
| **Outer element** | `.mmbb-builder` | `.mmbb-builder[data-look="3"]` |

If your theme or plugin styles boxes, start your new rules with `.mmbb-builder[data-look="3"]`, so they don't touch boxes in the old look. The colours, fonts and corners of a box are CSS variables on that element. All hooks on this page work for both looks. Class names are not a promise: they may change in any release.

### Page designs

A page with a [page design](../guides/page-designs.md) has a script and style sheet of its own, `mmbb-storefront-3-page`, and the body class `mmbb-page-design`. It takes the plugin's page template, so the design reaches both edges of the window. A page with a template of its own keeps it.

A header that stays at the top of the window can cover a box. Say how high it is, and boxes stop below it:

```css
:root {
	--mmbb-sticky-header: 80px;
}
```

## Recipes

### Turn analytics off

```php
add_filter( 'mmbb_track_events', '__return_false' );
```

### Show the gift wrap on the order

The price of gift wrap is part of the box. To see it on the order as a line of its own, also when it is free:

```php
add_action(
	'mmbb_box_ordered',
	function ( $item, $box ) {
		if ( ! empty( $box['gift']['enabled'] ) ) {
			$item->add_meta_data( __( 'Gift wrap', 'acme' ), __( 'Yes', 'acme' ), true );
		}
	},
	10,
	2
);
```

Customers see this line on their order, too.

### Refuse a box

Allow at most one bottle in each box:

```php
add_filter(
	'mmbb_validate_box',
	function ( $error, $items, $campaign ) {
		$bottles = 0;
		foreach ( $items as $item ) {
			if ( has_term( 'wine', 'product_cat', $item['product_id'] ) ) {
				$bottles += $item['qty'];
			}
		}
		return $bottles > 1 ? 'acme_too_many_bottles' : $error;
	},
	10,
	3
);

add_filter(
	'mmbb_box_errors',
	function ( $errors ) {
		$errors['acme_too_many_bottles'] = array(
			'message' => __( 'A box holds one bottle at most.', 'acme' ),
			'status'  => 400,
		);
		return $errors;
	}
);
```

Return `$error`, not `null`, when you have no objection, so other callbacks keep theirs. A box already in the cart that no longer passes is taken out, with a notice.

### Save something with the order

```php
add_action(
	'mmbb_box_ordered',
	function ( $item, $box, $order ) {
		$item->add_meta_data( '_acme_box_size', array_sum( wp_list_pluck( $box['items'], 'qty' ) ) );
	},
	10,
	3
);
```

### Send mixed boxes in one shipping class

A box on one cart line can have only one shipping class. When its items have different ones it gets none, unless you choose:

```php
add_filter(
	'mmbb_box_shipping_class',
	function ( $class_id, $item_classes ) {
		$bulky = get_term_by( 'slug', 'bulky', 'product_shipping_class' );
		return $bulky && in_array( $bulky->term_id, $item_classes, true ) ? $bulky->term_id : $class_id;
	},
	10,
	2
);
```

### Add an integration

```php
use MixMax\BoxBuilder\Compatibility\Integration;

final class Acme_Currency extends Integration {
	public function is_active() {
		return function_exists( 'acme_convert' );
	}

	public function register() {
		add_filter(
			'mmbb_convert_amount',
			function ( $amount ) {
				return acme_convert( $amount );
			}
		);
		add_filter(
			'mmbb_products_cache_context',
			function ( $context ) {
				return $context . '|acme:' . acme_currency();
			}
		);
	}
}

add_filter(
	'mmbb_compatibility_integrations',
	function ( $classes ) {
		$classes[] = Acme_Currency::class;
		return $classes;
	}
);
```

Load the class and add the filter from your plugin's main file, or on `plugins_loaded`. The class `Integration` exists only while ProductBoxes is active, so check for it first.

## The box data

A cart line holds the box as an array under the key `mmbb_box`. An order line holds it as JSON:

```php
$box = json_decode( (string) $item->get_meta( '_mmbb_box' ), true );
```

| Key | Holds |
| --- | --- |
| `campaign_id` | The campaign. |
| `items` | A list of `{ product_id, variation_id, qty, unit_price_minor }`. |
| `size` | The number of items in the size picked, for a `fixed` box. Otherwise `0`. |
| `mode` | How the cart shows it: `bundle` (one line) or `items` (a line for each item). |
| `gift` | `{ enabled, message, to, from, hide_prices }`. `enabled` is `true` when the shopper chose gift wrap. |
| `free_gift` | The free gift in the box, or `null`. |
| `plan` | `{ interval, period, discount }`, only on a subscription box. |
| `anchor` | The product of the page, only in an `fbt` box. |
| `quiz_answers` | The answers and the products they picked, only in a `quiz` box. |
| `quote` | The price: `subtotal`, `discount`, `fee`, `total` and more, in minor units. |

Read it, but don't write it. The plugin builds a cart box again on every calculation.

An order with a box that asked for a packing slip without prices has the order meta `_mmbb_hide_prices` set to `yes`, so your packing slip tool can find it.

## REST API

The admin screens use `/wp-json/mmbb/v1/`. Every route needs a signed-in user who can `manage_woocommerce`, except `events`, which takes anonymous analytics from the shop. The routes serve the plugin's own screens and may change in any release.

## Build from source

You need Node 20.19 or later, PHP 7.4 or later, Composer, and a WordPress install with WooCommerce that holds this folder in `wp-content/plugins`.

```sh
npm ci
composer install
npm start          # rebuild on every change
npm run build      # production build
npm run plugin-zip # build, zip, and check what is in the zip
```

<!-- cta -->
---

{% hint style="success" %}
**Need help or want it done for you?**

💬 [Chat with live support](https://bestwebexpert.com/) · 🧑‍💻 [Hire an expert](https://bestwebexpert.com/) · 🎮 [Try the live demos](../demos.md) · 📚 [All support options](../support.md)
{% endhint %}
