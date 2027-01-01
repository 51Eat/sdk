# Changelog

## 10.4.0

Generated from 51Eat/web PR #881 at [`8974feec`](https://github.com/51Eat/web/commit/8974feecb270b96512a41814227081141b041b94), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `40316bef`. The endpoints answer once #881 is deployed.

A minor version: nothing is removed or renamed. It adds advertiser setup in the consumer app and one-time website sign-in links for handing off to the web.

### Added

- `customer.me.advertiserSetup.get()`: whether advertiser setup is open to the person, the ad areas, and their advertiser account to prefill the form.
- `customer.me.advertiserSetup.setUp({ name, contact_name, email, phone, website, address, city, state, zipcode })`: creates or updates the person's advertiser account. Returns `next`, the website path where picking areas, the ad and payment carry on. An address outside every area answers 422 on `address`.
- `customer.auth.createWebSignInLink({ to })`: a one-time link that opens `to` (a path under `/advertiser`, `/business` or `/businesses`) on the website, signed in. It works once and expires after two minutes. Refused (403) for accounts with two-factor sign-in.

## 10.3.0

Generated from 51Eat/web `staging` at [`9f507df3`](https://github.com/51Eat/web/commit/9f507df3dfd44a13013da513ba8d8d184da209ba) (51Eat/web#863, #871 and #874), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `3e1fbe0a`.

A minor version: nothing is removed or renamed. It adds the questions a market asks vendors it put in a season itself, and explains failed and early dues payments.

### Added

- `business.markets.answerQuestions({ business, application, answers })`: answers a market's questions, all at once. It sends JSON, so it takes everything but photos. Send answers with photos as a multipart form to the same URL, with each file as `photos[<question id>][]` and answers as `answers[<question id>]`.
- `BusinessMarkets.questions_to_answer`: the applications with questions waiting, and `BusinessMarketApplicationDetail.questions_to_answer`: the questions themselves, with what the market already filled in.
- `MarketDues.failed_payments`: the last five bank payments and autopay charges that didn't go through, with the `reason` and, on the newest, the `next_step`.
- `MarketDues.moved_money`: why a charge that was paid is short again. Null when that hasn't happened.
- `late_warning` on `BusinessMarketApplicationDetail.recent_attendance`: a late arrival that was a warning instead of a fine.

### Changed

- `business.markets.discover` lists a market once for each season taking applications, so its `id` can repeat. Key a row on the market's `id` and the season's `id`.
- Applying with a `pre_approved` invitation now needs the form's required questions answered. `what_you_sell` is still optional.

## 10.2.0

Generated from 51Eat/web [`811bfbf2`](https://github.com/51Eat/web/commit/811bfbf2361294a1aee5452480b4538b843c14b3) (51EAT-513: `staging` at `dae73cb8`, with 51Eat/web#838, #844 and #845, plus the generator setting that sends applications as JSON), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `857740b0`.

A minor version: nothing is removed or changed. It adds farmers markets, dues and documents for vendors. All of it acts for the client's `businessId`.

### Added

- `business.documents.list`, `upload`, `replace` and `file`: the documents a business gives markets. `file` returns a link that expires at `expires_at`.
- `business.markets.list`: the business's invitations, applications, market days for the next 14 days, sales reports, and the rules and documents still needed. `discover` finds markets nearby, and `declineInvitation` turns an invitation down.
- `business.markets.getApplicationForm`, `apply`, `getApplication`, `withdrawApplication` and `getApplicationPhoto`. `apply` sends JSON, so it takes everything but photos. Send an application with photos as a multipart form to the same URL, with each file as `photos[<question id>][]`, lists as `requested_dates[]` and `add_on_ids[]`, and answers as `answers[<question id>]`.
- `business.markets.acceptRules`, `reportAbsence`, `withdrawAbsence`, `getStallMap` and `fileSalesReport`. Sales are in cents by payment type.
- `business.markets.dues.list` and `get`: what the business owes each market, what it can pay online, and its latest charges and payments.
- `business.markets.dues.startPayment` and `confirmPayment`, and `startAutopay`, `confirmAutopay` and `turnOffAutopay`. The start methods return the `client_secret` and `publishable_key` for Stripe's payment sheet. The confirm methods return an `outcome`, which can still be `processing` or `confirming`.
- `BusinessDocument`, `BusinessDocuments`, `BusinessMarkets`, `BusinessMarketApplication`, `BusinessMarketApplicationDetail`, `BusinessMarketApplicationForm`, `BusinessMarketDay`, `BusinessMarketDocumentRequirement`, `BusinessMarketDocumentsToProvide`, `BusinessMarketDocumentType`, `BusinessMarketDues`, `BusinessMarketInvitation`, `BusinessMarketSalesReport`, `BusinessMarketStallMap`, `BusinessNearbyMarket`, `BusinessNearbyMarkets` and `MarketDues`.

`market` is always a market's ID, not its slug. Send `Accept: application/json` in the client's `headers`, as the business app does, or a refused request comes back as a web page instead of an error.

## 10.1.0

Generated from 51Eat/web [`06948365`](https://github.com/51Eat/web/commit/069483656fb82aa0d7a5045cf9ee1c66327ac317) (51Eat/web#823, 51EAT-481, on `staging` at `c3f14f12`), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `9ca7ab38`.

A minor version: nothing is removed. It adds farmers markets for shoppers, and the fields 51Eat/web gained since 10.0.0.

### Added

- `customer.markets.list({ latitude, longitude })`: up to 20 upcoming markets (`MarketSummary[]`), each with its `next_day`, soonest first. Both coordinates are optional; with them, markets within about 50 miles come first.
- `customer.markets.get({ market })`: one market by slug (`MarketDetail`), with its `venue`, `payment_methods`, links, `seasons`, `upcoming_days`, `next_day`, `next_day_vendors` and `other_vendors`.
- `CustomerBusinessProfile.markets`: the markets to find the business at (`MarketSummary[]`), sent by `customer.businesses.profile` only.
- `MarketDay`, `MarketDayStatus`, `MarketDetail`, `MarketPaymentMethod`, `MarketSeason`, `MarketSummary`, `MarketVendor` and `MarketVenue`.
- `features.markets_public` on `CustomerUser` and `BusinessMe`. Without it, both markets methods throw `FiveOneEatError` with `statusCode` 404 and `markets` is empty. These are public endpoints, so the SDK doesn't attach `token` to them: send `Authorization` in the client's `headers`, as the consumer app does, or a signed-in person is treated as a guest.
- `Ad.advertiser_website` and `Ad.advertiser_checked_at`, both nullable.
- `CommunityComment.edited_by_admin`.

### Changed

- `BusinessEventAttendee.order_id` and `BusinessEventOrderDetail.ticket_refund` are never null, and `BusinessEventOrderDetail.tickets` has one shape, with `order_item_id`, `price_cents` and `refundable`. The older ticket checkout's orders are gone.
- Documentation: ticket orders and ads.

## 10.0.0

Generated from 51Eat/web `staging` at [`56f254bb`](https://github.com/51Eat/web/commit/56f254bb8d187764a7783ba61bb21fed5b9585c3) (51Eat/web#771, advertising phase 1, and #775 and #776), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `c0b2a184`.

A major version because 51Eat/web#771 retires the old ad endpoints and changes the shape of `Ad`.

### Upgrade from 9.x

| 9.x | 10.0.0 |
| --- | --- |
| `customer.ads.serve({ placement })` | `customerAds.listAds({ placement, count, latitude, longitude })` |
| `customer.ads.recordClick({ advertisement })` | `customerAds.recordAdClick({ token })` |

- `customer.ads.serve` and `customer.ads.recordClick` are deprecated. They call the retired endpoints, which answer 204 and record nothing, and resolve to a number. `customer.ServeAdsResponse` is gone.
- `Ad` is now `id`, `kind` (`paid` or `house`), `label`, `advertiser_name`, `advertiser_town`, `headline`, `body`, `image_url`, `link_url`, `storefront`, `click_url` and `token`. `alt_text`, `width` and `height` are gone, and `image_url` can be null.
- `business.claims.claimViaToken` and `requestClaim` no longer document a 403.

### Added

- `customerAds.listAds`, `customerAds.recordAdView` and `customerAds.recordAdClick`, with `AdPlacement` and `AdTokenRequest`. A view or click is reported with the served ad's `token`.

### Changed

- A business `bio` may be up to 5000 characters.
- Documentation: a refused account deletion answers 422 with `code` `account_deletion_refused`.

## 9.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`12be495d`](https://github.com/51Eat/web/commit/12be495d5bd5b71f19290889e6c265bb1979bd54) (51Eat/web#767, account types PR 2), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `2d394950`.

A major version because 51Eat/web#767 moves the two `places` methods from 8.0.0 under `auth`, and `business.businesses.create` now returns the business instead of a number. The additions are `business.businesses.completeSetup` and the 409 claim offer on `create`; the rest is documentation saying any signed-in account, with the consumer app's token too, can create a business and run its onboarding.

### Upgrade from 8.x

| 8.x | 9.0.0 |
| --- | --- |
| `customerMyAccount.listMyPlaces()` | `customer.auth.places()` |
| `businessAuth.listBusinessPlaces()` | `business.auth.places()` |

- The top-level `businessAuth` resource, its `@51eat/sdk/businessAuth` subpath export and `ListMyPlacesResponse` are gone. The new methods return `{ data: Places }`, as before (`customer.PlacesAuthResponse`, `business.PlacesAuthResponse`).
- `business.businesses.create` resolves to `{ data: BusinessProfile }` (`business.CreateBusinessesResponse`), the new business with its categories, cuisines and certifications, instead of the number `201`.

### Added

- `business.businesses.completeSetup({ business, ... })` (`POST /businesses/{business}/setup`): finishes onboarding with the web setup page's rules. Every field of `CompleteBusinessSetupRequest` is optional: `bio` (up to 2000 characters), `seasonal`, `operating_months`, the six social links, `cuisine_ids`, `certification_ids` and `slots`. Call it once, from the done screen, even with an empty body.
- `business.businesses.create` throws `ConflictError` (409) when the business matches unclaimed listings; its body has `message` and `existing_listings` (`ClaimableBusiness[]`) to offer with `business.claims.requestClaim`.

### Changed

- Documentation only: `business.auth.login`, `business.businesses.list`, the claim requests, hours, profile, logo, cuisines, certifications and categories methods, and `Places.businesses` say they work for every signed-in account.

## 8.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`5c5e123d`](https://github.com/51Eat/web/commit/5c5e123da0430b66eb93b014393d62ff9f77e1de) (51Eat/web#765, account types PR 1), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 `12f0f71a`.

A major version because the older ticket checkout is gone from the API (51Eat/web#761, 51EAT-449). The additions are the `places` methods; the rest is documentation.

### Upgrade from 7.x

- Removed, following 51Eat/web#761: `customer.events.ticketing` (`holdTickets`, `releaseHold`, `calculatePrice`, `createPaymentIntent`, `confirmOrder`), its request and response types and the `@51eat/sdk/customer/events/ticketing` subpath export. Buy tickets through the commerce cart (`commerce.carts`, `commerce.checkout`).
- Removed, following 51Eat/web#761: `ConflictErrorBody.status` and `ConflictErrorBody.payment_intent_id`. `message` is now the literal `"Business is already favorited."`.
- `tickets_not_on_checkout` is no longer sent.

### Added

- `customerMyAccount.listMyPlaces()` (`GET /customer/places`): the businesses, market organizations and advertiser account the signed-in person can switch to, and where they land.
- `businessAuth.listBusinessPlaces()` (`GET /business/places`): the same list for the business app.
- The `Places` type.

## 7.1.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`0194caf7`](https://github.com/51Eat/web/commit/0194caf710833f5e54217d9c584aa6f30b445410) (51Eat/web#756, 51EAT-382), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 `4f6e5b43`...).

Additive: no method, parameter or type was removed or narrowed. Both new fields are optional in `ProductResource` and sent only by the owner's products list (`business.commerce.products.list`), so a product from any other call has neither.

### Added

- `ProductResource.first_image`: the product's first photo as an `ImageResource`, or `null` when it has none.
- `ProductResource.price_range`: `{ min, max }` in dollars across the product's unarchived options that have a price, or `null` when none has one. `min` equals `max` when every option costs the same.

### Changed

- Docs only: the text of `business.auth.deleteAccount` and `customer.auth.deleteAccount` now says an account that is the only owner of a market organization is kept. No request or response changed.

## 7.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`8cbfaeb0`](https://github.com/51Eat/web/commit/8cbfaeb0286f75c848d6cd00a160552ce0a63ef6) (51Eat/web#734 names the Team endpoints), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 `270b6761`...). Everything 6.3.0 added is kept.

A major version only because the Team methods from 6.2.0 moved under `business`, like every other business endpoint. Nothing else was removed or narrowed, and no request or response changed.

### Upgrade from 6.x

The top-level `businessTeam` resource is gone. Call `business.team` instead, with the same requests and responses:

| 6.x | 7.0.0 |
| --- | --- |
| `businessTeam.getBusinessTeam` | `business.team.get` |
| `businessTeam.inviteTeamMember` | `business.team.invite` |
| `businessTeam.resendTeamInvitation` | `business.team.resendInvitation` |
| `businessTeam.revokeTeamInvitation` | `business.team.revokeInvitation` |
| `businessTeam.updateTeamMember` | `business.team.updateMember` |
| `businessTeam.removeTeamMember` | `business.team.removeMember` |

The request types moved with them under `FiveOneEat.business`: `GetTeamRequest`, `InviteTeamMemberRequest`, `ResendInvitationTeamRequest`, `RevokeInvitationTeamRequest`, `UpdateTeamMemberRequest` and `RemoveMemberTeamRequest`. The `@51eat/sdk/businessTeam` subpath export is gone. `Team`, `TeamMember`, `TeamInvitation` and `BusinessRole` are unchanged.

### Changed

- Documentation only: `business.auth.deleteAccount`, `customer.auth.deleteAccount` and `business.businesses.delete` describe the current deletion rules (51Eat/web#736).

## 6.3.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`640bb80c`](https://github.com/51Eat/web/commit/640bb80c9b1aff11cd37e337b49a40429bc37234) (51Eat/web#735), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches a fresh export (sha256 `017d08ee`...). `fern/overrides.yml` is that commit's without 51Eat/web#734, which renames the Team methods from `businessTeam` to `business.team`: removing the 6.2.0 names breaks callers, so it waits for a major version.

Additive: no method, parameter or type was removed or narrowed. The new field is required in its type, so a `BusinessProfile` built by hand, such as a test fixture, needs `review` (`{ status: "approved", submitted_at: null, rejected_reason: null }` will do). Everything below is on web staging only until the web production release; until then production sends no `review`, so treat a missing one as approved.

### Added

- `business.businesses.submitForReview({ business })` (`POST /businesses/{business}/review-submission`, 51EAT-474): submits a business its owner created for 51Eat's review, or submits it again after a rejection. Answers the business's `BusinessProfile`, with its new `review`. Submitting while it's already under review changes nothing. An approved or claimed business, or one with no owner, answers 422 (`UnprocessableEntityError`).
- `BusinessProfile.review` (`business.profile.get`): where 51Eat's review stands, as `status` (`draft`, `in_review`, `rejected` or `approved`), `submitted_at` and `rejected_reason`. A business an owner creates starts as a private `draft`. Claimed listings and older businesses are `approved`. Type `BusinessProfile.Review`.

### Changed

- Until a business is approved, Stripe Connect onboarding (`business.stripeConnect`) answers 403 with a message saying 51Eat hasn't approved the business yet, and asking to sell (`business.commerce.selling`) answers 422 on `selling_approval`. Their doc comments say so.

## 6.2.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`4f31133d`](https://github.com/51Eat/web/commit/4f31133da992e3f2e9fc824d0b0cfcf3bdd95632) (51Eat/web#732), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches a fresh export (sha256 `8cb76c32`...).

Additive: no method, parameter or type was removed or narrowed. Three response fields are new and required in their types, so a `BusinessSummary` or `BusinessProfile` built by hand, such as a test fixture, needs `role` (null will do) and `abilities` (`[]` will do), and a hand-built `BusinessMessage` needs `from_business`. Everything below is on web staging only until the web production release.

### Added

- `business.auth.deleteAccount({ password })` (`POST /business/me/delete`): permanently deletes the signed-in account, cancels its billing and revokes every token, for the business app's in-app account deletion (App Store guideline 5.1.1(v)). A wrong password, or an account that owns a business, answers 422 (`UnprocessableEntityError`) with the reason on `errors.password`; the owner's message says to contact support to transfer or close the business first.
- `businessTeam`: `getBusinessTeam`, `inviteTeamMember`, `resendTeamInvitation`, `revokeTeamInvitation`, `updateTeamMember` and `removeTeamMember` for a business's team (51Eat/web#730), with types `Team`, `TeamMember`, `TeamInvitation` and `BusinessRole`.
- `BusinessSummary.role` and `.abilities`, and the same on `BusinessProfile`: the signed-in user's role on that business (`owner`, `manager` or `staff`) and what it lets them do. `BusinessMe.businesses` now lists teams the user is on as well as the businesses they own.
- `BusinessMessage.from_business`: whether a message came from the business's side, whoever on the team sent it.
- `customer.me.favoritesFeed` (51Eat/web#729): what the user's favorited businesses posted in the last 30 days, as `FavoritesFeedItem`s.

## 6.1.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`bfa43857`](https://github.com/51Eat/web/commit/bfa438572bc4034f6afbf03e9448ff94d25aaa6d) (51Eat/web#725), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 `578e494f`...).

Additive: no method, parameter or type was removed or narrowed. The new field is required in the type, so a `BusinessCommerceLocation` built by hand, such as a test fixture, needs `schedule` (null will do).

### Added

- `BusinessCommerceLocation.schedule` (`business.commerce.locations.list`): whether each store or stand is open now by its own hours, as its public page says, in New York time, apart from `is_active`, the owner's on/off switch. Null for an archived location. `state` is `open`, `closed` or `unknown` (a stand without Always open has no hours); `reason`, `closes_at`, `next_open_at` and `today` read as the profile's `ProfileLocation.schedule` does. Type `BusinessCommerceLocation.Schedule`. On web staging only until the web production release; until then production sends no `schedule`, so treat a missing one as unknown.

## 6.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`e7aaac4d`](https://github.com/51Eat/web/commit/e7aaac4d9eda8db4e024f99800ffd134af4306ec) (51Eat/web#723), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 `b8ed990c`...).

**Needs a web production release.** The business API's new addresses exist on web `staging` only. Against production today, every business method below answers 404, and on staging every 5.x business method answers 404. Point a business app on 6.0.0 at staging until the web release that ships 51Eat/web#723. The consumer API (`customer.*`, `commerce.*`, `customerCommunities`, `customerMyAccount`, `publicLists`) keeps its addresses and works on both, so a consumer app may move to 6.0.0 now.

### Upgrade from 5.x

Start here. Each item says what broke and what to do instead.

**The client acts for one business.** The business API names the business in the URL: `/api/v1/business/X` moved to `/api/v1/businesses/{business}/X`, and listing and creating businesses are `GET` and `POST /api/v1/businesses`. The SDK fills `{business}` from a new client option:

```ts
// Account calls: me, login, claims, push tokens, the business list.
const account = new FiveOneEatClient({ token, businessId: NO_BUSINESS });
const { data: me } = await account.business.auth.me();

// One client per business the user acts for. active_business is where the app opens.
const businessId = me.active_business?.id ?? me.businesses?.[0]?.id;
if (businessId == null) throw new Error("No business yet");
const shop = new FiveOneEatClient({ token, businessId });
await shop.business.menus.list({ business: businessId });
```

- `businessId` is **required** by the `FiveOneEatClient` constructor (`FiveOneEatClient.Options`), and `new FiveOneEatClient()` with no options no longer compiles. Every business method uses it. A client that makes only account or consumer calls still has to pass a value; use a named constant that says it's unused. A business method on such a client calls `/businesses/<that value>/...` and fails with a 404 or 403.
- To act for another business, build a client with its `businessId`. One client per business keeps a request from reaching the wrong business.
- **Every business method's request has a required `business` field that the SDK ignores.** The URL always uses the client's `businessId`. Pass the client's `businessId`. Passing a different ID does **not** act for that business: a create goes to the client's business, and a record of the other business answers 404. The pinned generator leaves the field in, so a later SDK may remove it. That is why a method with no parameters in 5.x, such as `business.menus.list()`, `business.profile.get()` or `business.stripeConnect.status()`, now takes `{ business }`.
- `business.businesses.list` and `.create` moved to `/api/v1/businesses` and take no business. `business.businesses.get`, `.update` and `.delete` act for the client's business.
- All 209 moved methods keep their names; only the address changed. That covers `business.businesses.*`, `.bulletins.*`, `.commerce.*`, `.events.*`, `.gallery.*`, `.hours.*`, `.menus.*`, `.messaging.conversations.*` and `.messages.*`, `.productOrders.*`, `.profile.*`, `.shipping.account.*`, `.stands.*`, `.stripeConnect.*` and `.temporaryLocations.*`, plus `businessCommerceSelling.getBusinessCommerceAnnouncedSellerTerms` and `.acceptBusinessCommerceAnnouncedSellerTerms`.
- Account calls stay under `/api/v1/business` and take no business: `business.auth.*` (`register`, `login`, `forgotPassword`, `resetPassword`, `me`, `logout`, `logoutAll`), `business.auth.tokens.*`, `business.claims.*`, `business.pushNotifications.*`, `business.messaging.channelAuth`, and the taxonomy lists `business.allergens`, `.categories`, `.certifications` and `.cuisines`.

**`business.auth.switchBusiness` is removed**, with `SwitchBusinessAuthRequest` and `SwitchBusinessAuthResponse`. Use a client for that business instead. The server remembers the business a user last acted for and returns it as `me().data.active_business`.

**Errors for the wrong business.** A business the user doesn't own throws `FiveOneEat.ForbiddenError` (403). A record of another business named in the URL, such as another business's product, throws `FiveOneEat.NotFoundError` (404), even when the user owns both.

**`BusinessMe` (`business.auth.me`).**
- `active_business` is the business the user last worked in, where an app opens. It no longer decides which business a request acts for.
- `features` is now `{ markets: boolean; communities: boolean }`. `features.wholesale` and `features.subscriptions` are gone from it.
- Read wholesale and subscriptions per business: `BusinessSummary.features` (`{ wholesale: boolean; subscriptions: boolean }`, type `BusinessSummary.Features`) on `active_business` and on each of `businesses[]`. It's a new required field, so a `BusinessSummary` built by hand, such as a test fixture, needs it.

### Changed docs only

- `CartQuote`: the subscription management links' descriptions say the page names no business and opens as the buyer's last used business. No type change.

## 5.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at [`c7458a78`](https://github.com/51Eat/web/commit/c7458a789a295cc926a79befec321652ee82e21e) (after 51Eat/web#718), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 `d2c22b90`...).

This is a major version because of the type-level breaks below. Web's `api.json` had fallen behind its own code, so 4.1.0 never typed several shapes production already sends. **No response changes at runtime for the breaks**: an app on 4.x already receives these shapes, so the breaks are only where the old types disagreed with production. No method, parameter, request type or package export of 4.1.0 was removed or renamed. A Scramble update had dropped the editorial body's Bard node unions and a few nullable address and tax code types from `api.json`; 51Eat/web#718 restored them before this generation, so those types read as they did in 4.1.0.

### Upgrade from 4.x

Start here. Each item names the type, what to read instead, and the methods that return it.

**Product orders (business app).** `OrderResource` follows the order rebuild that production already runs (51EAT-331):

| 4.x field | Read instead |
| --- | --- |
| `status` | `state` (`"pending" \| "open" \| "completed" \| "cancelled" \| "no_show"`) for where the order is, and `payment_status` (`"awaiting" \| "not_required" \| "paid" \| "failed" \| "partially_refunded" \| "refunded" \| "disputed"`) for its money |
| `pickup_date` and `pickup_time` | `pickup_at` (`string \| null`, ISO 8601 UTC): the pickup slot's start |
| `fulfilled_at` | `completed_at` (`string \| null`): when everything was handed over |
| `refunded_at` | `payment_status` is `"refunded"` or `"partially_refunded"`; the time is on `transaction.refunded_at` |

- The list filter `status` on `business.productOrders.list` is gone. Filter by `payment_status` instead (`ListProductOrdersRequest.payment_status`).
- `shipments` is an array of shipment objects (`id`, `status`, `tracking_number`, `tracking_url`, `label_url`, `carrier`, `service`, `shipped_at`, `items`), no longer `string | string[]`.
- `created_at`, `updated_at`, `fulfillment_method`, `notes`, `transaction.payment_completed_at` and `transaction.refunded_at` can be `null`.
- Methods: `business.productOrders.list`, `.get`, `.fulfill`, `.markPickedUp`, `.addTracking`, `.purchaseLabel` and `.refund`.

**Tickets.**
- `BusinessEventTicketType.remaining_quantity` is a `number` (was `string`). Methods: `business.events.ticketTypes.list`, `.get`, `.create` and `.update`.
- `BusinessEventOrderDetail.tickets[].price` is `number | null` in dollars (was `string`), and `tickets[].status` is `"valid" | "used" | "cancelled" | "refunded"`. Methods: `business.events.orders.get`.

**New nullables.** Each of these was typed non-null and can be `null`. Check for `null` before using it:
- `Image.url` and `Image.srcset`, wherever an `Image` appears, and `CatalogProduct.images[].url` and `.srcset` (`customer.catalog.listProducts`, `.getProduct`).
- `BusinessEvent.image` (`business.events.*`) and `CustomerEvent.user_rsvp_status` (`customer.businesses.events.list`).
- `BusinessBulletin.image` (`business.bulletins.*`), and the comment author `user` on `BusinessBulletinComment` (`business.bulletins.comments.create`) and `CustomerComment` (`customer.businesses.bulletins.comments.create`), which is null once the author's account is deleted.
- `BusinessMenuItem.image.url` (`business.menus.items.*`).
- `ExploreTemporaryLocation.business.logo` (`customer.explore.businesses`).
- The `OrderResource` fields listed above.

**New enums.** These were `string` and are now unions of literals. Reading them is unaffected. An assignment from a plain `string`, or a value built by hand such as a test fixture, needs a listed literal:
- `BusinessCommerceRefund.status` and `.reason_code` (`business.commerce.orders.refund`, `business.events.orders.refund`).
- `BusinessCommerceOrder.events[].type` and `.source`, and `.payments[].status` (`business.commerce.orders.*`), and `BuyerOrder.payments[].status` (`commerce.orders.*`, `customer.productOrders.*`).
- `PayResult.order.state` and `.payment_status` (`commerce.checkout.pay`, `.settlePayment`, `commerce.subscriptionDeliveries.pay`).
- `SubscriptionCycle.status` (`customer.subscriptions.skipDelivery`) and `SubscriptionDelivery.status` (`commerce.subscriptionDeliveries.get`).
- Units: `BusinessCommerceStockLevel.unit` (`business.commerce.stock.*`), `VariantResource.unit` (`business.commerce.variants.*`), and `unit.key`, `.singular` and `.plural` on `Cart.lines[]` (`commerce.carts.*`) and `CatalogProduct.variants[]` (`customer.catalog.*`). The `singular` and `plural` unions are wider than the values the server sends.
- `CatalogProduct.variants[].price.source` (`"base" | "subscription" | null`).

**New required fields on response types.** A value built by hand, such as a test fixture, needs them: `CustomerUser.username` (`string | null`) and `CustomerUser.features.communities` (`boolean`), so also on `CustomerLoginResponse` and `customer.auth.me`.

**Requests that got looser.** Callers are unaffected. `UpdateCartRequest.buyer`'s `email`, `name` and `phone` are each optional, and `CreateAccountSessionRequest.components[].features` is optional.

### Added: needs a web release before an app may call it

Location pages A1 and A2 (51Eat/web#714 and #716). They are on web `staging` only. Production ignores the new parameters and leaves out the new fields, so an app that depends on them must wait for the web release that ships location pages, and must treat each field as possibly missing until then.

- `customer.businesses.profile` takes `location` (a slug or ID) and returns `locations` (`ProfileLocation[]`: each listed store and stand, main store first, with its address, phone, opening hours, `schedule`, `url` and `has`) and `selected_location` (`{ id, reason }`, `reason` `"link" | "main_open" | "first_open" | "main"`).
- `customer.businesses.menus` takes `location` and returns only the menus served there. `CustomerMenu.location_ids` (`string[] | null`, null for every location).
- `customer.businesses.events.list` takes `location` and returns the events held there plus those held elsewhere. `CustomerEvent.held_at_location_id` and `CustomerEventDetail.held_at_location_id` (`string | null`).
- `customer.explore.businesses`: `ExplorePlace.slug` and `ExploreBusiness.main_location_slug` (set only when the business has more than one listed location).
- Business API:
  - `business.menus.create` and `.update` take `location_ids` (`string[] | null`; leave it out on update to keep the current choice). `BusinessMenu.location_ids`.
  - `business.events.create` and `.update` take `held_at_location_id` (`string | null`). `BusinessEvent.held_at_location_id`.
  - `slug` and `public_url` on `BusinessLocation`, `BusinessLocationDetails` and `BusinessCommerceLocation` (`business.commerce.locations.*`).

### Added: live in production now

- **Communities** (`customerCommunities`, new package export `./customerCommunities`):
  - Communities: `listCommunities`, `getCommunity`, `getCommunityFeed`, `joinCommunity` and `leaveCommunity`.
  - Posts: `listCommunityPosts`, `getCommunityPost`, `createCommunityPost`, `updateCommunityPost`, `deleteCommunityPost`, `voteOnCommunityPost` and `moderateCommunityPost`.
  - Comments: `listCommunityPostComments`, `createCommunityPostComment`, `voteOnCommunityComment` and `deleteCommunityComment`.
  - Safety: `listCommunityReportReasons`, `reportCommunityContent`, `listBlockedCommunityUsers`, `blockCommunityUser`, `unblockCommunityUser` and `banCommunityMember`.
  - Usernames: `setCommunityUsername`, with `CustomerUser.username` and `CustomerUser.features.communities`.
  - Types: `Community`, `CommunityPost`, `CommunityComment`, `CommunityPostFeed`, `CommunityCommentPage`, `CommunityAuthor`, `ReportReason` and the request types.
- **Email preferences:** `customerMyAccount.listMyEmailPreferences` and `.updateMyEmailPreferences`.
- `business.productOrders.list` filters by `payment_status`, with the `OrderResource` fields above.

## 4.1.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at 615230b7 (51Eat/web#669: bundle parts and the subscription an order started), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 43e83f51...). Additive only: no method, parameter, request type, response field or package export of 4.0.0 changed or was removed.

### Added

- Each `CatalogProduct.parts` item names its product: `product_id` and `slug` (`string`), `quantity` (`string`, one bundle's worth in the part's unit, such as `"2"` or `"0.5"`) and `image` (`CatalogProduct.Parts.Item.Image | null`, the product's first photo). A page can list a bundle's parts with their photos and open each part by `slug`. Methods whose return type gains them: `customer.catalog.listProducts` and `customer.catalog.getProduct`.
- `BuyerOrder.subscription` (`{ frequency_weeks: number } | null`): the subscription the order started at checkout, so the order page can say where to cancel. It is null for any other order, a subscription delivery's included. Methods whose responses gain it: `commerce.orders.list` and `.get`, and `customer.productOrders.list` and `.get`.
- A value of either type built by hand, such as a test fixture, needs the new fields.

## 4.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at bed63f00 (Release C: pop-ups, store limit, subscriptions, bundles and the terms changes), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 ec59f6f8...). Major version because of the two type-level breaks below. Both are on response types: no method, parameter, request type or package export of 3.3.0 was removed or renamed, and no request type became stricter.

### Breaking

- `openTime` and `closeTime` in a day's `hours` entry are `string | null` instead of `string`, on `BusinessTemporaryLocation`, `CustomerTemporaryLocation` and `ExploreTemporaryLocation` (`hours` is `Record<string, { openTime, closeTime }>`). Code that formats or compares either value as a string no longer compiles. Migration: check for `null` before using them. The change carries into every type that embeds a temporary location: `BusinessProfile.active_temporary_locations`, `CustomerBusinessProfile.temporary_locations`, `Editorial.business.temporary_locations`, `RsvpEvent.business`, `RsvpItem`, `RsvpResponse`, `FavoriteResponse.businesses` and `ExploreResponse.temporary_locations`. Methods whose return type changes: `customer.businesses.listTemporaryLocations`, `customer.businesses.profile`, `customer.explore.businesses`, `customer.editorials.get`, `customer.me.favorites`, `customer.me.rsvps`, `business.businesses.list`, `.get` and `.update`, `business.profile.get`, `.update`, `.logo.upload`, `.logo.delete`, `.syncCuisines` and `.syncCertifications`, and `business.temporaryLocations.list`, `.create`, `.get` and `.update`.
- A pop-up is a location kind. `Cart.Location.Kind` is `"store" | "stand" | "venue" | "pop_up"` (was `"store" | "stand" | "venue"`), and `CatalogLocation.Kind` is `"store" | "stand" | "pop_up"` (was `"store" | "stand"`). An exhaustive `switch`, or an assignment to the old union, no longer compiles. Migration: handle `"pop_up"`, and read the new `pop_up` object for its dates. Methods whose return type changes: `commerce.carts.open`, `.getCurrent` and `.updateCurrent`, `commerce.carts.lines.add`, `.change` and `.remove` (all return `Cart`), and `customer.catalog.listLocations`.

### Not breaking, but visible in types

- `UpdateProductRequest.tax_code` is optional (was required). Callers are unaffected.
- `Cart.Lines.Item.price_source` is `"base" | "subscription"` (was `string`). Reading it is unaffected. A `Cart` built by hand, such as a test fixture, needs the literal.
- New required fields on response types. A value of one of these types built by hand, such as a test fixture, needs them:
  - `BusinessCommerceOrder.restock_location_id` (`string | null`).
  - `BusinessMe.features.subscriptions` and `CustomerUser.features.subscriptions` (`boolean`), so also on `BusinessLoginResponse` and `CustomerLoginResponse`.
  - `recurring` (`boolean`) on `BusinessTemporaryLocation`, `CustomerTemporaryLocation` and `ExploreTemporaryLocation`.
  - `BuyerOrder.location.kind` (`"store" | "stand" | "pop_up" | null`).
  - `Cart.lines[].parts` and `Cart.lines[].subscription_frequency_weeks`, and `Cart.location.pop_up`.
  - `CartQuote.subscription`.
  - `CatalogLocation.pop_up`.
  - `CatalogProduct.kind`, `.parts` and `.subscription`, and `CatalogProduct.variants[].price.subscriber_unit_price_cents`.
  - `ProductResource.kind` and `ProductResource.needs_pro`.
  - `ExploreResponse.places`.

### Added

- **Pop-ups** (`business.commerce.popUps`, new package export `./business/commerce/popUps`): `list`, `create`, `get`, `update`, `delete`, `cancel`, `getUsualHours`, `setPreorders`, `getProducts`, `setProducts`, `getPackingList`, `listOrders`, `listMoveSlots`, `moveOrder`, `refundOrders`, and for series `listSeries`, `createSeries`, `getSeries`, `updateSeries`, `endSeries` and `setSeriesPreorders`. Types: `BusinessPopUp`, `BusinessPopUpDetails`, `BusinessPopUpSeries`, `BusinessPopUpSeriesSaved`, `BusinessPopUpUsualHours`, `BusinessPopUpProducts`, `BusinessPopUpPackingList`, `BusinessPopUpMoveSlot` and `PopUpTiming`. `preorders.available` (`boolean`) is on `BusinessPopUpDetails.Preorders` and `BusinessPopUpSeries.Preorders`: whether pre-orders at pop-ups are open on 51Eat yet.
- **Pop-ups for buyers:** `pop_up` (`{ starts_at, ends_at, orders_close_at }`, or null for a store or stand) on `CatalogLocation` and `Cart.location`, `BuyerOrder.location.kind`, and `ExplorePlace` with `ExploreResponse.places`: every store beyond the main one, stand and pop-up as its own pin. `ExploreResponse.stands` still lists payable stands only.
- **Subscriptions:** `customer.subscriptions` (`list`, `pause`, `resume`, `cancel`, `skipDelivery`, `getChangeOptions`, `change`, `startCardUpdate`, `updateCard`; export `./customer/subscriptions`), `commerce.subscriptionDeliveries` (`get`, `pay`; export `./commerce/subscriptionDeliveries`), `business.commerce.subscribers` (`list`, `listOrders`, `listFailedDeliveries`, `pause`, `resume`, `end`; export `./business/commerce/subscribers`) and `business.commerce.products.setRecurringOffer`. Types: `BuyerSubscription`, `SubscriptionCycle`, `SubscriptionDelivery`, `SubscriptionChangeOptions`, `SubscriptionCardOffer`, `SubscriptionStatus`, `BusinessSubscriber`, `BusinessFailedDelivery` and `RecurringOffer` (on `ProductResource.recurring_offer`, optional). A cart line takes `subscription_frequency_weeks` (`CartLineRequest`), and `PayRequest` takes `subscription_consent` and `subscription_terms_digest`.
- **Bundles** (`business.commerce.bundles`: `create`, `getOptions`, `previewTax`, `setComponents`; export `./business/commerce/bundles`): `kind` (`"standard"` or `"bundle"`) on `ProductResource` and `CatalogProduct`, and `parts` on `CatalogProduct` and cart lines.

### Doc comments

- `business.temporaryLocations.list` is now described as the business's pop-ups, and the `update` and `delete` descriptions say a pop-up with open orders keeps its address and dates (409) and can only be archived (409).
- `from` on the cart's and the catalog's pickup slots says a pop-up's first day applies when that is later.
- `features` on `BusinessMe` and `CustomerUser`, `ExploreResponse.stands` and `UpdateProductRequest.tax_code` have updated descriptions.

## 3.3.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at 9aa69607 (through #655, hours phase 1 PR 3), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 7a981a69...). Minor version: no method, parameter, request type, response field or package export of 3.2.0 was removed or renamed, and no request type changed. The three new required fields are on response types only.

### Added

- `pickup_overlaps` on `BusinessLocationPickup` (#655), the store's pickup schedule. Required in the response type; empty for a stand, a store that does not take pickup, or one the plan does not cover. Each item is `{ starts_on, ends_on, applies, opens_at, closes_at }`: the dates from today through a year on that a pickup exception and the store's special hours or an all-day closure both cover. `applies` is `"closed"` (closed all day, so no pickup), `"pickup_closed"` (the pickup exception closes pickup), `"special_hours"` (special hours that started later limit pickup to `opens_at` to `closes_at`; null times mean none fits, so there is no pickup) or `"pickup_hours"` (the pickup exception's hours apply). Consecutive dates that resolve the same way are one range, and `ends_on` is null when it runs on past a year. Times are `HH:MM` in New York time, with "24:00" meaning midnight.
- `pickup_overlaps` on `BusinessHoursResource` (#655): the main store's overlaps, in the same shape. Optional in the response type; empty without a main store that takes pickup.
- `state` on `BusinessHoursResource` (#655): the schedule now, in New York time, on the business hours resource. Required in the response type. It has the same shape as `schedule` on `DiscoveryBusiness`: `state` (`"open"`, `"closed"` or `"unknown"`), `reason` (`"hours"`, `"stand"`, `"window"`, `"holiday"`, `"out_of_season"` or null when unknown), `closes_at`, `next_open_at` and `today[]`. It is named `state` because `schedule` on this resource is the weekly list.
- `schedule` on `CustomerBusinessProfile` (#655): the schedule now, in New York time, in the same shape. Required in the response type.

Code that builds `BusinessLocationPickup`, `BusinessHoursResource` or `CustomerBusinessProfile` itself, such as test fixtures, now needs the new required fields.

### Doc comments

- `window` is added to the `reason` list for `schedule` on `DiscoveryBusiness` and `ExploreBusiness`. The enum already had it.
- `is_open_now` and `next_open_at` on `BusinessHoursResource`, `CustomerBusinessProfile.hours` and `BusinessProfile.hours` now say "in New York time" and that the next opening is the earliest within 14 days, skipping out-of-season dates.

## 3.2.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at fa4103c4 (through #656 and #657), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 60749bff...). Minor version: no method, parameter, request type, response type or package export of 3.1.0 was removed or renamed, and no request type changed.

### Added

- `has_ended` (`boolean`) on `CustomerEventDetail`, the customer event detail response (#657). It is required in the response type. It is true once the event is over by the rule the server sells tickets and takes RSVPs by: an event under way has not ended, and an all-day event runs to the end of its last day in New York. Once true, tickets cannot be held or paid for and RSVPs are refused, so show the event as finished with no RSVP or ticket action. Code that builds a `CustomerEventDetail` itself, such as test fixtures, now needs the field.

### Doc comments

- A new `event_ended` refusal (422) is named for `commerce.carts.lines.add` and `commerce.checkout.pay` (a tickets cart whose event has ended; its holds are let go), and for `customer.events.ticketing.holdTickets` (#657). Its 403 now includes an event that has ended. `createPaymentIntent` says a 403 (the event ended or was cancelled, say) means no payment started.
- `customer.businesses.events.get` (`getBusinessEvent`) describes a published event of any date: events in progress and past events now resolve, as on the web event page, instead of 404ing. A finished event takes no RSVP (404). Unknown, unpublished and other-business events are 404 (#656). The endpoint, parameters and types are unchanged.

## 3.1.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at cb30128b (through #651 and #653), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit has sha256 08c6fbb8... Minor version: no method, parameter, type or package export of 3.0.0 was removed or renamed, and the one new field is optional.

### Added

- `schedule` on `DiscoveryBusiness` and `ExploreBusiness` (#653), so on the Discover feed, the category list and the map. It is optional in the response type and sent with `is_open_now`. Fields: `state` (`"open"`, `"closed"` or `"unknown"`), `reason` (`"hours"`, `"stand"`, `"window"`, `"holiday"`, `"out_of_season"` or null when unknown), `closes_at` (when it next closes, when open by its hours), `next_open_at` (when it next opens, when closed) and `today[]` (each with `opens_at` and `closes_at`). Instants are ISO 8601 with New York's offset. The schema text lists `reason` without `window`, but the spec's enum has it.

### Doc comments

- `open_now` on `customer.discovery.feed`, `customer.discovery.categoryBusinesses` and `customer.explore.businesses`, and `is_open_now` on `DiscoveryBusiness` and `ExploreBusiness`, now say "in New York time" instead of "on its own clock" (#651). `is_open_now` also says a business is closed when out of season.
- `UpdateLocationRequest` no longer says the main store reads its timezone from the business.

## 3.0.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at db353d56 (through #644, #645, #646, #648, #649 and #650), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches two fresh exports (sha256 18cbb8a2...). Major version because of the first two breaking changes below.

### Breaking

- `customer.productOrders.list` and `customer.productOrders.get` return `BuyerOrder` (`reference`, `state`, `payment_status`, `lines[]`, `payments[]` without Stripe IDs) instead of the business `OrderResource` (#646). The response `data` type changes from `OrderResource` / `OrderResource[]` to `BuyerOrder` / `BuyerOrder[]`. Migration: read the order through `BuyerOrder` fields, the same type `commerce.orders` already returns. `list` now takes an optional `page` (`ListProductOrdersRequest`), pages 24 orders, and its response gains `links` and `meta`.
- `StoreLocationRequest` is now exported as a type only (#648). The `StoreLocationRequest.Timezone` constants are gone, and `timezone` is optional and ignored (every location is on New York time). Migration: stop reading `StoreLocationRequest.Timezone`, and omit `timezone` from the request; sending one still saves.

### Added

- `customerMyAccount.getMyUpcoming` (`GET /customer/upcoming`) and the `UpcomingPurchase` type: the buyer's Coming up list (#644). New package export `./customerMyAccount`.

### Type corrections

- `timezone` on `BusinessLocationDetails`, `Cart` location and `CatalogLocation` is now the literal `"America/New_York"` (a `Timezone` const) instead of `string` (and `string | null` for the main store on `BusinessLocationDetails`) (#648).
- `UpdateLocationsRequest.timezone` is `string | null`, ignored.

### No SDK change

- The events feed `date_to` now covers the whole New York day (#645). The endpoint, parameters and types are unchanged; only the server behaviour differs.
- Pickup slot length and special-hours changes (#649, #650) add nothing to the API spec.

### Doc comments

- Updated for `updateBusinessCommerceLocation` and `customer.productOrders.list`.

## 2.11.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at d85d93a6 (the merge of #643, Discover filters), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches a fresh export (sha256 0ee779f0...). Nothing else is in this release.

No method, parameter, type or package export of 2.10.0 was removed or renamed. Every new request field is optional.

### Added

- `customer.discovery.feed` and `customer.discovery.categoryBusinesses`: optional `open_now`; the feed also takes `category_ids[]`, and `categoryBusinesses` takes `cuisine_ids[]` and `certification_ids[]`. Filters apply before paging, so `meta.total`, `meta.has_more` and `total_businesses` count only matching rows.
- `customer.explore.businesses`: optional `cuisines`, `certifications` and `open_now`, applied to pop-ups, events and stands through their business.
- `is_open_now` (`boolean | null`, null when no hours are on file) and `open_reason` (`"hours" | "stand" | null`) on `DiscoveryBusiness` and `ExploreBusiness`. Both are optional in the response type.
- `DiscoveryResponse.filters` gains `cuisine_ids`, `certification_ids` and `open_now` (required in the response type).

### Type corrections

- `DiscoveryResponse.filters.search` is `string | null`.

## 2.10.0

Published to npm as `latest`. Generated from 51Eat/web `staging` at b8ce2d04 (the commit production runs), Fern CLI 4.78.0 and fern-typescript-sdk 3.64.1. `api.json` at that commit matches a fresh export (sha256 28028f9f...).

No method, parameter, request field, type or package export of 2.3.0 was removed or renamed, and every 2.3.0 request type still fits the new one. Type checking can flag the "Type corrections" below and hand-built objects of response types that gained required fields.

### Added

- Event tickets: `business.events.orders.refund`, `business.events.orders.previewRefund` and `business.events.cancel`, with `RefundOrderTicketsRequest` and `BadGatewayErrorBody` (502, a refund Stripe did not confirm). `BusinessEvent` gains `refunded_in_full`, `buyers_pay_fee`, `can_cancel` and `cancel_confirmation`; the cancel response gains `message`; `CustomerEventDetail` gains optional `cancelled_refund`; `BusinessCommerceOrder.events[]` gains `checked_in` and `ticket_number`; ticket tiers gain `fee_cents`; carts and quotes gain the ticket fields (`event`, `hold_expires_at`, `server_time`, `saved_cents`, `cancellation_note`, `all_in_prices`, `tax_row`).
- Discounts: the `business.commerce.discounts` client (list, create, get, update, archive, form options) with `BusinessDiscount`, `BusinessDiscountFormOptions` and `DiscountType`; `channels` accepts `tickets`. `business.commerce.selling.updateTips`.

### Type corrections

Responses now describe what the API returns; the runtime is unchanged. Code that read them under the old types may need a type fix.

- `channel` on `Cart`, `BuyerOrder` and `BusinessCommerceOrder` can be `"tickets"`; `Unit` includes `"lb"`.
- `BusinessEventAttendee.order_id` is `string | null`; `ticket_type` on `BusinessEventOrderDetail.tickets[]` is nullable.
- `RefundOrderLinesRequest.lines` is optional.

### Not in this release

Features still only on the `next` line (2.4.0 to 2.9.3) are absent: bundles, pop-ups, subscribers and customer subscriptions, `commerce.subscriptionDeliveries`, recurring offers and subscription fields on carts, quotes, products and catalog items, `PayRequest.subscription_consent`, and `restock_location_id`.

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
