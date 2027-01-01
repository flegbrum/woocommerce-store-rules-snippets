# woocommerce-store-rules-snippets

Small WooCommerce snippets for store rules that shops keep rebuilding: minimum and maximum order quantities, catalog mode with hidden prices and a quote link, and pre-order items in mixed carts. Each file is a starting point for a site-specific plugin or a child theme. They are not a plugin.

**Status.** All 14 files were loaded in WordPress 7.1.5 with WooCommerce 11.3.1 on a test site, and the checks pass for the behaviour they describe (see [VERIFY.md](VERIFY.md) for what was and was not run). Test on your own staging site before you use one.

## Index

| Problem | File | Known gaps |
|---|---|---|
| Min/max quantity per product, per category, or a cart minimum | `snippets/min-max-quantity-rules.php` | Classic cart and checkout hooks only. Block cart and block checkout are not covered. |
| Hide prices and show a quote link instead of add-to-cart | `snippets/catalog-mode-quote-button.php` | The Store API still returns prices. Page caches can serve a logged-in view. |
| Stop a pre-order item and an in-stock item sharing one cart | `snippets/preorder-mixed-cart-notice.php` | Express payment buttons and the Store API can add items another way. |
| Hide products from one customer role | [guides/hide-products-by-role-pitfalls.md](guides/hide-products-by-role-pitfalls.md) | No snippet on purpose. A loop-level filter leaks through search, the Store API and direct URLs. |

None of the snippets reads or writes orders, so order storage (HPOS) is not involved. Test the cart and checkout path on your own theme.

## Block Checkout and the Store API

WooCommerce's block cart and block checkout add and price items through the Store API, not through the classic `add_to_cart` path. The snippets use classic hooks. Where a rule must hold in block checkout too, a maintained plugin is safer than a raw snippet.

## Maintained plugins (free, WordPress.org)

- [Min/Max Order Rules for WooCommerce](https://wordpress.org/plugins/copperquill-minmax-order-rules-for-woocommerce/)
- [Catalog Mode & Quote Requests](https://wordpress.org/plugins/copperquill-catalog-mode-quote-requests/)
- [Pre-Order Hold & Release Date for WooCommerce](https://wordpress.org/plugins/copperquill-pre-order-hold-for-woocommerce/)
- [Hide Products by User Role for WooCommerce](https://wordpress.org/plugins/copperquill-hide-products-by-role/): per-product role hiding across shop, search, blocks, Store API, REST and sitemaps.

The Pro versions go further. Order Limits Pro adds variation-level limits and user-role cart rules. Catalog Mode & Quote Requests Pro adds hidden prices by role and category, quote exports and extra form fields. [All-Access](https://mercuriocreations.com/all-access-pro?src=gh-snippets) bundles all three. Product pages: [Order Limits Pro](https://mercuriocreations.com/order-limits-pro?src=gh-snippets), [Catalog Mode Pro](https://mercuriocreations.com/catalog-mode-pro?src=gh-snippets), [Pre-Order Hold Pro](https://mercuriocreations.com/pre-order-hold-pro?src=gh-snippets), and [All-Access](https://mercuriocreations.com/all-access-pro?src=gh-snippets).

[Hide Products by User Role Pro](https://mercuriocreations.com/hide-products-pro?src=gh-snippets) hides whole products from a customer role. It costs €49 a year incl. VAT and is a separate product: it is not included in All-Access.

## Interactive tools

The generators behind these snippets run in the browser, with no network calls: [mercuriocreations.com/tools](https://mercuriocreations.com/tools). The page also has a role-audit checklist and a mixed-cart risk checker.

## Use

1. Copy one file into a site-specific plugin or a child theme.
2. Change the numbers and text inside the file (for example the quantities, the quote URL and the meta key) to match your store.
3. Test logged out, with tax on, on a staging copy, with a pre-order item and an in-stock item in the cart.

## Licence and contact

MIT, see [LICENSE](LICENSE). Questions and fixes: open a GitHub issue, or write to support@mercuriocreations.com.
