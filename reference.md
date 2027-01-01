# Reference
## Business: Commerce Selling
<details><summary><code>client.businessCommerceSelling.<a href="/src/api/resources/businessCommerceSelling/client/Client.ts">getBusinessCommerceAnnouncedSellerTerms</a>({ ...params }) -> FiveOneEat.GetBusinessCommerceAnnouncedSellerTermsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A version 51Eat announced, by the `id` in the selling settings'
`upcoming_seller_terms`: its text as Markdown and safe HTML, the date
it takes effect, and when the business's owner today accepted it early
(null until they have, or once that acceptance was withdrawn or voided
by an owner change or a newer announcement).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.businessCommerceSelling.getBusinessCommerceAnnouncedSellerTerms({
    business: "business",
    announcement: "announcement"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.GetBusinessCommerceAnnouncedSellerTermsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessCommerceSellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.businessCommerceSelling.<a href="/src/api/resources/businessCommerceSelling/client/Client.ts">acceptBusinessCommerceAnnouncedSellerTerms</a>({ ...params }) -> FiveOneEat.AcceptBusinessCommerceAnnouncedSellerTermsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The owner accepts a version 51Eat announced before it takes effect, so
the business keeps selling on that day. It counts if, that day, the
same owner still owns the business and hasn't withdrawn the debit
authorization since; otherwise they accept again then. Only the owner
can accept (403 otherwise), and the IP address is recorded. A version
replaced by a newer announcement is refused with 422 on
`announcement`; one that took effect meanwhile is accepted as the
current version. Accepting again changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.businessCommerceSelling.acceptBusinessCommerceAnnouncedSellerTerms({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    announcement: "announcement"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.AcceptBusinessCommerceAnnouncedSellerTermsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessCommerceSellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer: Ads
<details><summary><code>client.customerAds.<a href="/src/api/resources/customerAds/client/Client.ts">listAds</a>({ ...params }) -> FiveOneEat.ListAdsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns at most `count` ads for the placement, possibly none; hide a slot that gets no ad.
The viewer's area comes from `latitude` and `longitude`, or else from an estimate of the
visitor's city by IP address, used for this request only. Unrented seats and viewers in no
area get 51Eat's house ads, filtered to the requesting surface (the consumer app, by its
`X-51eat-Client` header, or the web). An ad the viewer has already viewed three times today is
skipped, and a slot that leaves empty gets the house ad the viewer has viewed least today
instead. A response never repeats an ad, so it can hold fewer than `count` when the viewer has
fewer ads to see. Returns no ads while the `ads` flag is off for the viewer (for guests, until
advertising opens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerAds.listAds({
    placement: "discover"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ListAdsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerAdsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerAds.<a href="/src/api/resources/customerAds/client/Client.ts">recordAdView</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Post the ad's `token` once at least half of the ad has been on screen for one second.
Counts at most one view per ad, viewer and day; a repeat still answers 204. A token that
doesn't verify, or expired, answers 422. Records nothing while the `ads` flag is off.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerAds.recordAdView({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.AdTokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerAdsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerAds.<a href="/src/api/resources/customerAds/client/Client.ts">recordAdClick</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Post the ad's `token` when the ad is tapped and the app opens it in-app, as for a storefront,
rather than through `click_url`. Counts at most one click per ad, viewer and day; a repeat
still answers 204. A token that doesn't verify, or expired, answers 422. Records nothing while the `ads` flag is off.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerAds.recordAdClick({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.AdTokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerAdsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer: Communities
<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">listCommunities</a>({ ...params }) -> FiveOneEat.ListCommunitiesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every community, topics first, with whether the signed-in reader joined each one. Discover's row asks for `sort=popular&limit=6`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.listCommunities();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ListCommunitiesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">getCommunityFeed</a>({ ...params }) -> FiveOneEat.GetCommunityFeedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Posts from the communities the reader joined; from every community for a guest or someone who joined none.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.getCommunityFeed();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.GetCommunityFeedRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">listCommunityReportReasons</a>() -> FiveOneEat.ListCommunityReportReasonsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The reasons to offer, with their labels.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.listCommunityReportReasons();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">getCommunityPost</a>({ ...params }) -> FiveOneEat.GetCommunityPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A removed post answers 404, except to its author and the community's moderators.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.getCommunityPost({
    post: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.GetCommunityPostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">deleteCommunityPost</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its author or the community's moderators.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.deleteCommunityPost({
    post: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.DeleteCommunityPostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">updateCommunityPost</a>({ ...params }) -> FiveOneEat.UpdateCommunityPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only its author, while it isn't removed.

Screened before it publishes. Refused, or sent back as criticism of a business: 422 with the reason on `errors.body` and
`screening: {outcome: refused|redirected, business: {handle, name}|null}`; offer to message `business` when set. Kept for a
moderator, or sent privately to the 51Eat team: 202 with `message` and `screening: {outcome: held|sent_to_team, business: null}`;
the post stays as it was.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.updateCommunityPost({
    post: "post",
    title: "title"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.UpdatePostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">listCommunityPostComments</a>({ ...params }) -> FiveOneEat.ListCommunityPostCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Top-level comments, highest score first, each with its replies oldest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.listCommunityPostComments({
    post: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ListCommunityPostCommentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">createCommunityPostComment</a>({ ...params }) -> FiveOneEat.CreateCommunityPostCommentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pass `parent_id` to reply to a top-level comment. Needs a username; a locked post or a ban answers 403.

Screened before it publishes. Refused, or sent back as criticism of a business: 422 with the reason on `errors.body` and
`screening: {outcome: refused|redirected, business: {handle, name}|null}`; offer to message `business` when set. Kept for a
moderator, or sent privately to the 51Eat team: 202 with `message` and `screening: {outcome: held|sent_to_team, business: null}`;
nothing is published.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.createCommunityPostComment({
    post: "post",
    body: "body"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.StorePostCommentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">setCommunityUsername</a>({ ...params }) -> FiveOneEat.SetCommunityUsernameResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The public name someone posts and comments under. Needed before the first post or comment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.setCommunityUsername({
    username: "username"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.SetUsernameRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">listBlockedCommunityUsers</a>() -> FiveOneEat.ListBlockedCommunityUsersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.listBlockedCommunityUsers();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">blockCommunityUser</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Their community posts and comments are hidden from the reader. They aren't told.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.blockCommunityUser({
    user_id: "user_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.BlockUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">unblockCommunityUser</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.unblockCommunityUser({
    user: "user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.UnblockCommunityUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">reportCommunityContent</a>({ ...params }) -> FiveOneEat.ReportCommunityContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends it to 51Eat's review queue. Reporting the same thing again while the first report is open changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.reportCommunityContent({
    type: "post",
    id: "id",
    reason: "spam"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ReportContentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">voteOnCommunityPost</a>({ ...params }) -> FiveOneEat.VoteOnCommunityPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the reader's vote; 0 takes it back. Answers the new score.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.voteOnCommunityPost({
    post: "post",
    body: {
        value: 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.VoteOnCommunityPostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">moderateCommunityPost</a>({ ...params }) -> FiveOneEat.ModerateCommunityPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The community's moderators only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.moderateCommunityPost({
    post: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ModeratePostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">voteOnCommunityComment</a>({ ...params }) -> FiveOneEat.VoteOnCommunityCommentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Comments on community posts only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.voteOnCommunityComment({
    comment: "comment",
    body: {
        value: 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.VoteOnCommunityCommentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">deleteCommunityComment</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its author, or for a comment on a community post, the community's moderators.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.deleteCommunityComment({
    comment: "comment"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.DeleteCommunityCommentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">joinCommunity</a>({ ...params }) -> FiveOneEat.JoinCommunityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its posts then show in the reader's home feed. Joining again changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.joinCommunity({
    community: "breakfast-fiends"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.JoinCommunityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">leaveCommunity</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.leaveCommunity({
    community: "breakfast-fiends"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.LeaveCommunityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">listCommunityPosts</a>({ ...params }) -> FiveOneEat.ListCommunityPostsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.listCommunityPosts({
    community: "breakfast-fiends"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.ListCommunityPostsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">createCommunityPost</a>({ ...params }) -> FiveOneEat.CreateCommunityPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs a username (`PUT /communities/username`). A person banned from the community gets 403.

Screened before it publishes. Refused, or sent back as criticism of a business: 422 with the reason on `errors.body` and
`screening: {outcome: refused|redirected, business: {handle, name}|null}`; offer to message `business` when set. Kept for a
moderator, or sent privately to the 51Eat team: 202 with `message` and `screening: {outcome: held|sent_to_team, business: null}`;
nothing is published.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.createCommunityPost({
    community: "breakfast-fiends",
    title: "title"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.StorePostRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">banCommunityMember</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

They can no longer post, comment or vote in it. The community's moderators only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.banCommunityMember({
    community: "breakfast-fiends",
    user_id: "user_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.BanMemberRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerCommunities.<a href="/src/api/resources/customerCommunities/client/Client.ts">getCommunity</a>({ ...params }) -> FiveOneEat.GetCommunityResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerCommunities.getCommunity({
    community: "breakfast-fiends"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.GetCommunityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerCommunitiesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer: My Account
<details><summary><code>client.customerMyAccount.<a href="/src/api/resources/customerMyAccount/client/Client.ts">getMyUpcoming</a>() -> FiveOneEat.GetMyUpcomingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The authenticated user's upcoming ticket orders and open pickup orders in
one list, soonest first, at most 10. Backs the "Coming up" row on the
home screen; an empty list means the row is hidden.

A ticket order is listed while it has valid or used tickets for an event
that hasn't ended or been cancelled. A pickup order is listed while it is
open and not refunded, until two days after its slot ends. While selling
is paused there are no pickup orders.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerMyAccount.getMyUpcoming();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CustomerMyAccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerMyAccount.<a href="/src/api/resources/customerMyAccount/client/Client.ts">listMyEmailPreferences</a>() -> FiveOneEat.ListMyEmailPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The optional emails the reader can turn off, and whether they get each. Receipts and account email always send, so they aren't listed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerMyAccount.listMyEmailPreferences();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CustomerMyAccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customerMyAccount.<a href="/src/api/resources/customerMyAccount/client/Client.ts">updateMyEmailPreferences</a>({ ...params }) -> FiveOneEat.UpdateMyEmailPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send `preferences` keyed by `key`, such as `{"preferences": {"community_digest": false}}`. Lists left out stay as they are. Answers the full list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customerMyAccount.updateMyEmailPreferences({
    preferences: [true]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.UpdateEmailPreferencesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerMyAccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer
<details><summary><code>client.customer.<a href="/src/api/resources/customer/client/Client.ts">search</a>({ ...params }) -> FiveOneEat.SearchCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns grouped results for each type. Use per_type to control how many results
appear per section. Optionally filter by category, city, or geo radius.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.search({
    q: "q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.SearchCustomerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CustomerClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PublicLists
<details><summary><code>client.publicLists.<a href="/src/api/resources/publicLists/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetPublicListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Read a publicly shared list. No authentication required — this is what a
share link resolves to.

A private list returns 404 rather than 403: a 403 would confirm the list
exists, which is more than a stranger should learn from a guessed URL.
Items exclude delisted businesses, so a business that has left the
platform cannot leak through someone's shared link.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicLists.get({
    businessList: "businessList"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.GetPublicListsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Auth
<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">register</a>({ ...params }) -> FiveOneEat.RegisterAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new business user account and return an API token for immediate authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.register({
    name: "name",
    email: "email",
    password: "password",
    device_name: "device_name",
    password_confirmation: "password_confirmation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.RegisterBusinessRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">login</a>({ ...params }) -> FiveOneEat.LoginAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchange account credentials for an API token. Every account can sign in, as on the web: what the
person can open comes from their business teams, not an account type. `GET /places` (or
`GET /businesses`) lists the businesses they work on and their role on each. Someone on no business
team yet creates one with `POST /businesses` (onboarding), or joins one from an emailed invitation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.login({
    email: "email",
    password: "password",
    device_name: "device_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.LoginBusinessRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">forgotPassword</a>({ ...params }) -> FiveOneEat.ForgotPasswordAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a password reset link to the provided email address if an account exists.
Always returns a 200 response to prevent email enumeration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.forgotPassword({
    email: "email"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ForgotPasswordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">resetPassword</a>({ ...params }) -> FiveOneEat.ResetPasswordAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates the reset token and updates the user's password. All existing API tokens
are revoked after a successful reset, requiring re-authentication on all devices.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.resetPassword({
    token: "token",
    email: "email",
    password: "password",
    password_confirmation: "password_confirmation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ResetPasswordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">me</a>() -> FiveOneEat.MeAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the current authenticated business user with all their businesses and the one they last worked in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.me();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">places</a>() -> FiveOneEat.PlacesAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Everywhere the signed-in person can switch to besides shopping, which
every account has: the businesses they work on with their role, the
market organizations they belong to, and their advertiser account. Backs
the business app's switcher, the same list `GET /api/v1/customer/places`
returns. `landing` says which one they used last (or would land on after
signing in on the web).

Any request to `/api/v1/businesses/{business}/…` makes that business the
one used last, so the business app records a switch by loading the
business it switched to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.places();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">deleteAccount</a>({ ...params }) -> FiveOneEat.DeleteAccountAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete the account and its associated data, cancel any billing,
and revoke every API token. This cannot be undone. Requires the current
password for confirmation. The businesses the account owns go with it: one
that never took a payment, issued a ticket or subscription, or joined a
market is deleted, and any other is closed and kept for 51Eat's records.
While one of them still owes customers (open orders, valid tickets for an
event that hasn't ended, or active or paused customer subscriptions), or
while the account is the only owner of a market organization, the account
is kept and the call returns a 422 with `code` `account_deletion_refused`,
whose `message` and `password` error say what to settle first. Admins are
refused the same way.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.deleteAccount({
    password: "password"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteBusinessAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">logout</a>() -> FiveOneEat.LogoutAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke the current API token and log out the business user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.logout();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.<a href="/src/api/resources/business/resources/auth/client/Client.ts">logoutAll</a>() -> FiveOneEat.LogoutAllAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke all API tokens for the authenticated business user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.logoutAll();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Bulletins
<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.create({
    business: "business",
    title: "title",
    content: "content",
    type: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreBulletinRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.get({
    business: "business",
    bulletin: "bulletin"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.update({
    business: "business",
    bulletin: "bulletin",
    title: "title",
    content: "content",
    type: "post"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateBulletinRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.delete({
    business: "business",
    bulletin: "bulletin"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">togglePinned</a>({ ...params }) -> FiveOneEat.TogglePinnedBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.togglePinned({
    business: "business",
    bulletin: "bulletin"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.TogglePinnedBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.<a href="/src/api/resources/business/resources/bulletins/client/Client.ts">togglePublished</a>({ ...params }) -> FiveOneEat.TogglePublishedBulletinsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.togglePublished({
    business: "business",
    bulletin: "bulletin"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.TogglePublishedBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Businesses
<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every business the signed-in person works on, in any role (Owner, Manager or
Staff), newest first. Any account can call it: it's empty for someone on no
business team yet, who starts one with `POST /businesses`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The first step of business onboarding, in the business app or the consumer
app: any signed-in account can create a business, with either app's token,
and becomes its Owner. Their account is otherwise unchanged, so a shopper
keeps shopping. The business starts as a private draft (`status` pending)
and becomes the one `/me` reports as last used.

Send the name, a `handle` for its storefront address (lowercase letters,
numbers and hyphens; 422 when taken), at least one category from
`GET /business/categories` (its type), and where it is: an address, or
`has_location: false` for one without a fixed place. Coordinates are looked
up from the address when they aren't sent.

When the business matches unclaimed listings already on 51Eat (same
phone, website domain, or name within 2 km), nothing is created and the
response is 409 with those listings in `existing_listings`: offer to
claim one (`POST /business/claim-requests`), or send `create_anyway: true`
to create it regardless.

The rest of onboarding works on the new business, each step skippable:
logo (`POST /businesses/{business}/profile/logo`), bio, seasonal months and
social links (`PUT /businesses/{business}/profile`), hours
(`PUT /businesses/{business}/hours`), cuisines and certifications
(`PUT /businesses/{business}/profile/cuisines` and `…/certifications`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.create({
    name: "name",
    handle: "handle",
    category_ids: [1]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreBusinessRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single business owned by the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update core fields for a business owned by the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.update({
    business: "business",
    name: "name",
    handle: "handle",
    category_ids: [1]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateBusinessRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a business owned by the authenticated user. A business with
market history (dues or market-day attendance), or one that has taken
payments or issued tickets or subscriptions, can't be deleted (422).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.delete({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">submitForReview</a>({ ...params }) -> FiveOneEat.SubmitForReviewBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A business its owner creates starts as a private draft (`review.status`
`draft`). Submitting it puts it in front of 51Eat's admins
(`in_review`); it goes live when they approve it, and the owner hears by
email, push and in-app notice either way. After a rejection
(`rejected`, with `review.rejected_reason`) the owner can fix the page
and submit again, as often as needed. Submitting while it's already in
review changes nothing. Until it's approved, it can't connect Stripe or
ask to sell.

A 422 on `review` means the business is already approved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.submitForReview({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SubmitForReviewBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.businesses.<a href="/src/api/resources/business/resources/businesses/client/Client.ts">completeSetup</a>({ ...params }) -> FiveOneEat.CompleteSetupBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The last call of onboarding, as the web's setup page makes: everything is
optional, so send what the person answered and leave out the steps they
skipped. A field left out is left alone, and one sent as null is cleared.
Answers the same as the web: `bio` (up to 5000 characters), `seasonal`
and `operating_months`, the social links (`facebook_url`, `instagram_url`,
`twitter_url`, `tiktok_url`, `youtube_url`, `linkedin_url`),
`cuisine_ids` (`GET /business/cuisines`), `certification_ids`
(`GET /business/certifications`), and the weekly hours as `slots`, the
shape `PUT /businesses/{business}/hours` takes (an empty or missing list
leaves hours alone). The logo uploads on its own
(`POST /businesses/{business}/profile/logo`) because it's a file.

Each call counts as finishing onboarding, so make it once, from the
done screen, even when every step was skipped (an empty body). The
Owner and Managers can call it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.businesses.completeSetup({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.CompleteBusinessSetupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Claims
<details><summary><code>client.business.claims.<a href="/src/api/resources/business/resources/claims/client/Client.ts">listClaimableBusinesses</a>({ ...params }) -> FiveOneEat.ListClaimableBusinessesClaimsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.claims.listClaimableBusinesses();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListClaimableBusinessesClaimsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ClaimsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.claims.<a href="/src/api/resources/business/resources/claims/client/Client.ts">listClaimRequests</a>() -> FiveOneEat.ListClaimRequestsClaimsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The signed-in person's requests to claim a listing, newest first, with each
one's status, 20 per page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.claims.listClaimRequests();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ClaimsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.claims.<a href="/src/api/resources/business/resources/claims/client/Client.ts">requestClaim</a>({ ...params }) -> FiveOneEat.RequestClaimClaimsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ask 51Eat for an unowned listing: one `POST /businesses` answered 409 with in
`existing_listings` (onboarding's claim offer), or one found with
`GET /claimable-businesses`. Any signed-in account can ask, with either app's
token. 51Eat checks every request by hand. Once it's approved the person is
the business's Owner, the business shows in `GET /businesses` and
`GET /places`, and their account is otherwise unchanged: a shopper keeps
shopping. 409 when the listing has an owner by now or this account already
asked for it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.claims.requestClaim({
    business_id: "business_id",
    message: "message"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreClaimRequestRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ClaimsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.claims.<a href="/src/api/resources/business/resources/claims/client/Client.ts">claimViaToken</a>({ ...params }) -> FiveOneEat.ClaimViaTokenClaimsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.claims.claimViaToken({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ClaimViaTokenClaimsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ClaimsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business ProductOrders
<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListProductOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetProductOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.get({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">fulfill</a>({ ...params }) -> FiveOneEat.FulfillProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The business's part is done, and the customer is told. A shipped order
becomes `fulfilled` (on its way); a pickup order becomes
`ready_for_pickup`, and `mark-picked-up` completes it once collected.
A farm-stand order is fulfilled at checkout and is refused here.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.fulfill({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.FulfillProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">markPickedUp</a>({ ...params }) -> FiveOneEat.MarkPickedUpProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only a pickup order, `unfulfilled` or `ready_for_pickup`; it becomes `fulfilled`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.markPickedUp({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.MarkPickedUpProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">addTracking</a>({ ...params }) -> FiveOneEat.AddTrackingProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a label bought elsewhere: records it as a shipment, marks the order
sent and sends the tracking to the customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.addTracking({
    business: "business",
    order: "order",
    carrier: "carrier",
    tracking_number: "tracking_number"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreTrackingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">refund</a>({ ...params }) -> FiveOneEat.RefundProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refunds `amount` (dollars) of the order, or everything still refundable
when `amount` is omitted, through Stripe. Sales tax on the refunded part
is reversed automatically.

Send an `Idempotency-Key` header (1–255 characters, unique per refund you
mean to make) to make retries safe: a repeat with the same key returns
the order with the refund already made, with 200, instead of refunding
again — even when nothing is left to refund. Without it, a retry after a
lost response may refund twice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.refund({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.RefundOrderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">getLabelRates</a>({ ...params }) -> FiveOneEat.GetLabelRatesProductOrdersResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A 422 has the body `{"error": "..."}`, not the usual validation shape:
"Shipping account not configured." when the business has no active
shipping account, or "Order has no shipping address."
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.getLabelRates({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetLabelRatesProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.productOrders.<a href="/src/api/resources/business/resources/productOrders/client/Client.ts">purchaseLabel</a>({ ...params }) -> FiveOneEat.PurchaseLabelProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Buys a label at the chosen rate, records it as a shipment, marks the
order sent and sends the tracking to the customer. Nothing is bought
when the order is refused.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.productOrders.purchaseLabel({
    business: "business",
    order: "order",
    provider_rate_id: "provider_rate_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.PurchaseLabelRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Documents
<details><summary><code>client.business.documents.<a href="/src/api/resources/business/resources/documents/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The current documents, newest first, with how each stands at the markets
the business has applied to, and what the upload form offers: the
document types, the markets a copy can be for, and the file limits. A
replaced document isn't listed. The owner and Managers only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.documents.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListDocumentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.documents.<a href="/src/api/resources/business/resources/documents/client/Client.ts">upload</a>({ ...params }) -> FiveOneEat.UploadDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Multipart, with the file in `file`: a PDF, JPG, PNG or HEIC up to 10 MB.
Answers 201. It takes the place of a current document of the same type
and market, and markets that need it are told. 422 without `expires_on`
when the type expires.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.documents.upload({
    file: fs.createReadStream("/path/to/your/file"),
    business: "business",
    type: "type"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreBusinessDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.documents.<a href="/src/api/resources/business/resources/documents/client/Client.ts">replace</a>({ ...params }) -> FiveOneEat.ReplaceDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Multipart, like an upload; the type and market stay the same. Answers
201 with the new document, which has its own `id`. Markets that verified
the old one check the new one again. 404 for a document that was already
replaced.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.documents.replace({
    file: fs.createReadStream("/path/to/your/file"),
    business: "business",
    document: "document"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ReplaceBusinessDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.documents.<a href="/src/api/resources/business/resources/documents/client/Client.ts">file</a>({ ...params }) -> FiveOneEat.FileDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A private link that opens the file without the API token until
`expires_at`, five minutes from now. Ask for a new one each time the file
is opened, and don't store it or send the token to it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.documents.file({
    business: "business",
    document: "document"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.FileDocumentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Events
<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Accepts an optional `filter` query param: `upcoming`, `past`, or `all` (default `all`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateEventsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.create({
    business: "business",
    title: "title",
    starts_at: "2024-01-15T09:30:00Z",
    ends_at: "2024-01-15T09:30:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreEventRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetEventsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.get({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateEventsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.update({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateEventRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

An event with ticket sales can't be deleted (422); unpublish it instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.delete({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">togglePublished</a>({ ...params }) -> FiveOneEat.TogglePublishedEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refused (422) when it would publish a cancelled event: a cancelled event stays published so buyers
read that it was cancelled, and unpublishing it is allowed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.togglePublished({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.TogglePublishedEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">cancel</a>({ ...params }) -> FiveOneEat.CancelEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops ticket sales and refunds every ticket order in full, 51Eat's booking fee included, one
queued refund per order. `orders_refunding` is how many orders are being refunded; a free
order's tickets are only cancelled. `message` is the sentence to show the organizer, the same as the
dashboard's: it names the booking fee only when this business's buyers pay one. The event stays published, so buyers who open it read
that it was cancelled. An order whose payment is disputed is refunded when its dispute closes.

Refused (422) once a ticket has been checked in, since the event took place, and when it is
already cancelled. Refused (403) when ticket sales were paid before the business changed
owner on 51Eat: 51Eat cancels those.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.cancel({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.CancelEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">uploadImage</a>({ ...params }) -> FiveOneEat.UploadImageEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload and replace the image for the given event. Any existing image will be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.uploadImage({
    image: fs.createReadStream("/path/to/your/file"),
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UploadEventImageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">deleteImage</a>({ ...params }) -> FiveOneEat.DeleteImageEventsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.deleteImage({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteImageEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">listRsvps</a>({ ...params }) -> FiveOneEat.ListRsvpsEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Accepts an optional `status` query param: `attending`, `not_attending`, or `maybe`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.listRsvps({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListRsvpsEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">listAttendees</a>({ ...params }) -> FiveOneEat.ListAttendeesEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Accepts an optional `status` query param matching the ticket status
(`valid`, `used`, `cancelled`, `refunded`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.listAttendees({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListAttendeesEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.<a href="/src/api/resources/business/resources/events/client/Client.ts">salesSummary</a>({ ...params }) -> FiveOneEat.SalesSummaryEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns aggregated sales totals: gross revenue, refunds, tickets sold,
and a per-ticket-type breakdown. Gross revenue counts every paid order,
including those refunded since; refunds are subtracted once for net,
and so are the sales tax service fees 51Eat withheld from the organizer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.salesSummary({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SalesSummaryEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Gallery
<details><summary><code>client.business.gallery.<a href="/src/api/resources/business/resources/gallery/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListGalleryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.gallery.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListGalleryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GalleryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.gallery.<a href="/src/api/resources/business/resources/gallery/client/Client.ts">upload</a>({ ...params }) -> FiveOneEat.UploadGalleryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.gallery.upload({
    photo: fs.createReadStream("/path/to/your/file"),
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreGalleryPhotoRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GalleryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.gallery.<a href="/src/api/resources/business/resources/gallery/client/Client.ts">reorder</a>({ ...params }) -> FiveOneEat.ReorderGalleryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.gallery.reorder({
    business: "business",
    photos: [{
            id: "id",
            sort_order: 1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ReorderGalleryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GalleryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.gallery.<a href="/src/api/resources/business/resources/gallery/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateGalleryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.gallery.update({
    business: "business",
    photo: "photo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateGalleryPhotoRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GalleryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.gallery.<a href="/src/api/resources/business/resources/gallery/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteGalleryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.gallery.delete({
    business: "business",
    photo: "photo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteGalleryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GalleryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Hours
<details><summary><code>client.business.hours.<a href="/src/api/resources/business/resources/hours/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetHoursResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.hours.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetHoursRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `HoursClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.hours.<a href="/src/api/resources/business/resources/hours/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateHoursResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces every weekly opening slot with `slots`, onboarding's hours step
included. Each slot has a `day_of_week` (0 is Sunday, 6 Saturday), and
`opens_at` and `closes_at` as `HH:MM`; a closing time earlier than the
opening time runs past midnight, and a business open around the clock uses
`00:00` to `23:59`. A day can have several slots, ordered by `sort_order`,
and a day with none is closed. Send an empty list to clear the schedule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.hours.update({
    business: "business",
    slots: [{
            day_of_week: 1,
            opens_at: "opens_at",
            closes_at: "closes_at"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateBusinessHoursRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `HoursClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Markets
<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invitations to answer, every application, and what each market needs
from the business: days it's expected at, sales reports, questions to
answer, rules to accept and documents. Dues aren't here. The owner and Managers only.
404 until markets are on for the person, which applying to one does.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">getApplication</a>({ ...params }) -> FiveOneEat.GetApplicationMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the business sent, and where it stands with the market's
documents, add-ons and recent days. Its dues aren't here.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.getApplication({
    business: "business",
    application: "application"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetApplicationMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">withdrawApplication</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Before the market approves or declines it, and off a waitlist; 422
after. An unpaid application fee is cancelled. The business can apply
again while the season takes applications.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.withdrawApplication({
    business: "business",
    application: "application"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.WithdrawApplicationMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">getApplicationPhoto</a>({ ...params }) -> FiveOneEat.GetApplicationPhotoMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A private link that opens the photo without the API token until
`expires_at`, five minutes from now. Ask for a new one each time the
photo is shown, and don't store it or send the token to it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.getApplicationPhoto({
    business: "business",
    application: "application",
    photo: "photo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetApplicationPhotoMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">answerQuestions</a>({ ...params }) -> FiveOneEat.AnswerQuestionsMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a business the market put in a season itself, by importing or
pre-approving it: the application's `questions_to_answer`. Send every
answer at once, multipart when it has photos. A photo question that
already has photos keeps them when it's left out, and counts as
answered. Answers with the application, whose `documents` now include
the ones the answers ask for. 422 with `answers.<question id>` for a
required question left blank, and with `application` when the business
has nothing to answer, such as once it has: only the market can change
an answer after that.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.answerQuestions({
    business: "business",
    application: "application"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.AnswerQuestionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">reportAbsence</a>({ ...params }) -> FiveOneEat.ReportAbsenceMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

"Can't make it", until the market opens that day. By the day's
`cutoff_at` the business is `excused`; after it, it counts as `absent`.
Reporting again keeps the first report. 422 once the market has opened
or decided for itself, and 404 unless the business is approved there.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.reportAbsence({
    business: "business",
    day: "day"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ReportAbsenceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">withdrawAbsence</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

"I can make it after all", until the market opens that day: the
business is expected again. 422 without a report of its own to take
back, or once the market has decided for itself.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.withdrawAbsence({
    business: "business",
    day: "day"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.WithdrawAbsenceMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">fileSalesReport</a>({ ...params }) -> FiveOneEat.FileSalesReportMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Files or changes what the business sold at a day it came to, until the
end of `due_on`. 422 after that, when the day takes no report, or when
the market no longer takes a payment type sent. 404 for a day the
business has no attendance on.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.fileSalesReport({
    business: "business",
    day: "day",
    amounts: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.FileSalesReportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">getStallMap</a>({ ...params }) -> FiveOneEat.GetStallMapMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The market's map with the business's own stall. 404 until the market
publishes its stall plan, and for a day the business isn't expected at.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.getStallMap({
    business: "business",
    day: "day"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetStallMapMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">discover</a>({ ...params }) -> FiveOneEat.DiscoverMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Published markets around the business's address, nearest first. A market
taking applications for several seasons is listed once for each, so its
`id` can repeat. One taking none is listed once, with its current or
next season.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.discover({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DiscoverMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">declineInvitation</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

422 for one already answered or taken back by the market. Works before
markets are on for the person.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.declineInvitation({
    business: "business",
    invitation: "invitation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeclineInvitationMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">acceptRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Accepts the rules the market has now, for the season. Accepting them
again changes nothing. 404 unless the business is approved for the
season or waiting for an answer, and 422 when the market has no rules.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.acceptRules({
    business: "business",
    season: "season"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.AcceptRulesMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">getApplicationForm</a>({ ...params }) -> FiveOneEat.GetApplicationFormMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the business can choose and is asked, what to fill in for it, and
whether it can apply now. Works before markets are on for the person.
404 for a market that isn't public, unless it invited the business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.getApplicationForm({
    business: "business",
    market: "market",
    season: "season"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetApplicationFormMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.<a href="/src/api/resources/business/resources/markets/client/Client.ts">apply</a>({ ...params }) -> FiveOneEat.ApplyMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Multipart when it has photos. Answers 201 with the application, which
is `approved` at once with a `pre_approved` invitation, or for a
renewal the market approves automatically. The form's required
questions are required either way. Applying accepts a pending
invitation, and turns markets on for the business's owner and Managers.
422 with `season` when the business can't apply, and with `documents`
when one the market needs to apply is missing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.apply({
    business: "business",
    market: "market",
    season: "season",
    participation_plan_id: "participation_plan_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SubmitApplicationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Menus
<details><summary><code>client.business.menus.<a href="/src/api/resources/business/resources/menus/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListMenusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all menus with their full group/item hierarchy for the business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListMenusRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MenusClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.<a href="/src/api/resources/business/resources/menus/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateMenusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.create({
    business: "business",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreMenuRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MenusClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.<a href="/src/api/resources/business/resources/menus/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetMenusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.get({
    business: "business",
    menu: "menu"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetMenusRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MenusClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.<a href="/src/api/resources/business/resources/menus/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateMenusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.update({
    business: "business",
    menu: "menu",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateMenuRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MenusClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.<a href="/src/api/resources/business/resources/menus/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteMenusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.delete({
    business: "business",
    menu: "menu"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteMenusRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MenusClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Messaging
<details><summary><code>client.business.messaging.<a href="/src/api/resources/business/resources/messaging/client/Client.ts">channelAuth</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint is used by the business companion mobile app to authenticate with
Pusher channels. It validates that the authenticated business user has
permission to access the requested channel: a conversation of a business
whose messages they handle, or the channel of a business they're on the
team of.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.channelAuth({
    channel_name: "channel_name",
    socket_id: "socket_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ChannelAuthMessagingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Profile
<details><summary><code>client.business.profile.<a href="/src/api/resources/business/resources/profile/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the full editable profile for the business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProfileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.profile.<a href="/src/api/resources/business/resources/profile/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update profile fields for the business. Every field is optional: one left
out is left alone and one sent as null is cleared. Onboarding's bio,
seasonal months (`seasonal`, `operating_months`) and social links steps can
save here as they go, or all at once with `POST /businesses/{business}/setup`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.update({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateBusinessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProfileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.profile.<a href="/src/api/resources/business/resources/profile/client/Client.ts">syncCuisines</a>({ ...params }) -> FiveOneEat.SyncCuisinesProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace the business's cuisines with `cuisine_ids`, from
`GET /business/cuisines`. An empty list clears them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.syncCuisines({
    business: "business",
    cuisine_ids: [1]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SyncCuisinesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProfileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.profile.<a href="/src/api/resources/business/resources/profile/client/Client.ts">syncCertifications</a>({ ...params }) -> FiveOneEat.SyncCertificationsProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace the business's certifications with `certification_ids`, from
`GET /business/certifications`. An empty list clears them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.syncCertifications({
    business: "business",
    certification_ids: [1]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SyncCertificationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProfileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business PushNotifications
<details><summary><code>client.business.pushNotifications.<a href="/src/api/resources/business/resources/pushNotifications/client/Client.ts">register</a>({ ...params }) -> FiveOneEat.RegisterPushNotificationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register (or update) the authenticated business user's Expo push token for a
device. If a `device_id` is provided, an existing registration for that device
is updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.pushNotifications.register({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StorePushTokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotificationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.pushNotifications.<a href="/src/api/resources/business/resources/pushNotifications/client/Client.ts">unregister</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the authenticated business user's Expo push token registration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.pushNotifications.unregister({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UnregisterPushNotificationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotificationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Stands
<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListStandsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListStandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateStandsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.create({
    business: "business",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreStandRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetStandsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.get({
    business: "business",
    stand: "stand"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetStandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateStandsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.update({
    business: "business",
    stand: "stand"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateStandRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.delete({
    business: "business",
    stand: "stand"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteStandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stands.<a href="/src/api/resources/business/resources/stands/client/Client.ts">syncProducts</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the stand's product list with the submitted set. Send an empty
array to clear all assignments. Only products belonging to the
authenticated business are accepted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stands.syncProducts({
    business: "business",
    stand: "stand",
    product_ids: ["product_ids"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.SyncStandProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business StripeConnect
<details><summary><code>client.business.stripeConnect.<a href="/src/api/resources/business/resources/stripeConnect/client/Client.ts">status</a>({ ...params }) -> FiveOneEat.StatusStripeConnectResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Connect with `POST /api/v1/business/stripe-connect` instead.
This endpoint returns the business's Stripe Connect connection,
still creating a new Express account on Stripe if it has none, along with
the publishable key and the flags the mobile client uses to decide whether
to present onboarding or the management UI. Opening an account on a GET
leaves a new Express account behind every time a disconnected business
opens the screen, so once the app connects with POST this endpoint will
only read the existing connection.

A 409 with a message means a parallel connect raced this one and
its connection was disconnected meanwhile: ask the owner to try again.

A 403 with a message means 51Eat hasn't approved the business yet, or
hasn't approved it to sell; nothing is opened on Stripe until it has.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stripeConnect.status({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StatusStripeConnectRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StripeConnectClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stripeConnect.<a href="/src/api/resources/business/resources/stripeConnect/client/Client.ts">connect</a>({ ...params }) -> FiveOneEat.ConnectStripeConnectResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Opens a new Express account on Stripe for the business when it
has no live connection (none yet, or it was disconnected), and returns
the connection in the same shape as the status endpoint. A business that
is already connected gets its existing connection back, with its status
refreshed from Stripe. Call this when the owner chooses to connect, then
request an account session for onboarding.

A 409 with a message means a parallel connect raced this one and
its connection was disconnected meanwhile: ask the owner to try again.

A 403 with a message means 51Eat hasn't approved the business yet, or
hasn't approved it to sell; nothing is opened on Stripe until it has.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stripeConnect.connect({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ConnectStripeConnectRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StripeConnectClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stripeConnect.<a href="/src/api/resources/business/resources/stripeConnect/client/Client.ts">disconnect</a>({ ...params }) -> FiveOneEat.DisconnectStripeConnectResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deauthorizes the business's StripeConnection; the row stays as history.
The Stripe account itself is not deleted. Connecting again opens a new
account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stripeConnect.disconnect({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DisconnectStripeConnectRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StripeConnectClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stripeConnect.<a href="/src/api/resources/business/resources/stripeConnect/client/Client.ts">createAccountSession</a>({ ...params }) -> FiveOneEat.CreateAccountSessionStripeConnectResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The request body specifies which embedded components to enable on the
session. Use `account_onboarding` during onboarding and any of the
management components (payments, payouts, balances, documents,
account_management, notification_banner, tax_settings, tax_registrations)
after the connected account has submitted their details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stripeConnect.createAccountSession({
    business: "business",
    components: [{
            enabled: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.CreateAccountSessionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StripeConnectClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.stripeConnect.<a href="/src/api/resources/business/resources/stripeConnect/client/Client.ts">refresh</a>({ ...params }) -> FiveOneEat.RefreshStripeConnectResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pulls the latest account data from Stripe and updates the local
`stripe_connections` record. Provided as a belt-and-suspenders option
alongside the `account.updated` webhook so mobile clients can guarantee
freshness immediately after returning from an onboarding flow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.stripeConnect.refresh({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.RefreshStripeConnectRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StripeConnectClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Cuisines
<details><summary><code>client.business.cuisines.<a href="/src/api/resources/business/resources/cuisines/client/Client.ts">list</a>() -> FiveOneEat.ListCuisinesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all cuisines, ordered alphabetically. Use these IDs to
populate the `cuisine_ids` field when updating a business profile.
Any signed-in account can call it, with either app's token, so onboarding
can offer it before the person is on a business team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.cuisines.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CuisinesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Certifications
<details><summary><code>client.business.certifications.<a href="/src/api/resources/business/resources/certifications/client/Client.ts">list</a>() -> FiveOneEat.ListCertificationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all certifications, ordered alphabetically. Use these IDs
to populate the `certification_ids` field when updating a business profile.
Any signed-in account can call it, with either app's token, so onboarding
can offer it before the person is on a business team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.certifications.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CertificationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Categories
<details><summary><code>client.business.categories.<a href="/src/api/resources/business/resources/categories/client/Client.ts">list</a>() -> FiveOneEat.ListCategoriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all business categories, ordered by sort order and name.
Use these IDs to populate the `category_ids` field when creating or updating a business.
Any signed-in account can call it, with either app's token, so onboarding
can offer it before the person is on a business team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.categories.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CategoriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Allergens
<details><summary><code>client.business.allergens.<a href="/src/api/resources/business/resources/allergens/client/Client.ts">list</a>() -> FiveOneEat.ListAllergensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all allergens, ordered alphabetically. Use these UUIDs
in the `allergens` array when creating or updating a menu item.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.allergens.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AllergensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Team
<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetTeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Everyone on the business's team (owner first), the pending invitations, and the
roles the signed-in user may invite. The owner and Managers only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">invite</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Emails an invitation that lasts 14 days and replaces any pending one to the same
email. The owner invites Managers and Staff, a Manager invites Staff.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.invite({
    business: "business",
    email: "email",
    role: "owner"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.InviteTeamMemberRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">resendInvitation</a>({ ...params }) -> FiveOneEat.ResendInvitationTeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Emails a new link, which replaces the old one, and gives it another 14 days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.resendInvitation({
    business: "business",
    invitation: "invitation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ResendInvitationTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">revokeInvitation</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.revokeInvitation({
    business: "business",
    invitation: "invitation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.RevokeInvitationTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">updateMember</a>({ ...params }) -> FiveOneEat.UpdateMemberTeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Between Manager and Staff. The owner changes either, a Manager changes Staff only,
and the owner's role never changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.updateMember({
    business: "business",
    membership: "membership",
    role: "owner"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateTeamMemberRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.team.<a href="/src/api/resources/business/resources/team/client/Client.ts">removeMember</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The owner removes Managers and Staff, a Manager removes Staff, and anyone but the
owner can remove themselves to leave. Their access ends at once.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.team.removeMember({
    business: "business",
    membership: "membership"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.RemoveMemberTeamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TeamClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business TemporaryLocations
<details><summary><code>client.business.temporaryLocations.<a href="/src/api/resources/business/resources/temporaryLocations/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListTemporaryLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The next date of each series, and nothing cancelled or archived.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.temporaryLocations.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.ListTemporaryLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryLocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.temporaryLocations.<a href="/src/api/resources/business/resources/temporaryLocations/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateTemporaryLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.temporaryLocations.create({
    business: "business",
    title: "title",
    starts_at: "2024-01-15T09:30:00Z",
    ends_at: "2024-01-15T09:30:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.StoreTemporaryLocationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryLocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.temporaryLocations.<a href="/src/api/resources/business/resources/temporaryLocations/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetTemporaryLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.temporaryLocations.get({
    business: "business",
    temporaryLocation: "temporaryLocation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.GetTemporaryLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryLocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.temporaryLocations.<a href="/src/api/resources/business/resources/temporaryLocations/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateTemporaryLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fields left out stay as they are. A pop-up with open orders keeps its
address and dates (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.temporaryLocations.update({
    business: "business",
    temporaryLocation: "temporaryLocation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.UpdateTemporaryLocationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryLocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.temporaryLocations.<a href="/src/api/resources/business/resources/temporaryLocations/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteTemporaryLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A pop-up with orders can only be archived (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.temporaryLocations.delete({
    business: "business",
    temporaryLocation: "temporaryLocation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.DeleteTemporaryLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryLocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Auth Tokens
<details><summary><code>client.business.auth.tokens.<a href="/src/api/resources/business/resources/auth/resources/tokens/client/Client.ts">list</a>() -> FiveOneEat.ListTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all API tokens for the authenticated business user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.tokens.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.auth.tokens.<a href="/src/api/resources/business/resources/auth/resources/tokens/client/Client.ts">revoke</a>({ ...params }) -> FiveOneEat.RevokeTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a specific API token by its ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.auth.tokens.revoke({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.auth.RevokeTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Bulletins Comments
<details><summary><code>client.business.bulletins.comments.<a href="/src/api/resources/business/resources/bulletins/resources/comments/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListCommentsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.comments.list({
    business: "business",
    bulletin: "bulletin"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.bulletins.ListCommentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.bulletins.comments.<a href="/src/api/resources/business/resources/bulletins/resources/comments/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Omit `parent_id` for a top-level comment. Set `parent_id` to a top-level
comment's id to post a one-level reply (replies to replies are not allowed).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.bulletins.comments.create({
    business: "business",
    bulletin: "bulletin",
    body: "body"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.bulletins.StoreBulletinCommentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Bundles
<details><summary><code>client.business.commerce.bundles.<a href="/src/api/resources/business/resources/commerce/resources/bundles/client/Client.ts">setComponents</a>({ ...params }) -> FiveOneEat.SetComponentsBundlesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the bundle's items with `components`, and takes the packaging
answer again. Its price is the product option's, set as for any
option.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.bundles.setComponents({
    business: "business",
    product: "product",
    components: [{
            variant_id: "variant_id",
            quantity: 1.1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetBundleComponentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BundlesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.bundles.<a href="/src/api/resources/business/resources/commerce/resources/bundles/client/Client.ts">getOptions</a>({ ...params }) -> FiveOneEat.GetOptionsBundlesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The items a bundle can hold, the most it holds, whether bundles are
switched on for the business, and the approved words for the form: the
packaging question and the help beside it. Show the words as written.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.bundles.getOptions({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetOptionsBundlesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BundlesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.bundles.<a href="/src/api/resources/business/resources/commerce/resources/bundles/client/Client.ts">previewTax</a>({ ...params }) -> FiveOneEat.PreviewTaxBundlesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Which tax code the whole bundle goes under, and why, for the items so
far and the packaging answer. Nothing is saved. The code is worked out
from the items every time the bundle is sold, so the preview is what
checkout will use. Refused with 422 on `components` while the business
doesn't offer bundles (`GET /bundles/options` answers `offered: false`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.bundles.previewTax({
    business: "business",
    components: [{
            variant_id: "variant_id"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.PreviewBundleTaxRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BundlesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.bundles.<a href="/src/api/resources/business/resources/commerce/resources/bundles/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateBundlesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201 with the product as `GET /products/{product}` shows it,
with its `bundle` parts and tax code. It's one product with one option
at `price` for the whole bundle. The tax code isn't sent: it's worked
out from the items, and `packaged` (yes: a basket, tin or reusable
container, or a platter) makes the whole bundle taxable.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.bundles.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name",
    price: 1.1,
    components: [{
            variant_id: "variant_id",
            quantity: 1.1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreBundleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BundlesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce ProductCategories
<details><summary><code>client.business.commerce.productCategories.<a href="/src/api/resources/business/resources/commerce/resources/productCategories/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListProductCategoriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

In their order, flat (a child names its parent in `parent_id`), each
with `products_count`, the products filed directly under it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productCategories.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListProductCategoriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductCategoriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productCategories.<a href="/src/api/resources/business/resources/commerce/resources/productCategories/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateProductCategoriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productCategories.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreProductCategoryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductCategoriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productCategories.<a href="/src/api/resources/business/resources/commerce/resources/productCategories/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateProductCategoriesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productCategories.update({
    business: "business",
    productCategory: "productCategory",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateProductCategoryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductCategoriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productCategories.<a href="/src/api/resources/business/resources/commerce/resources/productCategories/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its children become top-level categories and keep their products. Only
the products filed directly in it are left uncategorised.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productCategories.delete({
    business: "business",
    productCategory: "productCategory"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeleteProductCategoriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductCategoriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Discounts
<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Those it hasn't archived first, newest first, then the archived ones.
Each carries `uses`, `target_count` and its `status`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListDiscountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201. Money is in dollars and the percentage in percent. A
`code` makes it a code buyers enter; without one it applies by itself
when it is the best discount for the order. At most one discount
applies to an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name",
    type: "percent",
    applies_to: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreDiscountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">getFormOptions</a>({ ...params }) -> FiveOneEat.GetFormOptionsDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The business's products and categories to limit a discount to, its
events and their ticket types when it has discounts on tickets, and the
clock its dates are read on.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.getFormOptions({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetFormOptionsDiscountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With the products, categories, events or ticket types it is limited to, as `product_ids`,
`category_ids`, `event_ids` and `ticket_type_ids`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.get({
    business: "business",
    discount: "discount"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetDiscountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send the whole discount again, as the web form does. A buyer who was
shown a total before the change is asked to check the new one at Pay.
403 for an archived discount.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.update({
    business: "business",
    discount: "discount",
    name: "name",
    type: "percent",
    applies_to: "order",
    channels: ["online"],
    is_active: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateDiscountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.discounts.<a href="/src/api/resources/business/resources/commerce/resources/discounts/client/Client.ts">archive</a>({ ...params }) -> FiveOneEat.ArchiveDiscountsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Buyers can't use it any more and its code is free again. Orders that
used it keep their record of it. Archiving an archived discount changes
nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.discounts.archive({
    business: "business",
    discount: "discount"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ArchiveDiscountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Locations
<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every store and stand of the business, main store first and then by
name, including ones switched off, blocked by the plan or archived.
Each carries why it can't sell yet (`blocker`) and its open pickup
orders still to come (`affected_orders`), the same as the web's list.
`can_add_store` says whether the plan has room for another store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201. `kind` is `store` or `stand`. A store the owner's plan
doesn't cover is refused with a form error on `kind`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    kind: "store",
    name: "name",
    address: "address",
    city: "city",
    state: "state",
    zipcode: "zipcode",
    country: "country"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreLocationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">getProducts</a>({ ...params }) -> FiveOneEat.GetProductsLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every product of the business, by name, and the IDs of those sold here
(`selected`): online, for pickup, at a store; in person at a stand
(`channel`). `location.sells_this_way` is false while the location
doesn't sell that way at all, and nothing can be added there.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.getProducts({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetProductsLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">setProducts</a>({ ...params }) -> FiveOneEat.SetProductsLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sells exactly `product_ids` here, the way the location sells; an empty
list takes them all off. Each product's other stores and stands stay
as they are. Saving replaces what is there, so a retry is safe.
`active: true` switches the location on before adding, `active: false`
off after taking off. A product added where the location can't sell it
(switched off, archived, or not taking pickup orders or selling in
person) is refused with a form error on `availability`, and one that
isn't the business's on `product_ids.*`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.setProducts({
    business: "business",
    location: "location",
    product_ids: ["product_ids"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetLocationProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.get({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The main store saves only its `name`: its address and phone are the
business's, and any of those sent for it are ignored. An extra store or
a stand needs its address, city, state and zipcode as well (422 on the
one missing), and keeps every field it is sent as its new value, so
send the whole form. Every location is on New York time, so a
`timezone` is ignored.
`CommerceRequestBodiesDocumentedTest` keeps the fields below in step
with `StoreLocationRequest::detailRules()`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.update({
    business: "business",
    location: "location",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">delete</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only one that never sold anything and holds no stock: otherwise 409,
and it is archived instead. The main store can't be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.delete({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeleteLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">setActive</a>({ ...params }) -> FiveOneEat.SetActiveLocationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.setActive({
    business: "business",
    location: "location",
    active: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetLocationActiveRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">archive</a>({ ...params }) -> FiveOneEat.ArchiveLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Hides it and stops it taking orders, keeping its history and freeing
its name and, for a store, its place in the plan's limit. The main
store can't be archived.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.archive({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ArchiveLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">flyer</a>({ ...params }) -> FiveOneEat.FlyerLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A download link that works for a few minutes. `url` is null while the
flyer is still being generated. Only a stand has a flyer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.flyer({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.FlyerLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">offerMainStoreProducts</a>({ ...params }) -> FiveOneEat.OfferMainStoreProductsLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Offers, for pickup, every product the main store offers; those already
offered are left as they are. Only an extra store takes products this
way. `added` is how many it added, so a second call adds none.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.offerMainStoreProducts({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.OfferMainStoreProductsLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">getPickup</a>({ ...params }) -> FiveOneEat.GetPickupLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its pickup settings, weekly windows with slot capacity and date
exceptions, and whether the plan lets it take pickup orders
(`can_offer_pickup`: a stand's pickup can be held back for Pro).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.getPickup({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetPickupLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">updatePickup</a>({ ...params }) -> FiveOneEat.UpdatePickupLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the whole schedule. A window never runs past midnight and
two windows on a day can't overlap. Turning pickup on at a stand on a
Free plan is refused with a form error on `offers_pickup`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.updatePickup({
    business: "business",
    location: "location",
    offers_pickup: true,
    preparation_minutes: 1,
    pickup_slot_minutes: 1,
    windows: [{
            day_of_week: 1,
            opens_at: "opens_at",
            closes_at: "closes_at"
        }],
    exceptions: [{
            starts_on: "starts_on",
            is_closed: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdatePickupScheduleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">previewPickupAffectedOrders</a>({ ...params }) -> FiveOneEat.PreviewPickupAffectedOrdersLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send the schedule you are about to save. The answer lists the open
pickup orders it would leave outside its windows, so the owner can
contact those buyers or cancel the orders first. It changes nothing,
and so, unlike the writes, takes no `Idempotency-Key`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.previewPickupAffectedOrders({
    business: "business",
    location: "location",
    offers_pickup: true,
    preparation_minutes: 1,
    pickup_slot_minutes: 1,
    windows: [{
            day_of_week: 1,
            opens_at: "opens_at",
            closes_at: "closes_at"
        }],
    exceptions: [{
            starts_on: "starts_on",
            is_closed: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.PreviewPickupScheduleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">getHours</a>({ ...params }) -> FiveOneEat.GetHoursLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its weekly slots and exceptions, and whether it is open now. The main
store and stands answer 404: the main store's hours are the business
hours.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.getHours({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetHoursLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.locations.<a href="/src/api/resources/business/resources/commerce/resources/locations/client/Client.ts">updateHours</a>({ ...params }) -> FiveOneEat.UpdateHoursLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the whole schedule, with the business hours' rules: a slot
may close after midnight, and two slots on a day can't overlap. Send
every slot and exception to keep; none to clear them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.locations.updateHours({
    business: "business",
    location: "location",
    slots: [{
            day_of_week: 1,
            opens_at: "opens_at",
            closes_at: "closes_at"
        }],
    exceptions: [{
            starts_on: "starts_on",
            is_closed: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateOpeningHoursRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Orders
<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The business's orders, newest first, 25 to a page: `open`, `completed`,
`cancelled` and `no_show` ones. An order still waiting on its payment,
or whose payment never went through, isn't listed. Each order carries
its store, the copy made when it was placed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With its store, buyer, lines (ordered, handed over, cancelled, still
open and refunded), payments and event log. A 404 for an order that
isn't listed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.get({
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">markReady</a>({ ...params }) -> FiveOneEat.MarkReadyOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only an open pickup order that isn't ready yet. The buyer is told.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.markReady({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.MarkReadyOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">markPickedUp</a>({ ...params }) -> FiveOneEat.MarkPickedUpOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send `lines` (the quantity collected, by order line ID) for a partial
pickup, or nothing for everything still open. The order is `completed`
once nothing is left.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.markPickedUp({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.PickUpOrderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">cancel</a>({ ...params }) -> FiveOneEat.CancelOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send `lines` to cancel some, or nothing for everything still open. A
line already handed over can't be cancelled. Paid lines are refunded
in the same step, with 51Eat's fee share back, unless the buyer has
disputed the payment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.cancel({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order",
    reason: "business_cancelled"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.CancelOrderLinesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">markNoShow</a>({ ...params }) -> FiveOneEat.MarkNoShowOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only once the pickup slot has ended (`pickup.ends_at`). What is still
open is cancelled and its stock returned. Nothing is refunded: refund
part or all of it, or keep the payment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.markNoShow({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.MarkNoShowOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">keepPayment</a>({ ...params }) -> FiveOneEat.KeepPaymentOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The business keeps the money rather than refund it. It's recorded as a
`payment_kept` event; no money moves, and a refund is still possible
later. Doing it twice changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.keepPayment({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.KeepPaymentOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.orders.<a href="/src/api/resources/business/resources/commerce/resources/orders/client/Client.ts">refund</a>({ ...params }) -> FiveOneEat.RefundOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A quantity of each line to refund, why, and per line a store to put the
returned units back on hand. For `oversell`, `business_cancelled`,
`unavailable` and `platform_error` the buyer gets 51Eat's fee share
back too; for `changed_mind`, `no_show` and `other` 51Eat keeps it.
Nothing can be refunded while the payment is disputed.

A retry with the same `Idempotency-Key` returns the refund already
made, with the same status, and never refunds twice. After a 502
(`refund_failed`) the same key answers 502 again, so to try again send a
new `Idempotency-Key`. After a 409 (`refund_unconfirmed`) don't refund
again: the refund finishes on its own, and the same key returns it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.orders.refund({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    order: "order",
    reason: "oversell"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.RefundOrderLinesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Products
<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Newest first, 20 a page, each with its default option and category.
`search` keeps those whose name contains it, any case; `location`
those offered at that store or stand, either way of buying (ignored
unless it's one of the business's unarchived locations); `category`
those filed in that category.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201 with the product as `GET /products/{product}` shows it. It
starts with one option, the default: `price` prices it, and `compare_at_price`,
`unit`, `quantity_step` and `starting_stock` need a price. Without a
price the option starts unpriced. Refused with a form error on
`payments` until the business can take payments, and on `is_active`
when it would go on sale before 51Eat approves the business to sell.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name",
    tax_code: "tax_code"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreProductRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With its unarchived options in order, each with its stock at every
location, where it's offered (`availability`), its category, photos
and tax code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.get({
    business: "business",
    product: "product"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Saves its details. `availability`, when sent, replaces where it's
offered; left out, that stays as it is.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.update({
    business: "business",
    product: "product",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateProductRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Archives it, so its orders keep it. It leaves the list and every store
and stand.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.delete({
    business: "business",
    product: "product"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeleteProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.products.<a href="/src/api/resources/business/resources/commerce/resources/products/client/Client.ts">setRecurringOffer</a>({ ...params }) -> FiveOneEat.SetRecurringOfferProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lets buyers subscribe to the product for pickup every 1, 2 or 4 weeks,
with an optional subscriber discount of up to 20%, each delivery
charged `cutoff_hours` before pickup. Creates the offer or changes it;
`is_active` false stops new signups. Changes reach new subscribers
only. 201 when it creates the offer, 200 when it changes it. 404 while subscriptions aren't open to the business; 422 without
Pro.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.products.setRecurringOffer({
    business: "business",
    product: "product",
    frequencies: [1],
    cutoff_hours: 1,
    is_active: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetRecurringOfferRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Catalog
<details><summary><code>client.business.commerce.catalog.<a href="/src/api/resources/business/resources/commerce/resources/catalog/client/Client.ts">getOptions</a>({ ...params }) -> FiveOneEat.GetOptionsCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The units an option is sold in (weight units only for a business that
sells by weight, from a build that understands them), the tax codes the business's products
may use (a restaurant seller's are food and drink, with
`prepared_food_tax_code` as the default; everyone else's are general
goods), its categories and unarchived locations, and whether it can
sell, take payments and put a product on sale (`readiness`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.catalog.getOptions({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetOptionsCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Variants
<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its unarchived options in their order, each with its stock at every
location, as `GET /products/{product}` shows them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.list({
    business: "business",
    product: "product"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListVariantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201. It counts its stock unless `tracks_inventory` is false,
starting from `starting_stock` at the locations that hold stock.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    product: "product",
    name: "name",
    price: 1.1,
    unit: "each",
    quantity_step: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreVariantRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

`stock_locations` is each store and stand that counts stock, the main
store first, then stores, then stands, with this option's stock there
(`level` is null where it has never been counted). `locked` is true
once stock or orders count in its unit, so the unit can't change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.get({
    business: "business",
    product: "product",
    variant: "variant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetVariantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Its unit can't change once stock or orders count in it: a form error
on `unit`. Left out, `tracks_inventory` and `allow_backorder` stay as
they are.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.update({
    business: "business",
    product: "product",
    variant: "variant",
    name: "name",
    price: 1.1,
    unit: "each",
    quantity_step: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateVariantRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only one that isn't the default and has no stock or orders: otherwise
a form error on `variant`, and it can only be archived.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.delete({
    business: "business",
    product: "product",
    variant: "variant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeleteVariantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">setPrice</a>({ ...params }) -> FiveOneEat.SetPriceVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Just its price and "was" price, in dollars and cents.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.setPrice({
    business: "business",
    product: "product",
    variant: "variant",
    price: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetVariantPriceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.variants.<a href="/src/api/resources/business/resources/commerce/resources/variants/client/Client.ts">archive</a>({ ...params }) -> FiveOneEat.ArchiveVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Takes it off sale, keeping its stock and order history. When it was
the default, the next option becomes the default. The product's last
option can't be archived: a form error on `variant`; remove the
product instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.variants.archive({
    business: "business",
    product: "product",
    variant: "variant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ArchiveVariantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariantsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce ProductImages
<details><summary><code>client.business.commerce.productImages.<a href="/src/api/resources/business/resources/commerce/resources/productImages/client/Client.ts">upload</a>({ ...params }) -> FiveOneEat.UploadProductImagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Multipart, with the photo in `image` (up to 10 MB) and optional
`alt_text`. Answers 201. It goes after the product's other photos.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productImages.upload({
    image: fs.createReadStream("/path/to/your/file"),
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    product: "product"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StoreProductImageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productImages.<a href="/src/api/resources/business/resources/commerce/resources/productImages/client/Client.ts">reorder</a>({ ...params }) -> FiveOneEat.ReorderProductImagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets each listed photo's `sort_order`; the first is the product's main
photo. A listed photo of another product is left alone. Answers with
all the product's photos in their new order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productImages.reorder({
    business: "business",
    product: "product",
    images: [{
            id: "id",
            sort_order: 1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ReorderProductImagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productImages.<a href="/src/api/resources/business/resources/commerce/resources/productImages/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateProductImagesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productImages.update({
    business: "business",
    product: "product",
    image: "image"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateProductImageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.productImages.<a href="/src/api/resources/business/resources/commerce/resources/productImages/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.productImages.delete({
    business: "business",
    product: "product",
    image: "image"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeleteProductImagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Selling
<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Selling on or off, why it can't sell yet (`blocker`, which leaves out
the switch and the seller terms, since `seller_terms` answers those),
the seller terms it is on and whether a newer version is due, how many
stores and stands sell, and where 51Eat's approval stands.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetSellingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Switching it on doesn't let the business sell until it has accepted the
current seller terms, is approved and has payments set up: `blocker` and
`seller_terms.due` still say what is left.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.update({
    business: "business",
    enabled: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateSellingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">updateTips</a>({ ...params }) -> FiveOneEat.UpdateTipsSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Whether buyers can add a tip to an online pickup order, off until the
owner opts in. The tip is the buyer's choice, all of it the business's,
and outside 51Eat's fee. Turning it on is refused (422 on `accepts_tips`)
until tips are switched on for the business; turning it off always works.
`tips` in the answer says where it stands.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.updateTips({
    business: "business",
    accepts_tips: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdateTipsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">getSellerTerms</a>({ ...params }) -> FiveOneEat.GetSellerTermsSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The current version with its text as safe HTML, and whether the
business has accepted it. 404 before 51Eat publishes the first version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.getSellerTerms({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetSellerTermsSellingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">acceptSellerTerms</a>({ ...params }) -> FiveOneEat.AcceptSellerTermsSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send the `id` of the version the owner read as `version_id`. Only the
owner can accept, the IP address is recorded, and a version that isn't
the current one is refused with 422 on `version_id`. Accepting the
version the business is already on changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.acceptSellerTerms({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    version_id: "version_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.AcceptSellerTermsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.selling.<a href="/src/api/resources/business/resources/commerce/resources/selling/client/Client.ts">requestApproval</a>({ ...params }) -> FiveOneEat.RequestApprovalSellingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

`sells_prepared_food` is only a hint for the admin who decides. Asking
again changes nothing and tells nobody twice; a business 51Eat turned
down can't ask again, and neither can one whose page 51Eat hasn't
approved yet (`review` on the business isn't `approved`): both are a
422 on `selling_approval`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.selling.requestApproval({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    sells_prepared_food: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.RequestSellingApprovalRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SellingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Stock
<details><summary><code>client.business.commerce.stock.<a href="/src/api/resources/business/resources/commerce/resources/stock/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListStockResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Each option the business counts, alphabetically by product, 100 to a
page: on hand, committed, available, and whether a recount is needed.
An option nobody has counted here reads as zero.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.stock.list({
    business: "business",
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListStockRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StockClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.stock.<a href="/src/api/resources/business/resources/commerce/resources/stock/client/Client.ts">adjust</a>({ ...params }) -> FiveOneEat.AdjustStockResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send `count` (what's on the shelf now; it clears the recount flag) or
`delta` (whole items added or taken away), never both, and an optional
`note`. The option must count its stock, and the location must keep
stock and not be archived.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.stock.adjust({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    location: "location",
    variant: "variant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.AdjustLocationStockRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StockClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce PopUps
<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every one-off pop-up and every date of every recurring series that
isn't archived, 50 to a page. `timing=upcoming` (the default) is the
ones that haven't ended, soonest first; `past` the ones that have,
latest first. Cancelled ones stay, marked, so their orders can still
be refunded or moved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreatePopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 201. `starts_at` and `ends_at` are in the business's time zone
unless they carry an offset. Its followers are told. A pop-up holds no
stock and takes no orders until you turn on its pre-orders.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.create({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name",
    country: "country",
    starts_at: "2024-01-15T09:30:00Z",
    ends_at: "2024-01-15T09:30:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StorePopUpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">getUsualHours</a>({ ...params }) -> FiveOneEat.GetUsualHoursPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For "Use my usual hours" on the pop-up form: the business's weekly
schedule in the same shape as a pop-up's `hours`, the value the web's
form fills in. Nothing is saved. Every day is listed, closed ones with
null times.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.getUsualHours({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetUsualHoursPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">listSeries</a>({ ...params }) -> FiveOneEat.ListSeriesPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The series that haven't ended, the one ending first at the top, each
with how many dates are still to come and when the next starts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.listSeries({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListSeriesPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">createSeries</a>({ ...params }) -> FiveOneEat.CreateSeriesPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every date is made now, one for each chosen weekday from `starts_on` to
`ends_on` (at most 6 months out), from `start_time` to `end_time`;
dates that already ended aren't made. Answers 201 with the dates made
in `created`. Followers get one notice about the series, not one per
date. 422 when no date is left to hold.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.createSeries({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    name: "name",
    country: "country",
    weekdays: [1],
    starts_on: "2023-01-15",
    ends_on: "2023-01-15",
    start_time: "start_time",
    end_time: "end_time"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.StorePopUpSeriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">getSeries</a>({ ...params }) -> FiveOneEat.GetSeriesPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With its dates that haven't ended, soonest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.getSeries({
    business: "business",
    popUpSeries: "popUpSeries"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetSeriesPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">updateSeries</a>({ ...params }) -> FiveOneEat.UpdateSeriesPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send the whole form. Only the dates that haven't started change, and
only the days the new schedule adds are made, so a date you archived or
edited on its own never comes back. A date with open orders keeps its
address and times, and takes the new name and notes: it comes back in
`kept`, to cancel or move. Dates the schedule no longer includes are
archived unless they have orders, and those come back in `kept` too.
Editing a series tells nobody.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.updateSeries({
    business: "business",
    popUpSeries: "popUpSeries",
    name: "name",
    country: "country",
    weekdays: [1],
    starts_on: "2023-01-15",
    ends_on: "2023-01-15",
    start_time: "start_time",
    end_time: "end_time"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdatePopUpSeriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">endSeries</a>({ ...params }) -> FiveOneEat.EndSeriesPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Archives the series and its dates that haven't started and have no
orders. Dates with orders stay, in `kept`, for you to cancel or move.
Dates that have started are left alone. Ending it again changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.endSeries({
    business: "business",
    popUpSeries: "popUpSeries"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.EndSeriesPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">setSeriesPreorders</a>({ ...params }) -> FiveOneEat.SetSeriesPreordersPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The same settings as a pop-up's, for the series and each of its dates
that hasn't started: each date's orders open 7 days before it and close
`cutoff_days_before` days before it (0 to 6) at `cutoff_time` in the
series' time zone. Dates made later take them too. A date with open
orders keeps its stock location and comes back in `kept` when the
change would move it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.setSeriesPreorders({
    business: "business",
    popUpSeries: "popUpSeries",
    offers_pickup: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetPopUpSeriesPreordersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With its address and hours, its pre-order settings, and whether buyers
can order from it now and what stops them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.get({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdatePopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send the whole form: every field is its new value. Editing a date of a
recurring series takes it out of the series. While it has open orders
its address and dates can't change (409): cancel it or move its orders.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.update({
    business: "business",
    popUp: "popUp",
    name: "name",
    country: "country",
    starts_at: "2024-01-15T09:30:00Z",
    ends_at: "2024-01-15T09:30:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.UpdatePopUpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">delete</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only one with no orders: otherwise 409, and it's archived instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.delete({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.DeletePopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">cancel</a>({ ...params }) -> FiveOneEat.CancelPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For the weather, a market closing that day, or anything else. It drops
out of every list, takes no new orders, and its orders can't be marked
no-shows. Answers with `affected_orders`: the paid orders still waiting
at it, which you then refund all at once (`refund-orders`) or move one
by one. Cancelling it again changes nothing and tells nobody.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.cancel({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.CancelPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">setPreorders</a>({ ...params }) -> FiveOneEat.SetPreordersPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Turns them on or off, or changes them. On, the pop-up takes pickup
orders in its pickup `windows` from the stock of one of your stores or
stands that keeps stock (`stock_location_id`), from 7 days before it
starts until `orders_close_at`. A pop-up with no products yet starts
with that store's online list. Saving them off keeps the placed orders.
They only take orders once 51Eat opens pre-orders and the plan is Pro:
`preorders.available`, `preorders.blocker` and `preorders.taking_orders`
say. Refused with form errors on the field at fault (422); the stock
location can't change while the pop-up has open orders (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.setPreorders({
    business: "business",
    popUp: "popUp",
    offers_pickup: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetPopUpPreordersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">getProducts</a>({ ...params }) -> FiveOneEat.GetProductsPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every product of the business, by name, and the IDs of those the
pop-up sells (`selected`). A 404 while pre-orders at pop-ups aren't
open on 51Eat (`preorders.available` is false).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.getProducts({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetProductsPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">setProducts</a>({ ...params }) -> FiveOneEat.SetProductsPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sells exactly `product_ids` here, a pop-up's own list that never
changes a product's stores or stands; an empty list takes them all off.
Saving replaces what is there, so a retry is safe. Products can only be
added while the pop-up takes pre-orders: otherwise a form error on
`availability` (422). A 404 while pre-orders at pop-ups aren't open
on 51Eat.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.setProducts({
    business: "business",
    popUp: "popUp",
    product_ids: ["product_ids"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.SetPopUpProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">refundOrders</a>({ ...params }) -> FiveOneEat.RefundOrdersPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Queues a full refund for each order still waiting at it, 51Eat's fee
included, and answers with how many (`queued`). Orders you moved away
are left alone. The pop-up has to be cancelled first (422).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.refundOrders({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.RefundOrdersPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">listOrders</a>({ ...params }) -> FiveOneEat.ListOrdersPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The paid orders still owed to the buyer, earliest pickup slot first, all
of them and not in pages: the ones you refund all at once once it's
cancelled, or move. Orders already picked up, refunded or moved away
aren't listed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.listOrders({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListOrdersPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">listMoveSlots</a>({ ...params }) -> FiveOneEat.ListMoveSlotsPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This pop-up and the other upcoming dates of its series at the same
street address that take stock from the same store or stand, each with
the slots at least 24 hours from now, full ones marked. Slots outside
the buyers' order window count: a seller can move an order after the
cutoff, but not with less than 24 hours' notice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.listMoveSlots({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListMoveSlotsPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">moveOrder</a>({ ...params }) -> FiveOneEat.MoveOrderPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

At the same pop-up, or another date of its series at the same address.
Anywhere else, refund it. The buyer is emailed and can cancel the moved
order for a full refund. Refused with a form error on `pickup_at` when
the slot doesn't exist, is full or is less than 24 hours away (the buyer
needs time to decide), the order isn't open, part of it was picked up,
or the date is elsewhere (422).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.moveOrder({
    business: "business",
    popUp: "popUp",
    order: "order",
    pickup_at: "2024-01-15T09:30:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.MovePopUpOrderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.popUps.<a href="/src/api/resources/business/resources/commerce/resources/popUps/client/Client.ts">getPackingList</a>({ ...params }) -> FiveOneEat.GetPackingListPopUpsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What to pack and who collects it on one local day (`date`, `Y-m-d`, the
day the pop-up starts when left out): each product's total still to
hand over, and each order with its buyer, slot and lines for checking
off with the picked-up endpoint. A moved order shows where and when it
is now. Cancelled orders are left out. Every call is tracked as a view.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.popUps.getPackingList({
    business: "business",
    popUp: "popUp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.GetPackingListPopUpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PopUpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Commerce Subscribers
<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The business's subscribers, active and paused first, 25 to a page, with
each one's product, status, next pickup and unpaid deliveries.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListSubscribersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">listOrders</a>({ ...params }) -> FiveOneEat.ListOrdersSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The subscribers' deliveries already charged and still to hand over:
ordinary open orders, soonest pickup first, 25 to a page. Pack, mark
ready, hand over and refund them with the order endpoints.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.listOrders({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListOrdersSubscribersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">listFailedDeliveries</a>({ ...params }) -> FiveOneEat.ListFailedDeliveriesSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deliveries of the last 60 days that were never charged because the
payment didn't go through, most recent pickup first, 25 to a page.
Nothing was charged and there is no order; the buyer was told to update
their card.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.listFailedDeliveries({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ListFailedDeliveriesSubscribersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">pause</a>({ ...params }) -> FiveOneEat.PauseSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Nothing is charged for the subscriber until you resume it, and each
delivery reaching its cutoff meanwhile is skipped. The buyer is told. 422
when it isn't active.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.pause({
    business: "business",
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.PauseSubscribersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">resume</a>({ ...params }) -> FiveOneEat.ResumeSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes a subscription you paused. The buyer is told. 422 when it
isn't paused, or the buyer or the system paused it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.resume({
    business: "business",
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.ResumeSubscribersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.commerce.subscribers.<a href="/src/api/resources/business/resources/commerce/resources/subscribers/client/Client.ts">end</a>({ ...params }) -> FiveOneEat.EndSubscribersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends it with notice by default: the buyer is told, deliveries go on as
agreed, and it ends 14 days later. With `immediately`, it ends now and
deliveries not yet charged are skipped; the buyer is told. 422 when it
is already stopped.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.commerce.subscribers.end({
    business: "business",
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.commerce.EndSubscriberRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscribersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Events TicketTypes
<details><summary><code>client.business.events.ticketTypes.<a href="/src/api/resources/business/resources/events/resources/ticketTypes/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListTicketTypesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.ticketTypes.list({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.ListTicketTypesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.ticketTypes.<a href="/src/api/resources/business/resources/events/resources/ticketTypes/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateTicketTypesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.ticketTypes.create({
    business: "business",
    event: "event",
    name: "name",
    price: 1.1,
    quantity_available: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.StoreTicketTypeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.ticketTypes.<a href="/src/api/resources/business/resources/events/resources/ticketTypes/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetTicketTypesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.ticketTypes.get({
    business: "business",
    ticketType: "ticketType"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.GetTicketTypesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.ticketTypes.<a href="/src/api/resources/business/resources/events/resources/ticketTypes/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateTicketTypesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.ticketTypes.update({
    business: "business",
    ticketType: "ticketType"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.UpdateTicketTypeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.ticketTypes.<a href="/src/api/resources/business/resources/events/resources/ticketTypes/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteTicketTypesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.ticketTypes.delete({
    business: "business",
    ticketType: "ticketType"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.DeleteTicketTypesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketTypesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Events Orders
<details><summary><code>client.business.events.orders.<a href="/src/api/resources/business/resources/events/resources/orders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists every ticket order of the event, newest first.
Accepts an optional `status` query param (`pending`, `paid`, `failed`, `refunded`, `partially_refunded`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.orders.list({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.ListOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.orders.<a href="/src/api/resources/business/resources/events/resources/orders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

An id from the list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.orders.get({
    business: "business",
    event: "event",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.GetOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.orders.<a href="/src/api/resources/business/resources/events/resources/orders/client/Client.ts">refund</a>({ ...params }) -> FiveOneEat.RefundOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refunds the tickets named in `ticket_ids`, which have to be on the order, and voids them: a
refunded ticket no longer checks in and its seat goes back on sale. `reason` is one of the
order's `ticket_refund.reasons`: `organizer_refund` or `did_not_attend` (51Eat keeps its
booking fee), or `event_changed` once the event moved materially after the order was placed
(the booking fee goes back too). `event_cancelled` can't be chosen: cancel the event instead.
Nothing can be refunded while the payment is disputed, or for money paid before the business
changed owner on 51Eat.

Does not refund a ticket that was checked in for `did_not_attend`; `organizer_refund` still can.

A retry with the same `Idempotency-Key` returns the refund already made, with the same
status, and never refunds twice. After a 502 (`refund_failed`) the same key answers 502
again, so to try again send a new `Idempotency-Key`. After a 409 (`refund_unconfirmed`) don't
refund again: the refund finishes on its own, and the same key returns it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.orders.refund({
    "Idempotency-Key": "Idempotency-Key",
    business: "business",
    event: "event",
    order: "order",
    body: {
        ticket_ids: ["ticket_ids"],
        reason: "organizer_refund"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.RefundOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.orders.<a href="/src/api/resources/business/resources/events/resources/orders/client/Client.ts">previewRefund</a>({ ...params }) -> FiveOneEat.PreviewRefundOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What refunding these tickets would give back, by the rules the refund itself uses, so the
app can show it before the business confirms: what the buyer gets (split into the tickets, their tax and
51Eat's booking fee with its tax), and what leaves the business's balance. Changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.orders.previewRefund({
    business: "business",
    event: "event",
    order: "order",
    body: {
        ticket_ids: ["ticket_ids"],
        reason: "organizer_refund"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.PreviewRefundOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Events CheckIn
<details><summary><code>client.business.events.checkIn.<a href="/src/api/resources/business/resources/events/resources/checkIn/client/Client.ts">lookup</a>({ ...params }) -> FiveOneEat.LookupCheckInResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Decodes the base64 QR payload and returns ticket details without performing check-in.
Accepts either a `ticket_id` or `ticket_number` inside the QR payload.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.checkIn.lookup({
    business: "business",
    event: "event",
    qr_data: "qr_data"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.LookupTicketRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckInClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.checkIn.<a href="/src/api/resources/business/resources/events/resources/checkIn/client/Client.ts">scan</a>({ ...params }) -> FiveOneEat.ScanCheckInResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Decodes the base64 QR payload, validates the ticket's current status, marks it as used,
and broadcasts the `ticket.checked-in` event via Pusher.

Returns `409` if the ticket has already been checked in, `400` for refunded or otherwise
invalid tickets.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.checkIn.scan({
    business: "business",
    event: "event",
    qr_data: "qr_data"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.ScanTicketRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckInClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.checkIn.<a href="/src/api/resources/business/resources/events/resources/checkIn/client/Client.ts">stats</a>({ ...params }) -> FiveOneEat.StatsCheckInResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns ticket counts and check-in rate for the event dashboard.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.checkIn.stats({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.StatsCheckInRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckInClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.events.checkIn.<a href="/src/api/resources/business/resources/events/resources/checkIn/client/Client.ts">recent</a>({ ...params }) -> FiveOneEat.RecentCheckInResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns checked-in tickets ordered by check-in time descending.
Accepts an optional `limit` query param (default `20`, max `100`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.events.checkIn.recent({
    business: "business",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.events.RecentCheckInRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckInClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Hours Exceptions
<details><summary><code>client.business.hours.exceptions.<a href="/src/api/resources/business/resources/hours/resources/exceptions/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateExceptionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.hours.exceptions.create({
    business: "business",
    starts_on: "2024-01-15T09:30:00Z",
    is_closed: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.hours.StoreBusinessHourExceptionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExceptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.hours.exceptions.<a href="/src/api/resources/business/resources/hours/resources/exceptions/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.hours.exceptions.delete({
    business: "business",
    exception: "exception"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.hours.DeleteExceptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExceptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.hours.exceptions.<a href="/src/api/resources/business/resources/hours/resources/exceptions/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateExceptionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.hours.exceptions.update({
    business: "business",
    exception: "exception",
    starts_on: "2024-01-15T09:30:00Z",
    is_closed: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.hours.UpdateBusinessHourExceptionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExceptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Markets Dues
<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the business owes at every market it sells at, for My markets. The
owner and Managers only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.ListDuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

`data` is null when the market has billed nothing and hasn't approved an
application. 404 for a market the business never applied to or sold at.
The owner and Managers only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.get({
    business: "business",
    market: "market"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.GetDuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">startPayment</a>({ ...params }) -> FiveOneEat.StartPaymentDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the payment and answers 201 with what Stripe's React Native SDK
needs to confirm it. The server works out the amount. It answers 422
with an `errors.payment` message to show, and charges nothing, when the
total isn't `expected_total_cents`, a payment is still processing,
nothing is owed or the market doesn't take online payments: read the
dues again before offering to pay.

The payment is on 51Eat's own Stripe account, so `stripe_account_id` is
null: use `publishable_key` with no `stripeAccountId`. The payment takes
only the `method` sent, and a bank account is always verified instantly.
Call confirm once the SDK finishes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.startPayment({
    business: "business",
    market: "market",
    scope: "due_now",
    method: "card",
    expected_total_cents: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.PayDuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">confirmPayment</a>({ ...params }) -> FiveOneEat.ConfirmPaymentDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call it when the SDK finishes, also when it reported an error, but not
when the person closed the sheet: the server asks Stripe what happened.
Safe to repeat. `outcome` says what to do, and `message` is a sentence
to show.

- `paid`: the payment is on the ledger.
- `processing`: a bank payment on its way. It counts as paid and usually clears in about 4 business days.
- `confirming`: Stripe didn't answer yet. Confirm again in a few seconds; don't start another payment.
- `failed`: nothing was charged. The person can pay again.
- `contact_market`: the charge doesn't match the payment. Don't offer to pay again; they should contact the market.

404 for another business's payment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.confirmPayment({
    business: "business",
    payment: "payment"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.ConfirmPaymentDuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">startAutopay</a>({ ...params }) -> FiveOneEat.StartAutopayDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The owner only. Answers 201 with what Stripe's React Native SDK needs to
save a card or bank account; nothing is charged now. Setting it up again
replaces the saved method. 422 with an `errors.autopay` message when the
market doesn't take online payments.

The setup is on 51Eat's own Stripe account, so `stripe_account_id` is
null: use `publishable_key` with no `stripeAccountId`. Send
`setup_intent_id` to confirm once the SDK finishes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.startAutopay({
    business: "business",
    market: "market",
    method: "card"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.StartAutopayRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">turnOffAutopay</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The owner or a Manager. Answers 204, also when it was already off.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.turnOffAutopay({
    business: "business",
    market: "market"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.TurnOffAutopayDuesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.markets.dues.<a href="/src/api/resources/business/resources/markets/resources/dues/client/Client.ts">confirmAutopay</a>({ ...params }) -> FiveOneEat.ConfirmAutopayDuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The owner only. Call it when the SDK finishes, also when it reported an
error, but not when the person closed the sheet: the server asks Stripe
what happened. `outcome` says what to do, and `message` is a sentence to
show.

- `on`: autopay is on.
- `confirming`: the method is saved and autopay turns on in a moment. Read the dues again in a few seconds.
- `failed`: autopay isn't on. The owner can start again.

404 for a setup of another business or market.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.markets.dues.confirmAutopay({
    business: "business",
    market: "market",
    setup_intent: "setup_intent"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.markets.ConfirmAutopayRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DuesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Menus Groups
<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListGroupsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.list({
    business: "business",
    menu: "menu"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.ListGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateGroupsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.create({
    business: "business",
    menu: "menu",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.StoreMenuGroupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetGroupsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.get({
    business: "business",
    menu: "menu",
    group: "group"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.GetGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateGroupsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.update({
    business: "business",
    menu: "menu",
    group: "group",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.UpdateMenuGroupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteGroupsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.delete({
    business: "business",
    menu: "menu",
    group: "group"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.DeleteGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.groups.<a href="/src/api/resources/business/resources/menus/resources/groups/client/Client.ts">reorder</a>({ ...params }) -> FiveOneEat.ReorderGroupsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Batch-update sort_order for groups. Groups not belonging to this menu are silently skipped.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.groups.reorder({
    business: "business",
    menu: "menu",
    groups: [{
            id: "id",
            sort_order: 1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.ReorderMenuGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Menus Items
<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListItemsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.list({
    business: "business",
    menu: "menu"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.ListItemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateItemsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.create({
    business: "business",
    menu: "menu",
    name: "name",
    price: 1.1,
    menu_group_id: "menu_group_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.StoreMenuItemRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetItemsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.get({
    business: "business",
    menu: "menu",
    item: "item"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.GetItemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateItemsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.update({
    business: "business",
    menu: "menu",
    item: "item",
    name: "name",
    price: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.UpdateMenuItemRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteItemsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.delete({
    business: "business",
    menu: "menu",
    item: "item"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.DeleteItemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">reorder</a>({ ...params }) -> FiveOneEat.ReorderItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Batch-update sort_order for items. Items not belonging to this group are silently skipped.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.reorder({
    business: "business",
    group: "group",
    items: [{
            id: "id",
            sort_order: 1
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.ReorderMenuItemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.<a href="/src/api/resources/business/resources/menus/resources/items/client/Client.ts">move</a>({ ...params }) -> FiveOneEat.MoveItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves the item to the target group at the specified sort order, shifting existing items to make room.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.move({
    business: "business",
    item: "item",
    target_group_id: "target_group_id",
    new_sort_order: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.MoveMenuItemRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Menus Items Variations
<details><summary><code>client.business.menus.items.variations.<a href="/src/api/resources/business/resources/menus/resources/items/resources/variations/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListVariationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.variations.list({
    business: "business",
    menuItem: "menuItem"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.ListVariationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.variations.<a href="/src/api/resources/business/resources/menus/resources/items/resources/variations/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateVariationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.variations.create({
    business: "business",
    menuItem: "menuItem",
    name: "name",
    price: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.StoreMenuItemVariationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.variations.<a href="/src/api/resources/business/resources/menus/resources/items/resources/variations/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateVariationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.variations.update({
    business: "business",
    variation: "variation",
    name: "name",
    price: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.UpdateMenuItemVariationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.variations.<a href="/src/api/resources/business/resources/menus/resources/items/resources/variations/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteVariationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.variations.delete({
    business: "business",
    variation: "variation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.DeleteVariationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VariationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Menus Items Modifiers
<details><summary><code>client.business.menus.items.modifiers.<a href="/src/api/resources/business/resources/menus/resources/items/resources/modifiers/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListModifiersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.modifiers.list({
    business: "business",
    menuItem: "menuItem"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.ListModifiersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModifiersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.modifiers.<a href="/src/api/resources/business/resources/menus/resources/items/resources/modifiers/client/Client.ts">attach</a>({ ...params }) -> FiveOneEat.AttachModifiersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the modifier if it does not already exist (matched by name), then attaches it to the item.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.modifiers.attach({
    business: "business",
    menuItem: "menuItem",
    name: "name",
    price: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.StoreMenuItemModifierRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModifiersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.menus.items.modifiers.<a href="/src/api/resources/business/resources/menus/resources/items/resources/modifiers/client/Client.ts">detach</a>({ ...params }) -> FiveOneEat.DetachModifiersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the association between the modifier and the item. The modifier itself is not deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.menus.items.modifiers.detach({
    business: "business",
    menuItem: "menuItem",
    modifier: "modifier"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.menus.items.DetachModifiersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModifiersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Messaging Conversations
<details><summary><code>client.business.messaging.conversations.<a href="/src/api/resources/business/resources/messaging/resources/conversations/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of all conversations for the authenticated business,
ordered by the most recent message first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.conversations.list({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.ListConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.messaging.conversations.<a href="/src/api/resources/business/resources/messaging/resources/conversations/client/Client.ts">search</a>({ ...params }) -> FiveOneEat.SearchConversationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.conversations.search({
    business: "business",
    q: "q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.SearchConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.messaging.conversations.<a href="/src/api/resources/business/resources/messaging/resources/conversations/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific conversation including the customer information
and the latest message.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.conversations.get({
    business: "business",
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.GetConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Messaging Messages
<details><summary><code>client.business.messaging.messages.<a href="/src/api/resources/business/resources/messaging/resources/messages/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of all messages in a specific conversation,
ordered by creation time (oldest first).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.messages.list({
    business: "business",
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.ListMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.messaging.messages.<a href="/src/api/resources/business/resources/messaging/resources/messages/client/Client.ts">send</a>({ ...params }) -> FiveOneEat.SendMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a new message to a specific conversation as the business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.messages.send({
    business: "business",
    conversation: "550e8400-e29b-41d4-a716-446655440000",
    content: "content"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.StoreMessageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.messaging.messages.<a href="/src/api/resources/business/resources/messaging/resources/messages/client/Client.ts">markAsRead</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mark all messages from the customer as read by the business user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.messages.markAsRead({
    business: "business",
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.MarkAsReadMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.messaging.messages.<a href="/src/api/resources/business/resources/messaging/resources/messages/client/Client.ts">unreadCount</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the count of unread messages from the customer in a specific conversation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.messaging.messages.unreadCount({
    business: "business",
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.messaging.UnreadCountMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Profile Logo
<details><summary><code>client.business.profile.logo.<a href="/src/api/resources/business/resources/profile/resources/logo/client/Client.ts">upload</a>({ ...params }) -> FiveOneEat.UploadLogoResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload and replace the logo for the business, onboarding's logo step
included: a multipart `logo` file, JPEG, PNG or WebP, up to 5 MB. Any
existing logo file is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.logo.upload({
    logo: fs.createReadStream("/path/to/your/file"),
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.profile.UploadLogoRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogoClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.profile.logo.<a href="/src/api/resources/business/resources/profile/resources/logo/client/Client.ts">delete</a>({ ...params }) -> FiveOneEat.DeleteLogoResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove the logo for the business, including the stored file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.profile.logo.delete({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.profile.DeleteLogoRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogoClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Shipping Account
<details><summary><code>client.business.shipping.account.<a href="/src/api/resources/business/resources/shipping/resources/account/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetAccountResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.account.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.GetAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.account.<a href="/src/api/resources/business/resources/shipping/resources/account/client/Client.ts">setupIntent</a>({ ...params }) -> FiveOneEat.SetupIntentAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use the returned client_secret with the Stripe mobile SDK to collect
a payment method for label billing. Pass the resulting pm_* ID to
POST /shipping/account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.account.setupIntent({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.SetupIntentAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.account.<a href="/src/api/resources/business/resources/shipping/resources/account/client/Client.ts">setup</a>({ ...params }) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uses the business's Stripe Customer for label billing (created on first
use), attaches the provided payment method, and activates the account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.account.setup({
    business: "business",
    payment_method_id: "payment_method_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.SetupShippingAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.account.<a href="/src/api/resources/business/resources/shipping/resources/account/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateAccountResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.account.update({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.UpdateShippingAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.account.<a href="/src/api/resources/business/resources/shipping/resources/account/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the billing card, turns shipping off and stops the online store
offering it (a ship-only store falls back to pickup). The Stripe customer
is kept for the next setup.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.account.delete({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.DeleteAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Business Shipping Rates
<details><summary><code>client.business.shipping.rates.<a href="/src/api/resources/business/resources/shipping/resources/rates/client/Client.ts">list</a>() -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.rates.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `RatesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.rates.<a href="/src/api/resources/business/resources/shipping/resources/rates/client/Client.ts">create</a>() -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.rates.create();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `RatesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.rates.<a href="/src/api/resources/business/resources/shipping/resources/rates/client/Client.ts">update</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.rates.update({
    shippingRate: "shippingRate"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.UpdateRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RatesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.business.shipping.rates.<a href="/src/api/resources/business/resources/shipping/resources/rates/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.business.shipping.rates.delete({
    shippingRate: "shippingRate"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.business.shipping.DeleteRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RatesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commerce Carts
<details><summary><code>client.commerce.carts.<a href="/src/api/resources/commerce/resources/carts/client/Client.ts">open</a>({ ...params }) -> FiveOneEat.OpenCartsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A signed-in buyer gets their open cart at the business for that
channel, made when they have none. A guest always gets a new cart.
The answer is the only one that shows the cart's `token`: send it as
`X-Cart-Token` on every other cart request. An `in_person` cart needs
a stand that sells in person; an `online` cart may name the store to
pick up from now or later. A `tickets` cart is at one published event
of the business (`event_id`), at its venue; a guest's needs Ticket
checkout on, free tickets included, and is for guests only: once the
buyer signs in, every cart request with its token is refused (403
`guest_cart_signed_in`, with a `message`): drop the token and open
their own here. 404 for a business that isn't
public or an event that isn't its. 422 `checkout_off` while the cart's
checkout surface (web, app, stand or tickets) is switched off.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.open({
    business: "business",
    channel: "online"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.OpenCartRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CartsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.carts.<a href="/src/api/resources/commerce/resources/carts/client/Client.ts">getCurrent</a>({ ...params }) -> FiveOneEat.GetCurrentCartsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The open cart `X-Cart-Token` names, with its lines flagged where they
can't be bought as the cart stands. `data` is null when the token
names no open cart, such as one whose order was paid. While selling is
paused the answer is always that.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.getCurrent({
    "X-Cart-Token": "X-Cart-Token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.GetCurrentCartsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CartsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.carts.<a href="/src/api/resources/commerce/resources/carts/client/Client.ts">updateCurrent</a>({ ...params }) -> FiveOneEat.UpdateCurrentCartsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Any of: the store or stand (`location_id`), which clears the pickup
time when it changes and leaves lines not offered there flagged; the
pickup time (`pickup_at`, a slot's `starts_at`, or null); the buyer's
details; the note; the discount code (`discount_code`, or null to take
it off); the tip (`tip`, or null to take it off). Applied in that order. An online cart takes a
location that offers pickup now, an in-person cart a stand that sells
in person now.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.updateCurrent({
    "X-Cart-Token": "X-Cart-Token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.UpdateCartRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CartsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.carts.<a href="/src/api/resources/commerce/resources/carts/client/Client.ts">listPickupSlots</a>({ ...params }) -> FiveOneEat.CatalogPickupSlots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The pickup slots at the cart's location from `from` to `until`, on the
location's own clock: a week from today unless asked otherwise (from a
pop-up's first day, when that's later), and at most 14 days. Each says how many places are left. A location that
doesn't take pickup orders at the moment has none. 422 for a cart with
no location yet, or an in-person cart.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.listPickupSlots({
    "X-Cart-Token": "X-Cart-Token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.ListPickupSlotsCartsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CartsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commerce Checkout
<details><summary><code>client.commerce.checkout.<a href="/src/api/resources/commerce/resources/checkout/client/Client.ts">quote</a>({ ...params }) -> FiveOneEat.QuoteCheckoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the cart costs now, with sales tax per line and the service fee,
worked out at the chosen store. Show `total_cents` and send it to Pay
as `shown_total_cents`. `blocker` says why the cart can't be paid as
it stands. 503 `tax_unavailable` when sales tax can't be worked out
right now. 422 `checkout_off` while the cart's checkout surface (web,
app or stand) is switched off.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.checkout.quote({
    "X-Cart-Token": "X-Cart-Token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.QuoteCheckoutRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckoutClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.checkout.<a href="/src/api/resources/commerce/resources/checkout/client/Client.ts">pay</a>({ ...params }) -> FiveOneEat.PayResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Re-checks the store, re-prices the cart, takes the stock and the pickup
slot, and charges the confirmation token. `status` is `succeeded` (the
order is placed), `requires_action` (call `stripe.handleNextAction()`
with `client_secret`, then the payment result), `processing` (Stripe
is still taking the money) or `unconfirmed` (Stripe didn't answer; show
`message`).

A refusal has a `code` and a `message`: `selling_paused`,
`checkout_off` (the cart's checkout surface is switched off),
`event_ended` (a tickets cart whose event has ended; its holds
are let go) and `selling_blocked` (with `blocker`) 422, `total_changed` 409 (with the
new `quote`), `discount_unavailable` 409 (the discount ran out or
ended, or the business stopped offering discounts, `reason`
`unavailable`; with `reason` and the new `quote`), `line_unavailable` 409 (with `line_ids`, and
`part` when a bundle's part ran out), `sold_out` 409
(with `line_id` and `available`), `slot_full` and `slot_unavailable`
409, `tax_not_collected` 422, `tax_unavailable` 503, `below_minimum`
422, `payment_in_progress` 409, `captcha_required` 428 (render
Turnstile with action `checkout` and send `captcha_token`),
`too_many_unfinished_orders` 429, `payment_failed` 402,
`guest_cart_signed_in` 403 (a signed-in buyer sent a guest's tickets
cart token; open their own cart), and, for a subscription,
`subscription_terms_changed` 409 (with the new `quote`: show its
disclosure and ask the buyer to agree again). A tickets cart needs the
quote's `clickwrap.terms_version` sent as `terms_version`, or answers
422 with a `terms_version` validation error.

A cart holding a subscription needs a signed-in buyer,
`subscription_consent` true and `subscription_terms_digest` from the
quote (422 otherwise); its card is saved for the deliveries.

Send a new `Idempotency-Key` for each tap: a retry with the same key
gets the first answer back.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.checkout.pay({
    "X-Cart-Token": "X-Cart-Token",
    "Idempotency-Key": "Idempotency-Key",
    shown_total_cents: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.PayRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckoutClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.checkout.<a href="/src/api/resources/commerce/resources/checkout/client/Client.ts">settlePayment</a>({ ...params }) -> FiveOneEat.PayResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

After `stripe.handleNextAction()`: reads the payment at Stripe and
places or cancels the order to match. Answers as Pay does;
`payment_failed` 402 when it didn't go through. Its cart's token or
its signed-in buyer may ask.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.checkout.settlePayment({
    "Idempotency-Key": "Idempotency-Key",
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.SettlePaymentCheckoutRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CheckoutClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commerce Orders
<details><summary><code>client.commerce.orders.<a href="/src/api/resources/commerce/resources/orders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The signed-in buyer's orders, newest first, 24 to a page. An order
whose payment is still in flight or never went through isn't listed.
While selling is paused the list is empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.orders.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.ListOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.orders.<a href="/src/api/resources/commerce/resources/orders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One order, for its signed-in buyer, for whoever holds a signed link to
it (`signature` and the rest of the link's query, which never expires;
a guest's link shows only their own order), or for whoever holds the
token of the cart it was placed from. A ticket order read by its signed
link, other than by its signed-in buyer, is logged as dispute evidence.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.orders.get({
    order: "order"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.GetOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commerce SubscriptionDeliveries
<details><summary><code>client.commerce.subscriptionDeliveries.<a href="/src/api/resources/commerce/resources/subscriptionDeliveries/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.SubscriptionDelivery</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A delivery of the buyer's subscription whose bank asked them to confirm
the payment. `payable` says whether it can be paid now (until
`pay_by`, 12 hours before pickup); its `quote` is what it costs. Only
its buyer may read it. 503 `tax_unavailable` when sales tax can't be
worked out right now.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.subscriptionDeliveries.get({
    cycle: "cycle"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.GetSubscriptionDeliveriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionDeliveriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.subscriptionDeliveries.<a href="/src/api/resources/commerce/resources/subscriptionDeliveries/client/Client.ts">pay</a>({ ...params }) -> FiveOneEat.PayResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pays a delivery the buyer's bank asked them to confirm, with the
buyer at the screen, as Pay does: `status` is `succeeded`,
`requires_action` (call `stripe.handleNextAction()` with
`client_secret`, then the order's payment result), `processing` or
`unconfirmed`.

A refusal has a `code` and a `message`: `delivery_not_payable` 409 (it
was paid, skipped, or is past `pay_by`), and Pay's own, such as
`total_changed` 409 (with the new `quote`), `sold_out` and `slot_full`
409 (the delivery is then skipped), `payment_in_progress` 409 and
`payment_failed` 402 (the buyer can try another card until `pay_by`).

Send a new `Idempotency-Key` for each tap.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.subscriptionDeliveries.pay({
    "Idempotency-Key": "Idempotency-Key",
    cycle: "cycle",
    confirmation_token: "confirmation_token",
    shown_total_cents: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.PaySubscriptionDeliveryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionDeliveriesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commerce Carts Lines
<details><summary><code>client.commerce.carts.lines.<a href="/src/api/resources/commerce/resources/carts/resources/lines/client/Client.ts">add</a>({ ...params }) -> FiveOneEat.AddLinesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts a variant in the cart, or adds to its line when it's there. The
variant has to be the business's and for sale. An in-person cart takes
what its stand sells. An online cart takes what any of the business's
locations offers for pickup: when the cart's own store doesn't, a cart
with items keeps its store and the line comes back with `offered_here`
false (the quote blocks it until the buyer removes it or switches to a
store that offers it), and a cart with no items drops its store, so
`location` is null and the buyer chooses one. The quantity is in the
variant's unit, a whole number of its `quantity_step`, from 1 to 1000
steps. Answers with the cart.

With `subscription_frequency_weeks`, the buyer subscribes to the
variant for pickup every 1, 2 or 4 weeks, at the subscriber price: the
buyer has to be signed in, the cart online and empty, and the seller
offer the product that often. A cart holding a subscription takes
nothing else (422).

On a tickets cart, `ticket_type_id` holds that many seats of the tier
for ten minutes, setting its line's quantity (1 to 10). A guest's
cart needs its buyer email first, and a Turnstile token
(`captcha_token`, action `ticket_hold`) on its first hold. Refusals:
`sold_out` 409 (with `line_id`, `ticket_type_id` and `available`),
`captcha_required` 428, `too_many_held_tickets` 429 (a guest's email
or address holds as many seats as allowed), `free_ticket_limit` 422
(with `max` and `claimed`), and `checkout_off` 422 while Ticket
checkout is off, and `event_ended` 422 once the
event has ended (the event's `has_ended`). A hold's response carries
`hold_expires_at` on the cart.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.lines.add({
    "X-Cart-Token": "X-Cart-Token",
    quantity: "quantity"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.carts.CartLineRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LinesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.carts.lines.<a href="/src/api/resources/commerce/resources/carts/resources/lines/client/Client.ts">remove</a>({ ...params }) -> FiveOneEat.RemoveLinesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers with the cart.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.lines.remove({
    "X-Cart-Token": "X-Cart-Token",
    line: "line"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.carts.RemoveLinesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LinesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commerce.carts.lines.<a href="/src/api/resources/commerce/resources/carts/resources/lines/client/Client.ts">change</a>({ ...params }) -> FiveOneEat.ChangeLinesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The quantity follows the same rules as adding. Answers with the cart. A ticket line's seats
are held again for 10 minutes, and 409 `sold_out` when fewer are left.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.commerce.carts.lines.change({
    "X-Cart-Token": "X-Cart-Token",
    line: "line",
    quantity: "quantity"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.commerce.carts.ChangeCartLineRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LinesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Ads
<details><summary><code>client.customer.ads.<a href="/src/api/resources/customer/resources/ads/client/Client.ts">serve</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.ads.serve({
    placement: "placement"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ServeAdsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AdsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.ads.<a href="/src/api/resources/customer/resources/ads/client/Client.ts">recordClick</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.ads.recordClick({
    advertisement: "advertisement"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.RecordClickAdsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AdsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Auth
<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">register</a>({ ...params }) -> FiveOneEat.RegisterAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new customer account and return an API token for immediate authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.register({
    name: "name",
    email: "email",
    password: "password",
    device_name: "device_name",
    password_confirmation: "password_confirmation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.RegisterCustomerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">login</a>({ ...params }) -> FiveOneEat.LoginAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchange user credentials for an API token that can be used for subsequent authenticated requests.
Every account can sign in to the consumer app, whatever else it belongs to: `GET /places` lists the
businesses, markets and advertiser account the person can switch to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.login({
    email: "email",
    password: "password",
    device_name: "device_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.LoginCustomerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">forgotPassword</a>({ ...params }) -> FiveOneEat.ForgotPasswordAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a password reset link to the provided email address if an account exists.
Always returns a 200 response to prevent email enumeration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.forgotPassword({
    email: "email"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.AppHttpRequestsApiV1CustomerAuthForgotPasswordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">resetPassword</a>({ ...params }) -> FiveOneEat.ResetPasswordAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates the reset token and updates the user's password. All existing API tokens
are revoked after a successful reset, requiring re-authentication on all devices.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.resetPassword({
    token: "token",
    email: "email",
    password: "password",
    password_confirmation: "password_confirmation"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.AppHttpRequestsApiV1CustomerAuthResetPasswordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">me</a>() -> FiveOneEat.MeAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the current authenticated user's profile information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.me();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">updateProfile</a>({ ...params }) -> FiveOneEat.UpdateProfileAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update name, email, phone, and/or password. All fields are optional. Send `phone: null` to clear it. To change the
password, `current_password` must be provided alongside `password` and `password_confirmation`.
Changing the email clears its verification.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.updateProfile();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.UpdateUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">deleteAccount</a>({ ...params }) -> FiveOneEat.DeleteAccountAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete the account and its associated data, cancel any billing,
and revoke every API token. This cannot be undone. Requires the current
password for confirmation. A business the account owns goes with it, deleted
or closed and kept for 51Eat's records. While one still owes customers, or
while the account is the only owner of a market organization, the account
is kept and the call returns a 422 whose `password` error says what to
settle first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.deleteAccount({
    password: "password"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.DeleteAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">uploadAvatar</a>({ ...params }) -> FiveOneEat.UploadAvatarAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload and replace the avatar for the authenticated customer. The previous avatar file is deleted once the new one is stored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.uploadAvatar({
    avatar: "avatar"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.UploadAvatarRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">deleteAvatar</a>() -> FiveOneEat.DeleteAvatarAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove the avatar for the authenticated customer. Returns the updated user with a null avatar_url.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.deleteAvatar();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">createWebSignInLink</a>({ ...params }) -> FiveOneEat.CreateWebSignInLinkAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A one-time link that opens `to` on the website, signed in as the app's
person, for handing off to the web without asking them to sign in again,
such as after creating a business or setting up advertising. Open it at
once: it works once and expires after two minutes. `to` is a path under
`/advertiser`, `/business` or `/businesses`. Refused (403) for accounts
with two-factor sign-in, which sign in on the web themselves.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.createWebSignInLink({
    to: "to"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.StoreWebSignInLinkRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">logout</a>() -> FiveOneEat.LogoutAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke the current API token and log out the user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.logout();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">logoutAll</a>() -> FiveOneEat.LogoutAllAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke all API tokens for the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.logoutAll();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.<a href="/src/api/resources/customer/resources/auth/client/Client.ts">places</a>() -> FiveOneEat.PlacesAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Everywhere the signed-in person can switch to besides shopping, which
every account has: the businesses they work on with their role, the
market organizations they belong to, and their advertiser account. Backs
the consumer app's switcher. `landing` says which one they used last
(or would land on after signing in on the web).

Opening a business in the business app or on the web, or a market or the
advertiser dashboard on the web, makes it the one used last; shopping
never does.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.places();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer BusinessSubmissions
<details><summary><code>client.customer.businessSubmissions.<a href="/src/api/resources/customer/resources/businessSubmissions/client/Client.ts">list</a>() -> FiveOneEat.ListBusinessSubmissionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businessSubmissions.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `BusinessSubmissionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businessSubmissions.<a href="/src/api/resources/customer/resources/businessSubmissions/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateBusinessSubmissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

When it matches unclaimed listings already on the map (same phone,
website domain, or name within 2 km), nothing is submitted and the
response is 409 with those listings in `existing_listings`: show them,
offer the owner the claim flow, or send `submit_anyway: true`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businessSubmissions.create({
    name: "name",
    address: "address",
    city: "city",
    state: "state",
    zipcode: "zipcode",
    country: "country",
    latitude: 1.1,
    longitude: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.StoreBusinessSubmissionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessSubmissionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businessSubmissions.<a href="/src/api/resources/customer/resources/businessSubmissions/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetBusinessSubmissionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businessSubmissions.get({
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetBusinessSubmissionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessSubmissionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Businesses
<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">profile</a>({ ...params }) -> FiveOneEat.ProfileBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve core business information for the profile page, with its stores and stands
(`locations`), the one the page opens on (`selected_location`), and the farmers markets
to find it at (`markets`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.profile({
    business: "katzs-deli",
    location: "kinderhook"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ProfileBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">menus</a>({ ...params }) -> FiveOneEat.MenusBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve all menus organized by groups for the business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.menus({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.MenusBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">photos</a>({ ...params }) -> FiveOneEat.PhotosBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve photo gallery for the business with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.photos({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.PhotosBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">listTemporaryLocations</a>({ ...params }) -> FiveOneEat.ListTemporaryLocationsBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a business's pop-ups that haven't ended: the next date of each
series, nothing cancelled.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.listTemporaryLocations({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListTemporaryLocationsBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">getPickupTimeslots</a>({ ...params }) -> FiveOneEat.GetPickupTimeslotsBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the pickup timeslots still open at a business's main store on a
given date, as `HH:MM` start times in the store's local time. Kept for
older app builds until the relaunch replaces it.

- A slot is listed only when it starts before its pickup window closes,
  so the closing time itself is not a slot.
- Full slots (every place taken) are left out.
- Days the store is closed or has no pickup, and slots inside its
  preparation time, return no slots.
- A business without a main store gets `"timeslots": []`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.getPickupTimeslots({
    handle: "katzs-deli",
    date: "2023-01-15"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetPickupTimeslotsBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">favorite</a>({ ...params }) -> FiveOneEat.FavoriteBusinessesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add a business to the authenticated user's favorites.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.favorite({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.FavoriteBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.<a href="/src/api/resources/customer/resources/businesses/client/Client.ts">unfavorite</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a business from the authenticated user's favorites.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.unfavorite({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.UnfavoriteBusinessesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BusinessesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Catalog
<details><summary><code>client.customer.catalog.<a href="/src/api/resources/customer/resources/catalog/client/Client.ts">listLocations</a>({ ...params }) -> FiveOneEat.ListLocationsCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The stores and stands buyers can use: the main store first, then the
other stores and the stands by name. Switched-off and archived
locations are left out, and so are extra stores the owner's plan
doesn't cover. Then the pop-ups taking pre-orders right now, soonest
first (`kind` `pop_up`, with their dates in `pop_up`), except for app
builds from before pop-up pre-orders. 404 unless the business is
public.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.catalog.listLocations({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListLocationsCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.catalog.<a href="/src/api/resources/customer/resources/catalog/client/Client.ts">listProducts</a>({ ...params }) -> FiveOneEat.ListProductsCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The products on offer at one location, 24 to a page: at the main store
unless `location` says otherwise, bought online (pickup) unless
`channel` says otherwise. `location=any` lists what's offered online
at any listed store. Prices are the public price, whoever asks. A
location that isn't listed is a 404, as is a business that isn't
public.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.catalog.listProducts({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListProductsCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.catalog.<a href="/src/api/resources/customer/resources/catalog/client/Client.ts">getProduct</a>({ ...params }) -> FiveOneEat.GetProductCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One product, as the list shows it. 404 when it isn't offered at that
location this way.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.catalog.getProduct({
    business: "katzs-deli",
    product: "pasture-raised-eggs"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetProductCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.catalog.<a href="/src/api/resources/customer/resources/catalog/client/Client.ts">listCategories</a>({ ...params }) -> FiveOneEat.ListCategoriesCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The categories with at least one product on offer where the list of
products would look, with the same `location` and `channel` filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.catalog.listCategories({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListCategoriesCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.catalog.<a href="/src/api/resources/customer/resources/catalog/client/Client.ts">listPickupSlots</a>({ ...params }) -> FiveOneEat.CatalogPickupSlots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The pickup slots from a day (today, or a pop-up's first day when
that's later), `days` of them (7 by default, 14 at most), each with
whether every place is taken. Times are on the location's own clock. A
location that doesn't take pickup orders at the moment has no slots.
404 unless the location is listed, or is a pop-up taking pre-orders,
and its business is public.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.catalog.listPickupSlots({
    location: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListPickupSlotsCatalogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CatalogClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Discovery
<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">feed</a>({ ...params }) -> FiveOneEat.DiscoveryFeed</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of populated business categories, each with up to 10 businesses
embedded. Use `total_businesses` to link to the full paginated category view.
Supports optional filtering by search term, cuisines, certifications, categories, and
whether a business is open right now.

Filters apply before paging: a category none of whose businesses match is not a row,
and `meta.total` and `meta.has_more` count only the rows that are. `total_businesses`
counts only the matching businesses, so it equals the total on the category's own
listing when called with the same filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.feed();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.FeedDiscoveryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">highlights</a>() -> FiveOneEat.DiscoveryHighlights</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns curated sections of businesses for the discovery home screen,
including staff picks and founding partners. This endpoint is designed
to be extended with additional sections (e.g. editorial, trending) over time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.highlights();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">categories</a>({ ...params }) -> FiveOneEat.CategoriesDiscoveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all business categories with their business counts.
This endpoint is used to populate category filters and navigation. Counts and
`with_businesses` cover only the businesses Discover shows: public, with a handle.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.categories();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.CategoriesDiscoveryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">cuisines</a>() -> FiveOneEat.CuisinesDiscoveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all cuisines, ordered alphabetically.
This endpoint is used to populate cuisine filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.cuisines();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">certifications</a>() -> FiveOneEat.CertificationsDiscoveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all certifications, ordered alphabetically.
This endpoint is used to populate certification filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.certifications();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">allergens</a>() -> FiveOneEat.AllergensDiscoveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all allergens, ordered alphabetically, for use in
filters, labels, and other customer-facing display.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.allergens();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.discovery.<a href="/src/api/resources/customer/resources/discovery/client/Client.ts">categoryBusinesses</a>({ ...params }) -> FiveOneEat.CategoryBusinessesDiscoveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve businesses for a specific category with pagination support.
Results are optimized for list display. Takes the same search, cuisine, certification and
open-now filters as the discovery feed, so `pagination.total` here equals the feed's
`total_businesses` for that category when called with the same filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.discovery.categoryBusinesses({
    category: "restaurant"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.CategoryBusinessesDiscoveryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DiscoveryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Explore
<details><summary><code>client.customer.explore.<a href="/src/api/resources/customer/resources/explore/client/Client.ts">businesses</a>({ ...params }) -> FiveOneEat.BusinessesExploreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve businesses within the specified map bounds for map view.
Results are optimized for map display with essential business information.

Takes the same filters as the discovery feed, and a filter means the same thing on both:
a business that passes on the feed passes here. Pop-ups, events and stands are filtered
through their business by `categories`, `cuisines` and `certifications`. With `open_now`,
businesses follow the feed's open-now rule, stands must be set to always open, pop-ups
must be live right now, and events must be in progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.explore.businesses({
    bounds: "bounds"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.BusinessesExploreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExploreClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Editorials
<details><summary><code>client.customer.editorials.<a href="/src/api/resources/customer/resources/editorials/client/Client.ts">list</a>() -> FiveOneEat.ListEditorialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of published editorials with basic business info.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.editorials.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `EditorialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.editorials.<a href="/src/api/resources/customer/resources/editorials/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetEditorialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a published editorial by slug, with the full augmented body
including resolved menu item, product, and event references.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.editorials.get({
    slug: "slug"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetEditorialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EditorialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Events
<details><summary><code>client.customer.events.<a href="/src/api/resources/customer/resources/events/client/Client.ts">feed</a>({ ...params }) -> FiveOneEat.FeedEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated feed of upcoming events across all businesses.
Defaults to all events starting from now, ordered by start date ascending.
Optionally filter by a date range using date_from and date_to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.events.feed();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.FeedEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Markets
<details><summary><code>client.customer.markets.<a href="/src/api/resources/customer/resources/markets/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Farmers markets with a day still to come, each with its next market day, soonest first: up to 20.
Send `latitude` and `longitude` to put markets within about 50 miles before the rest, soonest first
within each. The coordinates are used for this lookup only and are never stored.

Answers 404 while markets are hidden from the viewer (`features.markets_public` on the user).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.markets.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.markets.<a href="/src/api/resources/customer/resources/markets/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetMarketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One farmers market: where and when it runs, what it accepts, its next days with any cancellations,
who's at the next one, and the season's other vendors. Only public businesses are listed.

Answers 404 while markets are hidden from the viewer (`features.markets_public` on the user).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.markets.get({
    market: "troy-farmers-market"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetMarketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MarketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Messaging
<details><summary><code>client.customer.messaging.<a href="/src/api/resources/customer/resources/messaging/client/Client.ts">channelAuth</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint is used by the mobile app to authenticate with Pusher channels.
It validates that the user has permission to access the requested channel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.channelAuth({
    channel_name: "channel_name",
    socket_id: "socket_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ChannelAuthMessagingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me
<details><summary><code>client.customer.me.<a href="/src/api/resources/customer/resources/me/client/Client.ts">favoriteFacets</a>() -> FiveOneEat.FavoriteFacetsMeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The filter options available for this user's favorites — only taxonomies
actually present among them, each with a count. An option that cannot
match anything is never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.favoriteFacets();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.<a href="/src/api/resources/customer/resources/me/client/Client.ts">favoritesFeed</a>() -> FiveOneEat.FavoritesFeedMeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the authenticated user's favorited businesses posted in the last 30
days, newest first, at most 50. Backs the "From your favorites" row on
the home screen and its full list; an empty list means the row is hidden.

Lists events published then that haven't ended or been cancelled,
bulletins published then, pop-ups added then that haven't ended (one-off
ones, and the next date of a series), and the menu items a business added
on one day as one item. Only public businesses count.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.favoritesFeed();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `MeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.<a href="/src/api/resources/customer/resources/me/client/Client.ts">favorites</a>({ ...params }) -> FiveOneEat.FavoritesMeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The authenticated user's favorited businesses, optionally narrowed by
search term and taxonomy facets. Values within one facet are OR; separate
facets compose as AND.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.favorites();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.FavoritesMeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.<a href="/src/api/resources/customer/resources/me/client/Client.ts">rsvps</a>({ ...params }) -> FiveOneEat.RsvpsMeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the authenticated user's event RSVPs with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.rsvps();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.RsvpsMeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer ProductOrders
<details><summary><code>client.customer.productOrders.<a href="/src/api/resources/customer/resources/productOrders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListProductOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The signed-in buyer's orders, newest first, 24 to a page. An order
whose payment is still in flight or never went through isn't listed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.productOrders.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ListProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.productOrders.<a href="/src/api/resources/customer/resources/productOrders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetProductOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.productOrders.get({
    productOrder: "productOrder"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetProductOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer PushNotifications
<details><summary><code>client.customer.pushNotifications.<a href="/src/api/resources/customer/resources/pushNotifications/client/Client.ts">register</a>({ ...params }) -> FiveOneEat.RegisterPushNotificationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register (or update) the authenticated user's Expo push token for a device. If
a `device_id` is provided, an existing registration for that device is updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.pushNotifications.register({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.AppHttpRequestsApiV1CustomerPushTokensStorePushTokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotificationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.pushNotifications.<a href="/src/api/resources/customer/resources/pushNotifications/client/Client.ts">unregister</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the authenticated user's Expo push token registration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.pushNotifications.unregister({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.UnregisterPushNotificationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotificationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Stands
<details><summary><code>client.customer.stands.<a href="/src/api/resources/customer/resources/stands/client/Client.ts">notice</a>({ ...params }) -> FiveOneEat.NoticeStandsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the app shows for a stand link or the "You're at a stand" card
instead of stand checkout: the stand, its business, and a title and
message the server sets. Doesn't log a scan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.stands.notice({
    stand: "stand"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.NoticeStandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.stands.<a href="/src/api/resources/customer/resources/stands/client/Client.ts">nearby</a>({ ...params }) -> FiveOneEat.NearbyStandsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The nearest stands that can take a payment right now, closest first:
up to 20 within 50 km. `is_here` marks a stand within the arrival
radius (`meta.arrival_radius_meters`), where the app offers its
self-checkout without a QR scan. The coordinates are used for this
lookup only and are never stored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.stands.nearby({
    latitude: 1.1,
    longitude: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.NearbyStandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `StandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Subscriptions
<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">list</a>() -> FiveOneEat.ListSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The signed-in buyer's subscriptions: active and paused first, then the
ones that stopped. Each has what they may do now (`can_pause`,
`can_resume`, `can_change`, `can_cancel`) and its next deliveries, each
with `can_skip`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">skipDelivery</a>({ ...params }) -> FiveOneEat.SkipDeliverySubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Skips one upcoming delivery: it isn't charged. Until its cutoff
(`charge_at`), or while it waits for a retry of a charge that failed.
422 once it's charged, paid, or past its cutoff.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.skipDelivery({
    cycle: "cycle"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.SkipDeliverySubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">pause</a>({ ...params }) -> FiveOneEat.PauseSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Nothing is charged until it's resumed, and each delivery reaching its
cutoff meanwhile is skipped. 422 when it isn't active.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.pause({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.PauseSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">resume</a>({ ...params }) -> FiveOneEat.ResumeSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes one the buyer paused, or one paused after two unpaid
deliveries. 422 for a pause by the seller or for the seller's plan, or
one for a removed card, which lifts only with a new card.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.resume({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ResumeSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">getChangeOptions</a>({ ...params }) -> FiveOneEat.GetChangeOptionsSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The product's options at today's subscriber price, the frequencies still
offered, and the locations with the slots a new weekly pickup may start
at.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.getChangeOptions({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.GetChangeOptionsSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">change</a>({ ...params }) -> FiveOneEat.ChangeSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Any of quantity, option, frequency, location and weekly pickup, from the
next delivery not yet charged. A new option needs
`shown_unit_price_cents`; a new frequency, location or pickup needs
`pickup_at`, the first pickup of the new schedule. The price and 51Eat's
fee stay locked. 422 when the change isn't allowed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.change({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.ChangeSubscriptionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">startCardUpdate</a>({ ...params }) -> FiveOneEat.StartCardUpdateSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A SetupIntent for the card form (cards only, with Apple Pay and Google
Pay as cards) and the terms with the unticked checkbox to show beside it,
word for word. Nothing changes until the card is confirmed with
`PUT /customer/commerce/subscriptions/{id}/card`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.startCardUpdate({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.StartCardUpdateSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">updateCard</a>({ ...params }) -> FiveOneEat.UpdateCardSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts the card the SetupIntent saved on the subscription, with a new
consent record of the terms shown. `agreed` must be true, the checkbox
ticked; `digest` is the offer's. A pause for two unpaid deliveries or a
removed card is lifted. 422 when the card isn't saved, or the terms
changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.updateCard({
    subscription: "subscription",
    setup_intent: "setup_intent",
    digest: "digest",
    agreed: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.UpdateSubscriptionCardRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.subscriptions.<a href="/src/api/resources/customer/resources/subscriptions/client/Client.ts">cancel</a>({ ...params }) -> FiveOneEat.CancelSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels it in one step, from when the request arrived. Nothing is
charged after it. Cancelling one that's already stopped changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.subscriptions.cancel({
    subscription: "subscription"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.CancelSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Auth Tokens
<details><summary><code>client.customer.auth.tokens.<a href="/src/api/resources/customer/resources/auth/resources/tokens/client/Client.ts">list</a>() -> FiveOneEat.ListTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all API tokens for the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.tokens.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.auth.tokens.<a href="/src/api/resources/customer/resources/auth/resources/tokens/client/Client.ts">revoke</a>({ ...params }) -> FiveOneEat.RevokeTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a specific API token by its ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.auth.tokens.revoke({
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.auth.RevokeTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer BusinessSubmissions Photos
<details><summary><code>client.customer.businessSubmissions.photos.<a href="/src/api/resources/customer/resources/businessSubmissions/resources/photos/client/Client.ts">upload</a>({ ...params }) -> FiveOneEat.UploadPhotosResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businessSubmissions.photos.upload({
    image: fs.createReadStream("/path/to/your/file"),
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businessSubmissions.UploadSubmissionPhotoRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PhotosClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businessSubmissions.photos.<a href="/src/api/resources/customer/resources/businessSubmissions/resources/photos/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businessSubmissions.photos.delete({
    business: "business",
    photo: "photo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businessSubmissions.DeletePhotosRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PhotosClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Businesses Bulletins
<details><summary><code>client.customer.businesses.bulletins.<a href="/src/api/resources/customer/resources/businesses/resources/bulletins/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListBulletinsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve business announcements and updates with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.bulletins.list({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.ListBulletinsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BulletinsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Businesses Events
<details><summary><code>client.customer.businesses.events.<a href="/src/api/resources/customer/resources/businesses/resources/events/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve upcoming events for the business with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.events.list({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.ListEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.events.<a href="/src/api/resources/customer/resources/businesses/resources/events/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve full details for a single published event belonging to the business.
Events in progress and past events resolve too, as on the web event page, so
an old link or a reminder says the event has happened rather than 404ing:
compare `starts_at` and `ends_at` with the clock to tell upcoming, under way
and finished apart. A finished event takes no RSVP (404), so a client shows
it as finished with no RSVP or ticket action. Unknown, unpublished and
other-business events are 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.events.get({
    business: "katzs-deli",
    event: "event"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.GetEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.events.<a href="/src/api/resources/customer/resources/businesses/resources/events/client/Client.ts">rsvp</a>({ ...params }) -> FiveOneEat.RsvpEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update the authenticated user's RSVP for a business event.
Ticketed events and events that have ended take no RSVPs (404).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.events.rsvp({
    business: "katzs-deli",
    event: "01950e7d-1234-7000-abcd-ef0123456789",
    status: "attending"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.StoreEventRsvpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.events.<a href="/src/api/resources/customer/resources/businesses/resources/events/client/Client.ts">cancelRsvp</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel the authenticated user's RSVP for a business event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.events.cancelRsvp({
    business: "katzs-deli",
    event: "01950e7d-1234-7000-abcd-ef0123456789"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.CancelRsvpEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Businesses Bulletins Comments
<details><summary><code>client.customer.businesses.bulletins.comments.<a href="/src/api/resources/customer/resources/businesses/resources/bulletins/resources/comments/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve paginated comments for a published business bulletin.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.bulletins.comments.list({
    business: "katzs-deli",
    bulletin: "01950e7d-1234-7000-abcd-ef0123456789"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.bulletins.ListCommentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.bulletins.comments.<a href="/src/api/resources/customer/resources/businesses/resources/bulletins/resources/comments/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Post a comment on a business bulletin. Requires authentication.

Screened before it publishes. Refused, or sent back as criticism of a business: 422 with the reason on `errors.body` and
`screening: {outcome: refused|redirected, business: {handle, name}|null}`; offer to message `business` when set. Kept for a
moderator, or sent privately to the 51Eat team: 202 with `message` and `screening: {outcome: held|sent_to_team, business: null}`;
nothing is published.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.bulletins.comments.create({
    business: "katzs-deli",
    bulletin: "01950e7d-1234-7000-abcd-ef0123456789",
    body: "body"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.bulletins.AppHttpRequestsApiV1CustomerBusinessesStoreBulletinCommentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.bulletins.comments.<a href="/src/api/resources/customer/resources/businesses/resources/bulletins/resources/comments/client/Client.ts">listReplies</a>({ ...params }) -> FiveOneEat.ListRepliesCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve paginated replies for a top-level comment on a published bulletin.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.bulletins.comments.listReplies({
    business: "katzs-deli",
    bulletin: "01950e7d-1234-7000-abcd-ef0123456789",
    comment: "01950e7d-5678-7000-abcd-ef0123456789"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.bulletins.ListRepliesCommentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.businesses.bulletins.comments.<a href="/src/api/resources/customer/resources/businesses/resources/bulletins/resources/comments/client/Client.ts">reply</a>({ ...params }) -> FiveOneEat.ReplyCommentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Post a reply to a top-level comment on a published bulletin. Requires authentication.

Screened before it publishes. Refused, or sent back as criticism of a business: 422 with the reason on `errors.body` and
`screening: {outcome: refused|redirected, business: {handle, name}|null}`; offer to message `business` when set. Kept for a
moderator, or sent privately to the 51Eat team: 202 with `message` and `screening: {outcome: held|sent_to_team, business: null}`;
nothing is published.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.businesses.bulletins.comments.reply({
    business: "katzs-deli",
    bulletin: "01950e7d-1234-7000-abcd-ef0123456789",
    comment: "01950e7d-5678-7000-abcd-ef0123456789",
    body: "body"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.businesses.bulletins.StoreBulletinCommentReplyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me AdvertiserSetup
<details><summary><code>client.customer.me.advertiserSetup.<a href="/src/api/resources/customer/resources/me/resources/advertiserSetup/client/Client.ts">get</a>() -> FiveOneEat.GetAdvertiserSetupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What the consumer app's Advertise page and setup form show: whether the
person may set up an advertiser account (`open`, always true once they
have one), the areas ads run in, and their advertiser account to prefill
the form, or null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.advertiserSetup.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AdvertiserSetupClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.advertiserSetup.<a href="/src/api/resources/customer/resources/me/resources/advertiserSetup/client/Client.ts">setUp</a>({ ...params }) -> FiveOneEat.SetUpAdvertiserSetupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the person's advertiser account, or updates it, from the same
fields as the website's setup. With advertising open to them, the
address must be in one of the areas (`address` answers 422 otherwise).
Picking areas, the ad and payment happen on the website: open `next`
there, through a website sign-in link (`createWebSignInLink`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.advertiserSetup.setUp({
    name: "name",
    contact_name: "contact_name",
    email: "email",
    phone: "phone"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.SetUpAdvertiserProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AdvertiserSetupClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me Lists
<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">list</a>() -> FiveOneEat.ListListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every list the authenticated user owns, newest first, each carrying a
cover image drawn from its most recently added business.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new list for the authenticated user. A public list is readable
by anyone holding its share link.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.create({
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.StoreBusinessListRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">memberships</a>({ ...params }) -> FiveOneEat.MembershipsListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Which of the authenticated user's lists already contain this business.
Backs the checkbox state in a save-to-list sheet.

Scoped to the caller's own lists, so there is nothing here another user
could learn.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.memberships({
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.MembershipsListsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve one of the authenticated user's own lists with its businesses.

Owner-only. `view` would return true for any public list, which would
expose this owner-scoped payload — including delisted businesses — to a
signed-in stranger. Strangers read a shared list through the public
endpoint instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.get({
    businessList: "businessList"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.GetListsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateListsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change a list's name, description, or visibility.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.update({
    businessList: "businessList",
    name: "name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.UpdateBusinessListRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.<a href="/src/api/resources/customer/resources/me/resources/lists/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete a list and its notes. The businesses themselves are
unaffected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.delete({
    businessList: "businessList"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.DeleteListsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ListsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me Tickets
<details><summary><code>client.customer.me.tickets.<a href="/src/api/resources/customer/resources/me/resources/tickets/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListTicketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the authenticated user's tickets with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.tickets.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.ListTicketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.tickets.<a href="/src/api/resources/customer/resources/me/resources/tickets/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetTicketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single ticket belonging to the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.tickets.get({
    ticketId: "ticketId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.GetTicketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.tickets.<a href="/src/api/resources/customer/resources/me/resources/tickets/client/Client.ts">appleWalletPass</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a signed .pkpass file for import into Apple Wallet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.tickets.appleWalletPass({
    ticketId: "ticketId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.AppleWalletPassTicketsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me TicketOrders
<details><summary><code>client.customer.me.ticketOrders.<a href="/src/api/resources/customer/resources/me/resources/ticketOrders/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListTicketOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the authenticated user's ticket orders with pagination, newest
first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.ticketOrders.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.ListTicketOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.ticketOrders.<a href="/src/api/resources/customer/resources/me/resources/ticketOrders/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetTicketOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single ticket order belonging to the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.ticketOrders.get({
    orderId: "orderId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.GetTicketOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TicketOrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me Addresses
<details><summary><code>client.customer.me.addresses.<a href="/src/api/resources/customer/resources/me/resources/addresses/client/Client.ts">list</a>() -> FiveOneEat.ListAddressesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve all saved addresses for the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.addresses.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AddressesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.addresses.<a href="/src/api/resources/customer/resources/me/resources/addresses/client/Client.ts">create</a>({ ...params }) -> FiveOneEat.CreateAddressesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Save a new address to the authenticated user's account. If this is the first address,
or if `is_default` is true, it will be set as the default (clearing any existing default).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.addresses.create({
    line1: "line1",
    city: "city",
    state: "state",
    postal_code: "postal_code",
    country: "country"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.StoreAddressRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AddressesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.addresses.<a href="/src/api/resources/customer/resources/me/resources/addresses/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a saved address. If the deleted address was the default,
the most recently created remaining address is promoted to default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.addresses.delete({
    address: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.DeleteAddressesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AddressesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.addresses.<a href="/src/api/resources/customer/resources/me/resources/addresses/client/Client.ts">update</a>({ ...params }) -> FiveOneEat.UpdateAddressesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a saved address. If `is_default` is true, the previous default address will be cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.addresses.update({
    address: 1,
    body: {
        line1: "line1",
        city: "city",
        state: "state",
        postal_code: "postal_code",
        country: "country"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.UpdateAddressesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AddressesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me PaymentMethods
<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">setupIntent</a>() -> FiveOneEat.SetupIntentPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a Stripe SetupIntent client_secret. Use this with the Stripe mobile SDK
to present the payment sheet and collect card details. Once confirmed, pass the
resulting payment method ID to the store endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.setupIntent();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">ephemeralKey</a>() -> FiveOneEat.EphemeralKeyPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the Stripe customer id and an ephemeral key secret. Pass these to the
Stripe mobile SDK's `initPaymentSheet` as `customerId` and
`customerEphemeralKeySecret` so the sheet lists the customer's saved cards.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.ephemeralKey();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">customerSession</a>() -> FiveOneEat.CustomerSessionPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the Stripe customer id and a CustomerSession client secret. Pass these to the
Stripe mobile SDK's `initPaymentSheet` as `customerId` and
`customerSessionClientSecret`. Use this instead of the ephemeral key when the sheet
is built with `confirmationTokenConfirmHandler` (a deferred intent), which Stripe
does not allow with an ephemeral key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.customerSession();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">list</a>() -> FiveOneEat.PaymentMethod[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all saved cards for the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">add</a>({ ...params }) -> FiveOneEat.AddPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Attaches a confirmed payment method to the customer's account. If `is_default` is
true, or this is the first card saved, it becomes the default payment method.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.add({
    payment_method: "payment_method"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.StorePaymentMethodRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">setDefault</a>({ ...params }) -> FiveOneEat.SetDefaultPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks an existing saved payment method as the default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.setDefault({
    paymentMethod: "paymentMethod"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.SetDefaultPaymentMethodsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.paymentMethods.<a href="/src/api/resources/customer/resources/me/resources/paymentMethods/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes a saved payment method from the customer's account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.paymentMethods.delete({
    paymentMethod: "paymentMethod"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.DeletePaymentMethodsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentMethodsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Me Lists Items
<details><summary><code>client.customer.me.lists.items.<a href="/src/api/resources/customer/resources/me/resources/lists/resources/items/client/Client.ts">add</a>({ ...params }) -> FiveOneEat.AddItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Save a business to one of the authenticated user's lists, with an
optional note. Idempotent: adding a business already in the list leaves
the existing entry and its note untouched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.items.add({
    businessList: "businessList",
    business: "business"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.lists.AddListItemRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.items.<a href="/src/api/resources/customer/resources/me/resources/lists/resources/items/client/Client.ts">remove</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a business and its note from a list. The business itself is
unaffected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.items.remove({
    businessList: "businessList",
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.lists.RemoveItemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.me.lists.items.<a href="/src/api/resources/customer/resources/me/resources/lists/resources/items/client/Client.ts">updateNote</a>({ ...params }) -> FiveOneEat.UpdateNoteItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change the note attached to one business within one list. Notes are
per-list, so the same business can carry a different note elsewhere.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.me.lists.items.updateNote({
    businessList: "businessList",
    business: "katzs-deli"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.me.lists.UpdateListItemNoteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ItemsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Messaging Conversations
<details><summary><code>client.customer.messaging.conversations.<a href="/src/api/resources/customer/resources/messaging/resources/conversations/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of all conversations for the authenticated customer,
ordered by the most recent message first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.conversations.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.ListConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.conversations.<a href="/src/api/resources/customer/resources/messaging/resources/conversations/client/Client.ts">search</a>({ ...params }) -> FiveOneEat.SearchConversationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.conversations.search({
    q: "q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.SearchConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.conversations.<a href="/src/api/resources/customer/resources/messaging/resources/conversations/client/Client.ts">start</a>({ ...params }) -> FiveOneEat.StartConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new conversation between the authenticated customer and the specified business.
If a conversation already exists, it will be returned instead of creating a duplicate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.conversations.start({
    business: "marios-pizza"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.StartConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.conversations.<a href="/src/api/resources/customer/resources/messaging/resources/conversations/client/Client.ts">get</a>({ ...params }) -> FiveOneEat.GetConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific conversation including the business information
and the latest message.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.conversations.get({
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.GetConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.conversations.<a href="/src/api/resources/customer/resources/messaging/resources/conversations/client/Client.ts">delete</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete a conversation and all its messages.
This action cannot be undone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.conversations.delete({
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.DeleteConversationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConversationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer Messaging Messages
<details><summary><code>client.customer.messaging.messages.<a href="/src/api/resources/customer/resources/messaging/resources/messages/client/Client.ts">list</a>({ ...params }) -> FiveOneEat.ListMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of all messages in a specific conversation,
ordered by creation time (oldest first).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.messages.list({
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.ListMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.messages.<a href="/src/api/resources/customer/resources/messaging/resources/messages/client/Client.ts">send</a>({ ...params }) -> FiveOneEat.SendMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a new message to a specific conversation. The message will be marked
as sent by the authenticated customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.messages.send({
    conversation: "550e8400-e29b-41d4-a716-446655440000",
    content: "content"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.AppHttpRequestsApiV1CustomerMessagingStoreMessageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.messages.<a href="/src/api/resources/customer/resources/messaging/resources/messages/client/Client.ts">markAsRead</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mark all messages in a conversation as read by the authenticated customer.
This is typically called when the customer opens a conversation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.messages.markAsRead({
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.MarkAsReadMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customer.messaging.messages.<a href="/src/api/resources/customer/resources/messaging/resources/messages/client/Client.ts">unreadCount</a>({ ...params }) -> number</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the count of unread messages in a specific conversation for the authenticated customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.customer.messaging.messages.unreadCount({
    conversation: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FiveOneEat.customer.messaging.UnreadCountMessagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MessagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

