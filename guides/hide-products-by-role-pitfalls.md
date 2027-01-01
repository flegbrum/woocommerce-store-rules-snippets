# Hiding products from a customer role: where naive snippets leak

A common request: wholesale products should not be visible to retail customers. The usual first attempt is a `pre_get_posts` filter that adds a `tax_query` or `post__not_in` for the shop loop. It hides the products on the shop page and nothing else. Check each route below before you trust a role rule.

## Where a loop-level filter leaks

| Route | Why it still shows the product |
|---|---|
| Search | The search query is a different main query and is not always filtered the same way. |
| Store API (`/wp-json/wc/store/v1/products`) | Block product grids and block carts read products through the Store API, which the loop filter does not touch. |
| Direct product URL | The single product template loads the product by ID or slug, without a shop query. |
| Related and upsell products | They are queried separately and can list a hidden product. |
| Feeds, sitemaps and REST routes | Each one builds its own product query. |
| Cart and checkout | A product already in a cart can stay there, and a direct add-to-cart link can add it. |

## What to do

1. List every place a product is shown or bought on your store. The [role-audit checklist](https://mercuriocreations.com/tools/woocommerce-hide-products-role-audit) has fourteen of them.
2. Choose one enforcement point per route. Hide on the product, not on the listing alone.
3. Test each route in a private window, logged out and logged in with the other role.
4. Refuse purchases server-side for a role that may not buy the product, so a direct link cannot add it.

A snippet that covers only the shop loop gives a false sense of security. That is why this repository ships no such snippet.

## Maintained options

Where the rule must hold on every route, a maintained plugin with a test matrix is safer than a hand-written filter. [Hide Products by User Role](https://wordpress.org/plugins/copperquill-hide-products-by-role/) is free on WordPress.org. [Hide Products by User Role Pro](https://mercuriocreations.com/hide-products-pro?src=gh-snippets) is €49 a year incl. VAT and is a separate product. The other maintained options are listed in the [README](../README.md).
