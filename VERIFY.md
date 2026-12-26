# PHP and WordPress verification

## Result, 2026-12-26: AJAX add-to-cart and the Store API, in part

The same runtime and the same 14 files, with three more paths run in-process: through WooCommerce's AJAX handler and the Store API's request handler, not over HTTP through a web server. 347 checks, 318 pass and 29 fail. The 29 failures are in the test's own expectations, not in the snippets, and the paths they cover are not claimed below.

Verified (executed):
- AJAX add-to-cart: for all 14 files, the minimum, maximum, step and cart-minimum notices fire after an AJAX add, with the exact messages. The pre-order second item is refused. Adding follows the quote rule: a guest cannot add a product whose quote removal is on, and a logged-in customer cannot either when prices are hidden for everyone; otherwise both can (81 of 81 checks).
- Store API add-item: the second pre-order item is refused in both orders with the snippet's message, and two in-stock items are accepted (4 files, 12 of 12 checks).
- Store API product data for catalog files: the guest sees the configured price text; the logged-in customer sees the real price, or the same hidden text where prices are hidden for everyone (4 of 5 catalog files; the fifth fails only on an encoding comparison in the test).

Not verified (checked, not claimed):
- Store API quantity rules. WooCommerce adjusts a requested quantity to the minimum, maximum and step before the snippet's checks run, so the quantity messages did not appear on that path. The test setup needs to change before this can be claimed.
- Block checkout. The checkout gate did not show the snippet's messages in the test, and this is not confirmed.
- A single-product page render. A product request runs the swap, but no theme page was rendered.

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
- A full single-product page render, the Store API quantity rules and block checkout. Partly run on 2026-12-26; see that section above.
- MySQL, a real browser, real customer logins, theme output, and tax settings other than WooCommerce defaults.
- Other WordPress or WooCommerce versions.

### Observed behaviour to decide on (not a failure)
With quote removal off and prices hidden for everyone, the product stays purchasable. The snippet does what its options say. Whether that combination is wanted is a product decision, and it has not been changed.

Limits: the checks run on one WordPress and WooCommerce version pair and one PHP build. Test on your own staging site before you use a snippet.
