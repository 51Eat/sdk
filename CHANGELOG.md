# Changelog

## 2.6.0

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 and 2.5.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.6.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Everything in 2.5.0, plus fixed bundles. Generated from an integration of 51Eat/web (`sdk-integration-2.6.0` at c3076892: `sdk-integration-2.5.0` 0524d855 with `subscriptions-popups-merge` a8f9e1a8 and `51eat-403` 8289bd6f, which sits on `51eat-402`), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. **These endpoints exist only behind switched-off flags and are not on the production API yet** (weight units, discounts, tips, pop-ups, subscriptions, bundles). `a8f9e1a8` (a 422 when a cart holding a subscription is moved to a pop-up) changes no SDK type.

Nothing was removed and no method, parameter or type was renamed: every export, client method and request type of 2.5.0 is still there. Upgrading from 2.5.0 needs no runtime changes. Type checking can flag the "Type corrections" below, and hand-built objects of response types that gained required fields (see "Added").

### Added

- Bundles (51EAT-402, 51EAT-403): `business.commerce.bundles` with `create`, `getOptions`, `previewTax` and `setComponents` (`PUT /business/commerce/products/{product}/bundle`), plus the `BusinessBundleFormOptions` and `BusinessBundleTaxPreview` types and the `./business/commerce/bundles` package export.
- `ProductResource.kind` (`standard` or `bundle`) and, for a bundle, `ProductResource.bundle` (its `components`, `tax_code`, `tax_basis` and `packaged`). `ProductResource.tax_code` is the code a bundle is taxed under.
- `CatalogProduct.kind` and `CatalogProduct.parts` (what one bundle holds; `null` for any other product), and `Cart.Lines.Item.parts` (each part with its stock at the cart's location; `null` when the line is not a bundle).
- `CartQuote.blocker.code` can be `too_many_lines`: a cart holds at most 45 different lines. A `line_unavailable` refusal from `commerce.checkout.pay` carries `part` when a bundle's part ran out.

These are required in the response types, so code that builds `ProductResource`, `CatalogProduct` or `Cart` objects by hand, such as test fixtures, needs `kind` and `parts` too.

### Type corrections

These change what TypeScript sees; the JSON the API returns for existing fields does not change.

- `CartQuote.Blocker.Code` gains `"too_many_lines"` (also on `SubscriptionDelivery.quote` and the quote returned by `commerce.checkout.quote`). An exhaustive `switch` or a `Record<Code, ...>` over it needs the new case.
- `business.commerce.products.update`: `UpdateProductRequest.tax_code` is now optional (it was required), because a bundle's tax code is worked out from its parts and none is sent for a bundle. Code that sends it is unchanged; code that reads `tax_code` off the request type, such as one derived with `Omit<UpdateProductRequest, ...>`, needs to handle `undefined`.

### Other

- `fern/overrides.yml` (in web) already groups the bundle operations under `business.commerce.bundles`, so none of them is a top-level client.

## 2.5.0

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.5.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Everything in 2.4.0, plus buyer subscriptions. Generated from an integration of 51Eat/web (`sdk-integration-2.5.0` at 0524d855: `sdk-integration-2.4.0` d8177434 with `subscriptions-popups-merge` 063d8c20, which is `subscriptions-web-api` merged with `51eat-400` and `51eat-390`), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. **These endpoints exist only behind switched-off flags and are not on the production API yet** (weight units, discounts, tips, pop-ups, subscriptions).

Nothing was removed and no method, parameter, or type was renamed: every export, every client method and every request type of 2.4.0 and 2.3.0 is still there. Upgrading from 2.4.0 needs no runtime changes and no type corrections, only the new required response fields below on hand-built objects.

### Added

- Subscriptions (51EAT-306, 51EAT-410):
  - `customer.subscriptions` for the buyer: `list`, `skipDelivery`, `pause`, `resume`, `getChangeOptions`, `change` (`quantity` is a decimal string), `startCardUpdate`, `updateCard` and `cancel`. `UpdateSubscriptionCardRequest.agreed` is a required boolean; the card update is refused unless it is `true`.
  - `commerce.subscriptionDeliveries` (`get`, `pay`) to pay a delivery the buyer's bank asked them to confirm.
  - `business.commerce.subscribers` for the seller: `list`, `listOrders`, `listFailedDeliveries`, `pause`, `resume` and `end`, and `business.commerce.products.setRecurringOffer`. `BusinessSubscriber` has `can_pause`, `can_resume`, `can_end` and `timezone`; `BusinessFailedDelivery` has `timezone`.
  - `BuyerSubscription.can_resume` and `SubscriptionDelivery.payable` are booleans; `BuyerSubscription.upcoming_deliveries` is `SubscriptionCycle[]`.
- `features.subscriptions` on `BusinessMe` (`GET /business/me`) and on `CustomerUser` (so also on login responses): whether buyer subscriptions are switched on for the active business.
- `CatalogProduct.subscription` (the frequencies and discount a signed-in buyer may subscribe at, or `null`), `CartQuote.subscription` (the terms the buyer agrees to) and `Cart.Lines.Item.subscription_frequency_weeks`.

These are required in the response types, so code that builds `BusinessMe`, `CustomerUser`, `Cart`, `CartQuote` or `CatalogProduct` objects by hand, such as test fixtures, needs them too.

### Other

- A subscription cart takes no discount and no tip: `Cart.discount_code` and `Cart.tip` are always `null` on it (a doc-comment change; the types already allow `null`).
- `fern/overrides.yml` (in web) groups the subscription operations under the namespaces above, so none of them becomes a top-level client.

## 2.4.0

Published to npm under the `next` dist-tag, not `latest`. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.4.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Generated from an integration of 51Eat/web (`sdk-integration-2.4.0` at d8177434: `staging` adc550fb with `selling-pack-food-seo`, `51eat-400` and `51eat-390`), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. **These endpoints exist only behind switched-off flags and are not on the production API yet** (weight units, discounts, tips, pop-ups).

Nothing was removed and no method, parameter, or type was renamed: every export, every client method and every request type of 2.3.0 is still there. Upgrading from 2.3.0 needs no runtime changes. Type checking can flag the "Type corrections" below, and hand-built objects of response types that gained required fields (see "Added").

### Added

- Weight units and pack contents (51EAT-303, 51EAT-397): `Unit` gains `lb`, `oz`, `kg` and `g`; `VariantResource` gains `pack_quantity`, `pack_unit`, `pack_is_estimate` and `pack_label`; `CatalogFormOptionsResource` gains `pack_contents`, `allergens` and `certifications`.
- Food details and SEO: `ProductResource` gains `ingredients`, `seo_title` and `seo_description`; `CatalogProduct` gains `ingredients`, `allergens` and `certifications`. `OrderItemResource.quantity` can be a decimal for a weighed line.
- Discounts (51EAT-398, 51EAT-400): `business.commerce.discounts` (`list`, `create`, `getFormOptions`, `get`, `update`, `archive`) and the `BusinessDiscount`, `BusinessDiscountFormOptions`, `DiscountScope` and `DiscountType` types. `Cart` gains `discount_code` and `accepts_discount_code`; `CartQuote`, `BusinessCommerceOrder` and `BuyerOrder` gain `discount_cents` and `discount`; `OrderItemResource` gains `subtotal_cents` and `discount_cents`; `CatalogFormOptionsResource` and `BusinessSelling` gain `discounts`; `CartQuote` gains `discount_code_error`.
- Tips (51EAT-399): `business.commerce.selling.updateTips` (`accepts_tips`). `Cart` and `CartQuote` gain `tip`; `CartQuote`, `BusinessCommerceOrder`, `BuyerOrder`, `OrderResource` and `BusinessCommerceRefund` gain `tip_cents`; `BusinessCommerceOrder` gains `tip_refunded_cents`; `BusinessSelling` gains `tips`.
- Pop-ups (51EAT-301, 51EAT-390): `business.commerce.popUps` with `list`, `create`, `get`, `update`, `delete`, `cancel`, `getUsualHours`, `listSeries`, `createSeries` (returns the saved series, `BusinessPopUpSeriesSaved`), `getSeries`, `updateSeries`, `endSeries`, `setSeriesPreorders`, `setPreorders`, `getProducts`, `setProducts`, `listOrders`, `refundOrders`, `listMoveSlots`, `moveOrder` and `getPackingList`, plus the `BusinessPopUp*`, `PopUpTiming` and `SellingBlocker` types. `BusinessTemporaryLocation`, `CustomerTemporaryLocation` and `ExploreTemporaryLocation` gain `recurring`; `CatalogLocation` gains `pop_up`; `BusinessCommerceOrder` gains `restock_location_id`.
- Doc-comment updates.

New required response fields (`recurring`, `pop_up`, `tip_cents`, `discount_cents`, `discount`, `tip`, `tips`, `discounts`, `restock_location_id`, `tip_refunded_cents`, `subtotal_cents`, `discount_code`, `accepts_discount_code`, `discount_code_error`, `pack_*`, `ingredients`, `seo_title`, `seo_description`, `allergens`, `certifications`, `pack_contents`) are required in the response types, so code that builds these objects by hand, such as test fixtures typed `Cart`, `CartQuote`, `OrderResource`, `VariantResource` or `BusinessTemporaryLocation`, needs them too.

### Type corrections

These change what TypeScript sees; the JSON the API returns for existing fields does not change.

- Temporary-location `hours`: `openTime` and `closeTime` are now `string | null` (they were `string`) on `BusinessTemporaryLocation`, `CustomerTemporaryLocation` and `ExploreTemporaryLocation`, and so on every type and method that returns them (profile, explore, editorials, favorites, RSVPs, `business.businesses`, `business.profile`, `business.temporaryLocations`, `customer.businesses`). The API already sent `null` for a closed day, as the business app saves it; the old type said `string`. Code that reads them as strings needs a null check.
- `business.commerce.orders.refund`: `RefundOrderLinesRequest.lines` is now optional (it was required), because a refund can give back only the tip (`include_tip`, new). Code that reads `lines` off the request type, such as one derived with `Omit<RefundOrderLinesRequest, ...>`, needs to handle `undefined`; code that sends it is unchanged.
- `Cart.Location.Kind` and `CatalogLocation.Kind` gain `"pop_up"`, and `Unit` gains `lb`, `oz`, `kg` and `g`. An exhaustive `switch` or a `Record<Kind, ...>` over them needs the new cases. The API hides pop-ups from app builds below `feature_builds.pop_up_preorders`, so older builds never receive a `pop_up` location.

### Other

- `.fernignore` now also lists `tests/wire/publicLists.test.ts`, so a regeneration no longer overwrites the no-token wire test.
- `.github/workflows/ci.yml`: a push to `next` publishes with `npm publish --provenance --tag next` and creates the GitHub Release as a pre-release; a push to `main` behaves as before (`latest`, a normal release).

## 2.3.0

Generated from 51Eat/web `staging` at fcba59e0 (includes web #601 and #604), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. Nothing was removed and no method, parameter, or type was renamed. Upgrading from 2.2.0 needs no runtime changes. Type checking can flag the "Type corrections" below, and hand-built objects of response types that gained required fields (see "Added").

### Added

- `ProductSearchResult.price_range` (`{ min_cents, max_cents, currency } | null`) on `customer.search` results: the public price across the product's priced variants, in cents; `null` when none is priced. `base_price` is still there; it is always `null` now and is marked deprecated, so read `price_range` instead (51EAT-451). It is required in the response type, so a hand-built `ProductSearchResult` fixture needs it too.
- `publicLists.get` needs no token (51EAT-425). It no longer reads the client's auth, so a guest can open a shared list from a client created without `token`, and it sends no `Authorization` header. Other endpoints still require a token.
- `businessCommerceSelling` client, with `getBusinessCommerceAnnouncedSellerTerms` and `acceptBusinessCommerceAnnouncedSellerTerms`, for announced seller terms (`business/commerce/seller-terms/announcements/{announcement}`), plus the `BusinessAnnouncedSellerTerms` type.
- `BusinessSelling.upcoming_seller_terms` gains `id`, `version` and `accepted_at`. They are required in the response type, so code that builds this object by hand, such as a test fixture typed `BusinessSelling.UpcomingSellerTerms`, needs them too.
- Optional `Idempotency-Key` header on `customer.events.ticketing.holdTickets`, `createPaymentIntent` and `confirmOrder`. Paid tickets can't be held or bought while selling is paused or ticket checkout is switched off (422, `code: selling_paused`).
- `seller_tax_fee_cents` and `seller_tax_fee_returned_cents` on `BusinessEventOrderDetail`, and the sales tax service fee in the event sales summary.
- Doc-comment updates (deleting a product category keeps its subcategories' products).

### Type corrections

These three fields on `BusinessEventOrderDetail` (`business.events.orders.get`) now describe what the API already returned. The runtime response is unchanged; only the TypeScript types differ. Code that read them under the old types may need a type fix.

- `transaction`: `Transaction | undefined` is now `Transaction | null | undefined`.
- `created_at` and `updated_at`: `string` is now `string | null`.
- `tickets`: `string` is now an array of `{ id, ticket_number, status, used_at, ticket_type }`.

### Other

- `.fernignore` now lists `CHANGELOG.md`.
- A wire test checks that `publicLists.get` works on a client with no token and sends no `Authorization` header, and that an authenticated endpoint still refuses to send without one.
