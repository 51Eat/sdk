# Changelog

## 2.9.3

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.9.2. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.9.3` or `@51eat/sdk@next`.

Everything in 2.9.2, plus two fields on the business order history. Generated from an integration of 51Eat/web (`sdk-integration-2.9.3` at 4c7d9b69: `sdk-integration-2.9.2` 7f6084d0 with `tickets-r3` 12519ee7 cherry-picked). **These endpoints exist only behind switched-off flags and are not on the production API yet.**

Additions only: nothing of 2.9.2 was removed, renamed or changed. Type checking can flag hand-built `BusinessCommerceOrder` objects, whose `events` rows gained required fields.

### Added

- `BusinessCommerceOrder.events[].checked_in` (required boolean): true on the `picked_up` that closes a ticket order once its guests are in, a door check-in rather than a pickup; false on every other row.
- `BusinessCommerceOrder.events[].ticket_number` (required `string | null`): the ticket scanned, on a `checked_in` row; null on every other row.

## 2.9.2

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.9.1. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.9.2` or `@51eat/sdk@next`.

Everything in 2.9.1, plus the organizer's cancel-confirmation text. Generated from an integration of 51Eat/web (`sdk-integration-2.9.2` at 7f6084d0: `sdk-integration-2.9.1` eef395f0 with `tickets-t10b` 4a9d0c14). **These endpoints exist only behind switched-off flags and are not on the production API yet.**

Additions only: nothing of 2.9.1 was removed, renamed or changed. Type checking can flag hand-built `BusinessEvent` objects, which gained a required field.

### Added

- `BusinessEvent.cancel_confirmation` (required string): the text for the "Cancel this event?" confirmation, the same the web dashboard shows. It says what buyers get back and that the refunds come out of the business's Stripe balance, and, only when buyers pay 51Eat's booking fee, that the fee is refunded too and that 51Eat gives it back to the business. Show it as is.

## 2.9.1

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.9.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.9.1` or `@51eat/sdk@next`.

Everything in 2.9.0, plus what the business app's event screens were guessing. Generated from an integration of 51Eat/web (`sdk-integration-2.9.1` at eef395f0: `sdk-integration-2.9.0` 764ef868 with `tickets-t10b` 91320a08). **These endpoints exist only behind switched-off flags and are not on the production API yet.**

Additions only: nothing of 2.9.0 was removed, renamed or changed. Type checking can flag hand-built `BusinessEvent` objects, which gained a required field.

### Added

- `BusinessEvent.can_cancel` (required boolean): whether the signed-in user can cancel the event now. It is false once the event is cancelled (`cancelled_at` was already there) and when the cancel policy refuses (ticket sales paid before the business changed owner on 51Eat). Cancelling is still refused with a 422 once a ticket was checked in.
- `"tickets"` in the `channels` of `StoreDiscountRequest` and `UpdateDiscountRequest` (`business.commerce.discounts.create` and `update`). The API already accepted it for a business with ticket discounts (and `BusinessDiscount.channels` already returned it), but the request types listed `online` and `in_person` only, so an app had to cast. `StoreDiscountRequest.Channels.Tickets` and `UpdateDiscountRequest.Channels.Tickets` are new constants.
- `business.events.togglePublished` documents its new refusal (below).

### Behaviour change

- Publishing a cancelled event is refused with a 422 (`errors.event`: "This event is cancelled, so it can't be published."), on the toggle, on `business.events.update` with `is_published: true`, and on the web dashboard alike. A cancelled event stays published when it is cancelled so buyers read that it was cancelled; unpublishing it still works, and asking to publish one that is still published changes nothing.

## 2.9.0

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.8.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.9.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Everything in 2.8.0, plus the cancelled-event wording the web pages already show, so the apps no longer copy the strings or choose between them from the ticket tiers' `fee_cents`. Generated from an integration of 51Eat/web (`sdk-integration-2.9.0` at 764ef868: `sdk-integration-2.8.0` 8653d460 with `tickets-t10b` ae53f136). **These endpoints exist only behind switched-off flags and are not on the production API yet.**

Additions only: no type, field, method, parameter or export of 2.8.0 was removed, renamed or changed. Type checking can flag hand-built `BusinessEvent` and cancel-response objects, which gained required fields.

### Added

- `BusinessEvent.refunded_in_full`: what cancelling gives buyers back, finishing "We're refunding the orders ...": `"in full, booking fee included"` when this business's buyers pay 51Eat's booking fee, otherwise `"in full"`. Show it as is.
- `BusinessEvent.buyers_pay_fee`: whether this business's buyers pay 51Eat's booking fee (`false` when the business pays it).
- `message` on the `business.events.cancel` response, next to `orders_refunding`: the sentence to show the organizer, the same as the dashboard's, e.g. `"Event cancelled. We're refunding 2 orders in full, booking fee included."`, `"Event cancelled. We're refunding 1 order in full."` or `"Event cancelled. No tickets had been sold."`. Required in the response type.
- `CustomerEventDetail.cancelled_refund` (optional): what buyers of a cancelled event get back, e.g. `"everything they paid, including the booking fee"` or `"everything they paid"`. Present only when the event is cancelled.

## 2.8.0

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.7.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.8.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Everything in 2.7.0, plus the fields the ticket screens need. Generated from an integration of 51Eat/web (`sdk-integration-2.8.0` at 8653d460: `sdk-integration-2.7.0` f75a9822 with `tickets-t10b` 6172eb81, whose docblock fix is now on the branch as 453aedb6). **These endpoints exist only behind switched-off flags and are not on the production API yet.**

Additions only: no type, field, method, parameter or export of 2.7.0 was removed, renamed or changed. Type checking can flag hand-built objects of the response types below, which gained required fields.

### Added

- `fee_cents` on `CustomerEventTicketType` and on `BusinessEventTicketType`: the booking fee in one ticket's all-in price, in cents; 0 when the business pays it.
- `Cart.server_time`: the server's clock on a tickets cart, to compare with `hold_expires_at` instead of the device's clock; `null` on any other cart.
- `CartQuote.saved_cents` (what a discount saves on a tickets cart before tax, including what it took off the booking fee) and `CartQuote.cancellation_note` (the line under Pay on a tickets cart about what comes back if the event is cancelled; `null` otherwise).
- `BuyerOrder.ticket_refunds.refunded_in_full` and `change_refund_note`: the server's wording for a refund and for a booking fee coming back after a change.
- `BusinessCommerceOrder.tax_row` (the sales tax as one labelled row), and `refunded_in_full` and `moved_refund_note` on the business order's `ticket_refund`, on both `BusinessCommerceOrder` and `BusinessEventOrderDetail`. The API already sent the two `ticket_refund` fields; they were missing from the spec, so they were untyped.
- Wording changes in doc comments: the tax row says "Sales tax on the tickets" when no booking fee was charged.

Already in 2.7.0, now with a signed link that works signed out: `BuyerOrder.tickets[].wallet_url.apple`. No type change.

### Notes

- The new `ticket_hold_refused` analytics reasons are not part of the API, so nothing changes in the SDK for them.
- A hold's refusals (`too_many_held_tickets`, `free_ticket_limit`, `checkout_off`) were already in 2.7.0.

## 2.7.0

Published to npm under the `next` dist-tag, not `latest`, like 2.4.0 to 2.6.0. `latest` stays the production line (2.3.0 and any 2.3.x patches); install this with `@51eat/sdk@2.7.0` or `@51eat/sdk@next`. `latest` moves forward only when these features merge into web after the relaunch.

Everything in 2.6.0, plus event tickets on the commerce core. Generated from an integration of 51Eat/web (`sdk-integration-2.7.0` at f75a9822: `sdk-integration-2.6.0` c3076892 with `tickets-t8` 0848f1fc, `tickets-t10a` 3989fb2c and `tickets-t7` cf94dea4, all on `tickets-t9`), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. **These endpoints exist only behind switched-off flags and are not on the production API yet** (weight units, discounts, tips, pop-ups, subscriptions, bundles, event tickets on the commerce core).

No method, parameter, request type or response field of 2.6.0 was removed or renamed. One exported type, `DiscountScope`, is gone: it was unused (the `applies_to` fields use their own inline enums, `BusinessDiscount.AppliesTo` and so on) and only existed in the 2.4.0 to 2.6.0 prereleases. Type checking can also flag the "Type corrections" below, and hand-built objects of response types that gained required fields (see "Added").

### Added

- Ticket carts and checkout (51EAT-437 to 51EAT-446). A `tickets` cart (`channel: "tickets"` with `event_id`) holds seats for a tier and pays through the same cart, quote and `Pay` endpoints as products:
  - `ticket_type_id` (instead of `variant_id`) on `commerce.carts.lines.add`; adding or changing a ticket line sets that tier's quantity and holds the seats for 10 minutes. `Cart.event` and `Cart.hold_expires_at`.
  - Guest purchase (51EAT-443): `captcha_token` on lines (add and change), `CartQuote.clickwrap` on every quote (the terms the buyer agrees to at the pay button) and `terms_version` on `commerce.checkout.pay`. New refusals: `captcha_required` (428), `too_many_held_tickets` (429), `free_ticket_limit` (422) and `tickets_not_on_checkout` (422, while the business's tickets are still on the older checkout).
  - Prices shown all-in: `CartQuote.all_in_prices` and `CartQuote.tax_row`, and on `BuyerOrder`: `all_in_prices`, `tax_row`, `event`, `tickets` and `ticket_refunds`.
- Business API: `business.events.orders.refund` (refund tickets by ticket), `business.events.orders.previewRefund` and `business.events.cancel` (cancel an event and refund its orders), with `RefundOrderTicketsRequest` and a new `BadGatewayError` (502, a refund Stripe did not confirm). `BusinessCommerceOrder` gains `event`, `tickets` and `ticket_refund`; `BusinessCommerceOrderSummary` gains `event`; `BusinessEventOrder` gains `commerce_order`; `BusinessEventOrderDetail` gains `commerce_order`, `discount_amount`, `tip_amount` and `ticket_refund`; `BusinessEventCheckInTicket` gains `event_cancelled`; `TicketOrder` gains `discount_amount`.
- Event discount codes (51EAT-444): `BusinessDiscount.applies_to` can be `events` or `ticket_types`, with `event_ids` and `ticket_type_ids`, and a discount's channels can include `tickets`; `BusinessDiscountFormOptions` gains `tickets` and `events`.
- `CustomerUser.terms.upcoming` (buyer ToS section 13): when new terms take effect (`effective_at`) and where to read them, or `null`. It is on every login response that embeds the customer.
- New refund reasons for tickets on `business.commerce.orders.refund`: `organizer_refund`, `did_not_attend` and `event_changed`.

These are required in the response types, so code that builds `Cart`, `CartQuote`, `BuyerOrder`, `BusinessCommerceOrder`, `BusinessCommerceOrderSummary`, `BusinessEventOrder`, `BusinessEventOrderDetail`, `BusinessEventCheckInTicket`, `BusinessDiscountFormOptions`, `TicketOrder` or `CustomerUser` objects by hand, such as test fixtures, needs the new fields too.

### Type corrections

These change what TypeScript sees; the JSON the API returns for existing fields does not change.

- `Cart.Channel`, `BusinessCommerceOrder.Channel`, `BusinessCommerceOrderSummary.Channel`, `BuyerOrder.Channel` and `OpenCartRequest.Channel` gain `"tickets"`. An exhaustive `switch` or a `Record<Channel, ...>` over them needs the new case. The apps' local channel types are one example. Orders on the `tickets` channel only exist while a business has tickets on the commerce core.
- `BusinessDiscount.AppliesTo` (and the same enum on `StoreDiscountRequest` and `UpdateDiscountRequest`) gains `"events"` and `"ticket_types"`; `RefundOrderLinesRequest.Reason` gains the three ticket reasons above.
- `BusinessEventAttendee.order_id` is now `string | null` (it was `string`): a ticket bought on the commerce core has no old-path order. Read it with a null check.
- `business.events.orders.get`: `BusinessEventOrderDetail.tickets` is now a union of the old shape and the commerce shape, whose `ticket_type` is `{ id, name }` without `price`. Narrow it before reading `price`.
- `commerce.carts.lines.add`: `CartLineRequest.variant_id` is now optional (and nullable), because a ticket line sends `ticket_type_id` instead; exactly one of the two is required. Code that sends `variant_id` is unchanged.
- `DiscountScope` is removed: an unused type that only existed in the 2.4.0 to 2.6.0 prereleases. Against `latest` (2.3.0), which never had it, the move to 2.7.0 is additions and the corrections above only.

### Other

- Nothing changes in `.github/workflows/ci.yml` or `.fernignore`.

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
