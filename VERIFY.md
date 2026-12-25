# PHP and WordPress verification

## Result, 2026-12-25: executed in WordPress and WooCommerce

Each file in `snippets/` was loaded in WordPress 7.1.5 with WooCommerce 11.3.1 on a private test site, one PHP process per file, and checked against what its options promise. The earlier result (every file parses under PHP 8.2.0) still holds.

| File | Case | Checks | Result |
|---|---|---|---|
| `snippets/min-max-quantity-rules.php` | mm_standalone | 6 | PASS |
| `snippets/catalog-mode-quote-button.php` | cat_guests | 13 | PASS |
| `snippets/preorder-mixed-cart-notice.php` | pre_standalone | 5 | PASS |

The generator also emits 11 variants of these snippets (mm_defaults, mm_full, mm_category, mm_step_cartmin_nomax, cat_guests, cat_everyone, cat_https_apostrophe, cat_backslash_quotes, pre_block_all, pre_block_express, pre_block_direct). They use the same code paths, and all 11 of them pass (94 checks in total), but they are not in this repository.

Total in this run: 14 files, 118 checks, 14 files PASS.

Negative controls: two deliberately broken copies (minimum quantity 2 changed to 1; pre-order refusal disabled) each fail the matching checks, so the checks can fail.

### What ran
- WordPress 7.1.5, WooCommerce 11.3.1, PHP 8.2.0 (sha256 `68c96239a9b8095f21dd80af1714e5f270e4e08ef516821d90290da72d829a0e`), SQLite database drop-in 2.2.17 (legacy driver). The 3.x driver could not complete a commit on the test runtime, so it was not used.
- Each snippet is installed as a must-use plugin before WordPress boots, so its hooks register as they would on a real site.

### Verified (executed)
- Minimum, maximum, step and cart-minimum notices fire on the cart-check action that the cart and checkout pages run (`woocommerce_check_cart_items`), with the exact messages, and do not fire when the cart is within limits.
- Quantity input arguments follow the minimum, maximum and step settings, for the product in scope only.
- Guest catalog view: the price text replaces the price, and the quote button renders with the configured link and text (loop output). Logged-in users see the real price, except where prices are hidden for everyone.
- Guests cannot add a product that has quote removal on.
- Pre-order mixed cart: the second item is refused, in both orders, through the storefront add-to-cart form path. Two in-stock items are still allowed.

### Not verified (still inferred)
- A full single-product page request. The swap is registered and its link output is rendered, but the page was not requested.
- AJAX add-to-cart and the Store API (block cart and checkout). The pre-order check also runs in the Store API, which was not exercised.
- MySQL, a real browser, real customer logins, theme output, and tax settings other than WooCommerce defaults.
- Other WordPress or WooCommerce versions.

### Observed behaviour to decide on (not a failure)
With quote removal off and prices hidden for everyone, the product stays purchasable. The snippet does what its options say. Whether that combination is wanted is a product decision, and it has not been changed.

Limits: the checks run on one WordPress and WooCommerce version pair and one PHP build. Test on your own staging site before you use a snippet.
