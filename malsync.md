# AnimeOshi External API

## API Principles

- **Authentication:** API key via `x-api-key` header (issued per integrator — provided separately)
- **Methods:** `GET` for retrieval
- **Status codes:** 200 (OK), 400 (Bad Request), 401 (Unauthorized), 404 (Not Found)

---

# External ID Resolution

## Resolve Anime by External ID

`GET https://www.animeoshi.com/api/anime/v1/anime/external`

Authentication: API key required — send the issued key via the `x-api-key` request header on every request. The key will be provided separately during onboarding.

**Headers**

- `x-api-key: <your-api-key>` *(required)*

Resolves an external anime ID (MAL or AniList) to internal anime data and a direct animeoshi.com URL. Primarily used for integrations with external tools such as trace.moe.

**Query Parameters**

- `mal_id?: number` - MyAnimeList anime ID *(required if `anilist_id` not provided)*
- `anilist_id?: number` - AniList anime ID *(required if `mal_id` not provided)*
- `episode_number?: number` - Episode number; when provided, resolves `episode_id` and builds an episode-specific URL

**Response**

```ts
{
  id: number;           // Internal anime ID
  slug: string;         // Anime slug
  episode_id: number | null;  // Internal episode ID; null if episode_number not provided
  url: string;          // Deep link to animeoshi.com with utm_source=tracemoe
  image: string;        // Anime cover image URL
  mal_id: number | null;     // MyAnimeList ID
  anilist_id: number | null; // AniList ID
  episode_count: number;     // Total episode count for the anime
  season: string | null;     // Season label e.g. "Summer 2016"; null if unknown
  release_date: string | null; // Air date in YYYY-MM-DD format; null if unknown
  status: string;            // Airing status: Ongoing | Completed | Upcoming | Cancelled
  oshimeter: {                // AnimeOshi rating data; null if no ratings yet
    score: number | null;
    rater_count: number | null; // null when below the visibility threshold
    star_breakdown: {
      '1': number; '2': number; '3': number; '4': number; '5': number;
    };
    fans_count: number          // UNGATED, always present, = want_to_watch_count + completed_count
  } | null;
}
```

**Status codes:**

- `200 OK` - Anime resolved successfully
- `400 Bad Request` - Neither or both of `mal_id` / `anilist_id` provided
- `401 Unauthorized` - `x-api-key` header missing, invalid, or inactive
- `404 Not Found` - Anime not found for the given external ID, or episode not found for the given `episode_number`

**Notes:**

- `x-api-key` is required on every request — issued per integrator
- Exactly one of `mal_id` or `anilist_id` must be provided — passing both returns `400`
- AniList ID resolution uses a waterfall: direct `anime.anilist_id` match first, then fallback through `data.anime_mappings` via MAL ID
- Only published anime (`is_published = true`) are resolved — unpublished titles return `404`
- When `episode_number` is provided and the episode does not exist, `404` is returned (not a null `episode_id`)
- The `utm_source` in the returned URL is bound to your API key — it identifies your integration in animeoshi analytics
- URL format (no episode): `https://www.animeoshi.com/anime/<slug>?utm_source=<your-source>`
- URL format (with episode): `https://www.animeoshi.com/anime/<slug>/episode/<episode_number>?utm_source=<your-source>`
- `oshimeter` is `null` when the anime has no ratings yet; `rater_count` (not `score`) is nulled when below the visibility threshold
- When `episode_number` is provided, `oshimeter` reflects that **episode's own** rating cache instead of the anime's

**Examples:**

```bash
# Resolve by MAL ID
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external?mal_id=38074"

# Resolve by AniList ID
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external?anilist_id=188058"

# Resolve with episode
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external?mal_id=38074&episode_number=1"

# Response (without episode_number)
{
  "id": 743814481,
  "slug": "tayo-the-little-bus-season-4",
  "episode_id": null,
  "url": "https://www.animeoshi.com/anime/tayo-the-little-bus-season-4?utm_source=<your-source>",
  "image": "https://media.animeoshi.com/anime/images/legacy-upscaled/743814481.jpg",
  "mal_id": 38074,
  "anilist_id": 188058,
  "episode_count": 26,
  "season": "Summer 2016",
  "release_date": "2016-08-31",
  "status": "Completed",
  "oshimeter": {
    "score": 60,
    "rater_count": null,
    "star_breakdown": { "1": 0, "2": 0, "3": 1, "4": 0, "5": 0 }
  }
}

# Response (with episode_number=1)
{
  "id": 743814481,
  "slug": "tayo-the-little-bus-season-4",
  "episode_id": 137204,
  "url": "https://www.animeoshi.com/anime/tayo-the-little-bus-season-4/episode/1?utm_source=<your-source>",
  "image": "https://media.animeoshi.com/anime/images/legacy-upscaled/743814481.jpg",
  "mal_id": 38074,
  "anilist_id": 188058,
  "episode_count": 26,
  "season": "Summer 2016",
  "release_date": "2016-08-31",
  "status": "Completed",
  "oshimeter": null
}
```

## Resolve Anime by Internal ID or Slug

`GET https://www.animeoshi.com/api/anime/v1/anime/external/{identifier}`

Authentication: API key required — send the issued key via the `x-api-key` request header on every request. The key will be provided separately during onboarding.

**Headers**

- `x-api-key: <your-api-key>` *(required)*

Resolves an animeoshi.com internal anime ID or slug to internal anime data and a direct animeoshi.com URL. Same response shape as Resolve Anime by External ID, for integrators who already hold our internal ID/slug (e.g. from a prior `/anime/external` or search response).

**Path Parameters**

- `identifier: string` - Internal anime ID or slug. Resolved as a numeric ID first (when purely numeric); otherwise resolved as a slug.

**Query Parameters**

- `episode_number?: number` - Episode number; when provided, resolves `episode_id` and builds an episode-specific URL

**Response**

Same shape as Resolve Anime by External ID.

```ts
{
  id: number;           // Internal anime ID
  slug: string;         // Anime slug
  episode_id: number | null;  // Internal episode ID; null if episode_number not provided
  url: string;          // Deep link to animeoshi.com with utm_source
  image: string;        // Anime cover image URL
  mal_id: number | null;     // MyAnimeList ID
  anilist_id: number | null; // AniList ID
  episode_count: number;     // Total episode count for the anime
  season: string | null;     // Season label e.g. "Summer 2016"; null if unknown
  release_date: string | null; // Air date in YYYY-MM-DD format; null if unknown
  status: string;            // Airing status: Ongoing | Completed | Upcoming | Cancelled
  oshimeter: {                // AnimeOshi rating data; null if no ratings yet
    score: number | null;
    rater_count: number | null; // null when below the visibility threshold
    star_breakdown: {
      '1': number; '2': number; '3': number; '4': number; '5': number;
    };
  } | null;
}
```

**Status codes:**

- `200 OK` - Anime resolved successfully
- `401 Unauthorized` - `x-api-key` header missing, invalid, or inactive
- `404 Not Found` - Anime not found for the given identifier, or episode not found for the given `episode_number`

**Notes:**

- `x-api-key` is required on every request — issued per integrator
- `identifier` is resolved as a numeric ID first (when the value is purely numeric); non-numeric values are resolved as a slug
- Only published anime (`is_published = true`) are resolved — unpublished titles return `404`
- Adult titles (`is_adult = true`) are resolved — direct id/slug/MAL-id lookup is not adult-gated, so any entry that can appear on a user's watchlist can be resolved
- When `episode_number` is provided and the episode does not exist, `404` is returned (not a null `episode_id`)
- The `utm_source` in the returned URL is bound to your API key — it identifies your integration in animeoshi analytics
- URL format (no episode): `https://www.animeoshi.com/anime/<slug>?utm_source=<your-source>`
- URL format (with episode): `https://www.animeoshi.com/anime/<slug>/episode/<episode_number>?utm_source=<your-source>`
- `oshimeter` is `null` when the anime has no ratings yet; `rater_count` (not `score`) is nulled when below the visibility threshold
- When `episode_number` is provided, `oshimeter` reflects that **episode's own** rating cache instead of the anime's

**Examples:**

```bash
# Resolve by internal ID
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external/743814481"

# Resolve by slug
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external/tayo-the-little-bus-season-4"

# Resolve with episode
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/anime/external/tayo-the-little-bus-season-4?episode_number=1"

# Response (without episode_number)
{
  "id": 743814481,
  "slug": "tayo-the-little-bus-season-4",
  "episode_id": null,
  "url": "https://www.animeoshi.com/anime/tayo-the-little-bus-season-4?utm_source=<your-source>",
  "image": "https://media.animeoshi.com/anime/images/legacy-upscaled/743814481.jpg",
  "mal_id": 38074,
  "anilist_id": 188058,
  "episode_count": 26,
  "season": "Summer 2016",
  "release_date": "2016-08-31",
  "status": "Completed",
  "oshimeter": {
    "score": 60,
    "rater_count": null,
    "star_breakdown": { "1": 0, "2": 0, "3": 1, "4": 0, "5": 0 }
  }
}
```

---

# User Watchlist

## Get Watchlist by Username

`GET https://www.animeoshi.com/api/anime/v1/external/watchlist/{username}`

Authentication: API key required — send the issued key via the `x-api-key` request header on every request.

**Headers**

- `x-api-key: <your-api-key>` *(required)*

**Path Parameters**

- `username: string` - animeoshi.com username

**Query Parameters**

- `status?: string` - filter by watchlist status; omit to return all statuses. Valid values: `currently-watching`, `want-to-watch`, `completed`, `dropped`, `on-hold`
- `cursor?: string` - pagination cursor from a previous response's `next_cursor`
- `limit?: number` - number of items per page *(default: 20)*
- `include_adult?: boolean` - include adult-rated titles *(default: false)*

**Response**

Top-level array of watchlist items. Each item embeds a `cursor` field — pass the last item's `cursor` as the `cursor` query param to fetch the next page.

```ts
{
  id: number;           // Internal anime ID
  title: string;        // Anime title
  slug: string;         // Anime slug
  image: string;        // Cover image URL
  url: string;          // animeoshi.com URL with utm_source
  mal_id: number | null;     // MyAnimeList ID
  anilist_id: number | null; // AniList ID
  status: string;       // Watchlist status (e.g. "Completed", "Currently Watching")
  episode_count: number; // User's episode progress
  oshimeter: {          // AnimeOshi rating data; null if no ratings yet
    score: number | null;      // Aggregated score (0–10)
    rater_count: number;       // Number of raters
    star_breakdown: {          // Distribution across 5-star buckets
      '1': number; '2': number; '3': number; '4': number; '5': number;
    };
  } | null;
  release_date: string | null; // Air date in YYYY-MM-DD format; null if unknown
  season: string | null;       // Season label e.g. "Spring 2002"; null if unknown
  user_rating: {        // The watchlist owner's own submitted rating; null if not rated
    score: number | null;    // 0–100 wire scale (multiples of 10)
    verified: boolean;       // Verified-rating badge
    rate_date: string | null; // Date the rating was submitted, YYYY-MM-DD; null if unset
  } | null;
  cursor: string;       // Pagination cursor — pass as `cursor` on the next request
}[]
```

**Status codes:**

- `200 OK` - Watchlist returned successfully (empty array if user has no entries)
- `400 Bad Request` - Invalid `status` value
- `401 Unauthorized` - `x-api-key` header missing, invalid, or inactive
- `404 Not Found` - Username not found

**Notes:**

- Results are ordered alphabetically by title
- The `utm_source` in each URL is bound to your API key
- When the returned array is shorter than `limit`, you have reached the last page
- Adult titles are excluded by default; pass `include_adult=true` to include them
- `user_rating` is `null` when the watchlist owner hasn't rated that anime, or when their rating is flagged (under moderation review); it never includes review text or spoiler content

**Examples:**

```bash
# Get full watchlist
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/external/watchlist/someuser"

# Filter by status
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/external/watchlist/someuser?status=completed"

# Paginate — pass cursor from last item of previous page
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/external/watchlist/someuser?limit=20&cursor=Naruto"

# Response
[
  {
    "id": 222242443,
    "title": "Naruto",
    "slug": "naruto",
    "image": "https://media.animeoshi.com/anime/images/legacy-upscaled/222242443.jpg",
    "url": "https://www.animeoshi.com/anime/naruto?utm_source=<your-source>",
    "mal_id": 20,
    "anilist_id": 20,
    "status": "Completed",
    "episode_count": 220,
    "oshimeter": {
      "score": 8.4,
      "rater_count": 1523,
      "star_breakdown": { "1": 12, "2": 45, "3": 210, "4": 830, "5": 426 }
    },
    "release_date": "2002-10-03",
    "season": "Fall 2002",
    "user_rating": {
      "score": 90,
      "verified": true,
      "rate_date": "2023-05-12"
    },
    "cursor": "Naruto"
  }
]
```

---

# Anime Search

## Search Anime

`GET https://www.animeoshi.com/api/anime/v1/external/search/anime`

Authentication: API key required — send the issued key via the `x-api-key` request header on every request.

**Headers**

- `x-api-key: <your-api-key>` *(required)*

Search anime by title using full-text search — the same algorithm powering the native animeoshi.com search. Results are ordered by relevance (popularity-weighted FTS ranking). Supports cursor-based pagination.

**Query Parameters**

- `q: string` - search query *(required)*
- `cursor?: string` - pagination cursor from a previous response item's `cursor` field; omit for the first page
- `limit?: number` - number of items per page *(default: 20, max: 100)*
- `include_adult?: boolean` - include adult-rated titles *(default: false)*

**Response**

Top-level array of anime items. Each item embeds a `cursor` field — pass the last item's `cursor` as the `cursor` query param to fetch the next page.

```ts
{
  id: number;                // Internal anime ID
  title: string;             // Anime title
  slug: string;              // Anime slug
  image: string;             // Cover image URL
  url: string;               // animeoshi.com URL with utm_source
  mal_id: number | null;     // MyAnimeList ID
  anilist_id: number | null; // AniList ID
  type: string | null;       // Anime type (TV, Movie, OVA, ONA, Special, etc.)
  episodes: number | null;   // Total episode count
  release_year: number | null; // Year of first air
  one_liner: string | null;  // Short description
  oshimeter: {               // AnimeOshi rating data; null if no ratings yet
    score: number | null;      // Aggregated score (0–10)
    rater_count: number;       // Number of raters
    star_breakdown: {          // Distribution across 5-star buckets
      '1': number; '2': number; '3': number; '4': number; '5': number;
    };
  } | null;
  release_date: string | null; // Air date in YYYY-MM-DD format; null if unknown
  season: string | null;       // Season label e.g. "Spring 2002"; null if unknown
  cursor: string;            // Pagination cursor — pass as `cursor` on the next request
}[]
```

**Status codes:**

- `200 OK` - Search results returned (empty array if no matches)
- `400 Bad Request` - Missing or empty `q`, `limit` out of range, or invalid `cursor`
- `401 Unauthorized` - `x-api-key` header missing, invalid, or inactive

**Notes:**

- Results are ordered by relevance — same ranking algorithm as `/search/anime` (popularity-weighted FTS)
- The `utm_source` in each URL is bound to your API key
- When the returned array is shorter than `limit`, you have reached the last page
- Adult titles are excluded by default; pass `include_adult=true` to include them
- `limit` is capped at 100 per request

**Examples:**

```bash
# Search for anime
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/external/search/anime?q=naruto"

# Paginate — pass cursor from last item of previous page
curl -H "x-api-key: <your-api-key>" \
  "https://www.animeoshi.com/api/anime/v1/external/search/anime?q=naruto&limit=20&cursor=19"

# Response
[
  {
    "id": 222242443,
    "title": "Naruto",
    "slug": "naruto",
    "image": "https://media.animeoshi.com/anime/images/legacy-upscaled/222242443.jpg",
    "url": "https://www.animeoshi.com/anime/naruto?utm_source=<your-source>",
    "mal_id": 20,
    "anilist_id": 20,
    "type": "TV",
    "episodes": 220,
    "release_year": 2002,
    "one_liner": "A young ninja seeks recognition and dreams of becoming the Hokage.",
    "oshimeter": {
      "score": 8.4,
      "rater_count": 1523,
      "star_breakdown": { "1": 12, "2": 45, "3": 210, "4": 830, "5": 426 }
    },
    "release_date": "2002-10-03",
    "season": "Fall 2002",
    "cursor": "0"
  },
  ...
]
```

---

# OAuth 2.0 — Per-User Watchlist Sync

For integrations that act **on behalf of an AnimeOshi user** (reading and updating *their* watchlist and ratings), instead of the read-only `x-api-key` endpoints above. Built for tracker-sync tools (e.g. MAL-Sync); available to any registered integrator.

## Flow Overview

Standard **OAuth 2.0 authorization code + PKCE (S256)**. Public client — there is **no client secret**.

1. **Onboarding (once):** we register your `client_id` and redirect URI(s). Provided during onboarding, alongside your `x-api-key`.
2. **Authorize:** direct the user's browser to the consent page with your PKCE challenge:

   `https://www.animeoshi.com/oauth/consent?response_type=code&client_id=<your-client-id>&redirect_uri=<your-redirect-uri>&code_challenge=<S256(verifier)>&code_challenge_method=S256&state=<random>`

   The user signs in to AnimeOshi and approves; the browser is redirected to your `redirect_uri` with `?code=...&state=...`. Validate `state` fail-closed.
3. **Exchange:** `POST /oauth/token` with the code + your PKCE verifier → access token + refresh token.
4. **Call the API:** send `Authorization: Bearer <access_token>` on the `/external/*` endpoints below.
5. **Refresh:** access tokens live **15 minutes**. Refresh via `POST /oauth/token` — rotation is enforced, **always store the new `refresh_token` from every response**.

Key properties:

- Authorization codes: single-use, 5-minute expiry. A failed exchange burns the code — restart the flow.
- Refresh tokens: rotate on every use; a rotated-out token presented outside a short grace window revokes the whole chain (theft signal). Idle chains expire after 90 days without use; active integrations never re-prompt the user.
- Users can revoke your access anytime from their AnimeOshi settings — handle `invalid_grant` on refresh by restarting authorization.
- No scoping: a token grants access to all `/external/*` OAuth endpoints for that user (watchlist read/write, rating read/set, profile), and nothing else.

## Exchange Authorization Code / Refresh Token

`POST https://www.animeoshi.com/api/anime/v1/oauth/token`

Authentication: none — public endpoint; possession of the code+verifier or refresh token is the credential.

**Headers**

- `Content-Type: application/x-www-form-urlencoded` *(recommended, per RFC 6749; `application/json` also accepted)*

**Body (grant_type=authorization_code)**

- `grant_type: 'authorization_code'`
- `client_id: string`
- `code: string` — from the redirect
- `code_verifier: string` — your PKCE verifier
- `redirect_uri: string` — must equal the one used in the authorize request

**Body (grant_type=refresh_token)**

- `grant_type: 'refresh_token'`
- `client_id: string`
- `refresh_token: string`

**Response**

```ts
{
  access_token: string;   // RS256 JWT, 15 min
  refresh_token: string;  // NEW token — always replace your stored one
  token_type: 'Bearer';
  expires_in: number;     // seconds (900)
}
```

**Status codes:**

- `200 OK`
- `400 Bad Request` — `invalid_grant` (bad/expired/replayed code, PKCE mismatch, revoked/expired refresh token), `unsupported_grant_type`
- `401 Unauthorized` — unknown or inactive `client_id`

**Examples:**

```bash
# Exchange code
curl -X POST "https://www.animeoshi.com/api/anime/v1/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&client_id=<your-client-id>&code=<code>&code_verifier=<verifier>&redirect_uri=<your-redirect-uri>"

# Refresh
curl -X POST "https://www.animeoshi.com/api/anime/v1/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token&client_id=<your-client-id>&refresh_token=<refresh_token>"
```

## Get My Watchlist

`GET https://www.animeoshi.com/api/anime/v1/external/watchlist`

Authentication: OAuth access token required — send it via the `Authorization` header on every request.

**Headers**

- `Authorization: Bearer <access_token>` *(required)*

**Query Parameters**

- `anime_id?: number` - single-entry lookup: returns a 0-or-1 item array (empty = not on the user's list). When set, `status`/`cursor`/`limit` are ignored.
- `status?: string` - filter by watchlist status; omit to return all statuses. Accepts either the slug form (`currently-watching`, `want-to-watch`, `completed`, `dropped`, `on-hold`) or the display form (`Currently Watching`, `Want to Watch`, `Completed`, `Dropped`, `On Hold`)
- `cursor?: string` - title cursor from a previous page's last item
- `limit?: number` - page size *(default: 20, max: 100)*

**Response**

```ts
{
  anime_id: number;          // Internal anime ID
  title: string;
  slug: string;              // Anime slug
  image: string;             // Cover image URL
  url: string;               // animeoshi.com anime page URL with utm_source
  mal_id: number | null;     // MyAnimeList ID
  anilist_id: number | null; // AniList ID
  status: string;            // 'Currently Watching' | 'Completed' | 'On Hold' | 'Dropped' | 'Want to Watch'
  episode_count: number;     // User's watched-episode progress
  total_episodes: number;    // The anime's total episode count; 0 when unknown
  user_rating: {             // Your user's own rating; null when unrated (or flagged under moderation review)
    score: number | null;    // 0–100 in multiples of 10 (10 = ½★, 100 = 5★); null when the anime is not currently rateable
    verified: boolean;       // captcha-verified badge — always false for ratings written via this API
    rate_date: string | null; // YYYY-MM-DD
  } | null;
  updated_at: string | null;
  cursor: string;            // pass as `cursor` on the next request
}[]
```

**Status codes:** `200`, `400` (bad limit or invalid `status` value), `401` (missing/invalid token)

**Notes:**

- The acting user is always the token's subject — there is no user parameter (this distinguishes it from the `x-api-key` read `GET /external/watchlist/{username}` above)
- Results are ordered alphabetically by title; when the returned array is shorter than `limit`, you have reached the last page
- The `utm_source` in each URL is your `client_id` (e.g. `utm_source=malsync`) — it identifies your integration in animeoshi analytics

## Upsert a Watchlist Entry (sync write)

`POST https://www.animeoshi.com/api/anime/v1/external/watchlist`

Authentication: OAuth access token required — send it via the `Authorization` header on every request.

**Headers**

- `Authorization: Bearer <access_token>` *(required)*

**Request Body**

```ts
{
  anime_id?: number;      // one of anime_id / mal_id required
  mal_id?: number;        // resolve by MyAnimeList ID
  status?: string;        // display string, see above
  mal_status?: number;    // alternative: 1=Currently Watching, 2=Completed, 3=On Hold, 4=Dropped, 6=Want to Watch
  episode_number?: number; // set-to-exact in both directions: lower values un-watch episodes above it, 0 clears progress; clamped to the anime's total
}
```

**Response**

```ts
{
  anime_id: number;
  status: string;
  episode_count: number | null; // the progress actually stored (exact value written, or the anime's total when status is Completed)
  created: boolean;   // true = new entry, false = updated existing
}
```

**Status codes:** `200`, `400` (neither id given, invalid status, new entry without status), `401`, `404` (anime unknown by either identifier)

**Notes:**

- Designed for tracker mirroring — validation is sync-shaped: `episode_number` above the anime's total is clamped (never rejected), and all status transitions are allowed
- `episode_number` is set-to-exact-value in both directions: a lower value un-watches the episodes above it, and `0` clears all progress
- To lower progress on a `Completed` entry, send the lower `episode_number` together with a non-`Completed` status (`Completed` always forces progress to the total)
- `Completed` sets progress to the anime's total episodes; the caller's `episode_number` is ignored in that case
- Status (either form) is required when the anime is not yet on the list; omitting it on an existing entry performs a progress-only update
- Writes fire the same side effects as native app updates (points, episode tracker, counters)

**Example:**

```bash
curl -X POST "https://www.animeoshi.com/api/anime/v1/external/watchlist" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"mal_id": 5114, "mal_status": 1, "episode_number": 12}'
```

## Remove a Watchlist Entry

`DELETE https://www.animeoshi.com/api/anime/v1/external/watchlist/{anime_id}`

Authentication: OAuth access token required — send it via the `Authorization` header on every request.

**Headers**

- `Authorization: Bearer <access_token>` *(required)*

**Path Parameters**

- `anime_id: number` - internal anime ID (resolve from `mal_id` via the External ID Resolution endpoint above)

**Status codes:** `204` (removed), `401`, `404` (not on the user's list)

## Set My Rating (sync write)

`POST https://www.animeoshi.com/api/anime/v1/external/rating`

Authentication: OAuth access token required — send it via the `Authorization` header on every request.

**Headers**

- `Authorization: Bearer <access_token>` *(required)*

**Request Body**

```ts
{
  anime_id?: number;   // one of anime_id / mal_id required
  mal_id?: number;     // resolve by MyAnimeList ID
  score: number;       // 10–100 in multiples of 10 (10 = ½★, 100 = 5★) — overwrites the animeoshi rating; 0 = no-op (existing rating kept)
}
```

**Response**

```ts
{
  anime_id: number;
  score: number | null;  // the user's stored score after this call; null when unrated
}
```

**Status codes:** `200`, `400` (neither id given; score not a multiple of 10 in 0–100; anime not rateable), `401`, `404` (anime unknown by either identifier)

**Notes:**

- Only **Completed** and **Ongoing** (currently airing) anime are rateable — same rule as the AnimeOshi app. A score for an upcoming / cancelled / unknown-status title returns `400`; retry once the anime starts airing.
- **Overwrite, never remove:** a score your tracker holds replaces the user's animeoshi rating. A tracker with no score (`score: 0`) is a no-op — an existing animeoshi rating (and any review attached to it) is kept, and the response returns that stored score. There is no external delete for ratings; users remove ratings in the AnimeOshi app.
- Our scale is 0–100 in steps of 10 (half-stars). A 5-star widget mapping to 10/30/50/70/90 round-trips exactly; a 0–100 mode preserves half-star resolution.
- Reads: your user's own rating is returned on every `GET /external/watchlist` item as `user_rating` — there is no separate read endpoint.
- Ratings written here fire the same side effects as in-app ratings (points, aggregates, feed post) and land unverified (no captcha on this surface).
- Scope is the anime-level score only. AnimeOshi also has per-episode ratings, but they are not exposed on this surface (no tracker — MAL API included — carries episode scores today); contact us if your integration needs them.

## Get My Profile

`GET https://www.animeoshi.com/api/anime/v1/external/profile`

Authentication: OAuth access token required — send it via the `Authorization` header on every request.

**Headers**

- `Authorization: Bearer <access_token>` *(required)*

**Response**

```ts
{
  user_id: string;
  username: string | null;
  avatar: string | null;   // avatar image URL
}
```

**Status codes:** `200`, `401`, `404` (no profile)

**Notes:**

- Returns the token user's public basics — for showing "connected as" in your UI
- The `x-api-key` endpoints above remain available to OAuth integrators for public data (ID resolution, search, public watchlist reads) — the two auth schemes are independent and non-interchangeable (an API key never works on OAuth endpoints and vice versa).
- Onboarding (client registration + API key issuance): contact the AnimeOshi backend team.
