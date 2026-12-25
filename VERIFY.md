# PHP syntax verification

What was checked: each file in `snippets/` parses as PHP 8.2.0.

- Binary: PHP 8.2.0 `php-cgi`, compiled to WebAssembly for WASI. Its sha256 is `68c96239a9b8095f21dd80af1714e5f270e4e08ef516821d90290da72d829a0e`. The runner checks it before it starts.
- Run: `php-cgi -q -l <file>` under wasmtime, one file per run.
- Result, 2026-12-25: all three files report `No syntax errors detected`.
- Negative control: a file with a known parse error exits non-zero with `Parse error`. The check is not a rubber stamp.

| File | Result |
|---|---|
| `snippets/min-max-quantity-rules.php` | No syntax errors detected |
| `snippets/catalog-mode-quote-button.php` | No syntax errors detected |
| `snippets/preorder-mixed-cart-notice.php` | No syntax errors detected |

Limits. This is a parse check only:

- The snippets have not run in WordPress or WooCommerce. Hook names and WooCommerce functions (`wc_add_notice`, `wc_price`, `has_term`, `WC()->cart`) are not executed here.
- Block checkout and the Store API are not tested.
- Only PHP 8.2 was used. Other 8.x versions were not run.

Each file starts with an `ABSPATH` guard. The min/max and catalog files escape the text they print (`esc_html`, `esc_url`). The pre-order file prints only fixed notice text.
