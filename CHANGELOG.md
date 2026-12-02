# Changelog

## 2.4.0

Pop-ups (51EAT-390, 301 PR 6), generated from 51Eat/web a38cfbae (#595, which stacks on #588, #582, #579, #575 and #569) merged with a4b5040e (#577), so 2.3.0's fields stay. Unpublished.

- New `business.commerce.popUps` client for `/business/commerce/pop-ups`: `list`, `create` (needs `Idempotency-Key`), `get`, `update`, `delete`, `cancel`, `refundOrders`, `listMoveSlots`, `moveOrder`, `getPackingList`, `getProducts`, `setProducts`, `setPreorders`, and the series methods `listSeries`, `createSeries` (needs `Idempotency-Key`), `getSeries`, `updateSeries`, `endSeries`, `setSeriesPreorders`.
- The announced seller terms (early acceptance, from 2.3.0's top-level `businessCommerceSelling` client) move into `business.commerce.selling` as `getAnnouncedSellerTerms` and `acceptAnnouncedSellerTerms`; 2.3.0 is unpublished, so this is not a break for anyone.
- A series save or end answers `BusinessPopUpSeriesSaved` with `created`, `updated`, `archived` and `kept` (the dates left alone because they have orders, each with `open_orders_count`).
- `BusinessPopUpDetails.preorders` carries `available` (the global switch), `taking_orders` (boolean) and `blocker` (`SellingBlocker` or null) with `blocker_message`.
- New types: `BusinessPopUp`, `BusinessPopUpDetails`, `BusinessPopUpSeries`, `BusinessPopUpSeriesSaved`, `BusinessPopUpMoveSlot`, `BusinessPopUpPackingList`, `BusinessPopUpProducts`, `PopUpTiming`, `SellingBlocker`.
- `CatalogLocation` gains `pop_up` (`starts_at`, `ends_at`, `orders_close_at`) and its `kind` accepts `pop_up`; `Cart.location` and the pickup-slot requests follow. `BusinessTemporaryLocation`, `CustomerTemporaryLocation` and `ExploreTemporaryLocation` gain `recurring`, and `BusinessCommerceOrder` gains `restock_location_id`. `LocationKind` is unchanged.

## 2.3.0

Weight units, pack contents and food details (51EAT-397, sdk#87). Unpublished.
