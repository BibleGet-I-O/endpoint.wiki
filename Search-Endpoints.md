# Search Endpoints

The BibleGet API exposes four sibling search endpoints plus one legacy alias. They share a common response row shape (see [[Search Response Shape]]) and converge on the same `version=` idiom, but each backs onto a different retriever.

## At a glance

| Endpoint | What it searches by | When to use |
|---|---|---|
| `/v3/search/keyword` | the verse text directly, via PostgreSQL full-text search (with stemming) or regex | the user typed a word or phrase and wants to find it |
| `/v3/search/semantic` | the **meaning** of a natural-language query, via pre-computed verse embeddings | the user asked a conceptual question (e.g. *"passages about forgiveness after betrayal"*) and the exact words may not appear in the verse |
| `/v3/search/hybrid` | both: keyword (`fulltext`) **and** semantic results for the same query, fused into one ranking | the default choice for a search box: exact wording ranks high, and conceptually related verses still appear ([#112](https://github.com/BibleGet-I-O/endpoint/issues/112), PR [#175](https://github.com/BibleGet-I-O/endpoint/pull/175)) |
| `/v3/search/similar` | a specific verse's pre-computed embedding, finding other passages with similar meaning | the user has a verse in hand and wants thematically related verses |
| `/v3/search` | (legacy alias) | back-compat alias for `/v3/search/keyword`. Existing clients can keep using it; new clients should target the explicit route |

## Common parameters

| Parameter | Required | Notes |
|---|---|---|
| `version` | yes | Bible version sigla. **Comma-separated values** (e.g. `NABRE,CEI2008`) search across multiple versions; results from each share a per-version `canonical_order` partition. Keyword imposes a same-`ts_language` constraint -- mixed-language requests return `400`. Semantic and similar have no such constraint (the multilingual embedding model handles cross-language similarity natively). |
| `return` | no | Response format: `json` (default), `xml`, or `html`. Better expressed via the `Accept` header (`application/json`, `application/xml`, `text/html`). |
| `limit` | no (semantic / similar) | Maximum results. Defaults differ per endpoint. |

The `/v3/search` legacy alias accepts the additional `exactmatch=true` boolean as a synonym for `match=exact` on the keyword endpoint.

## Endpoint-specific parameters

### `/v3/search/keyword`

| Parameter | Required | Notes |
|---|---|---|
| `keyword` | yes | The query expression. Interpretation depends on `match`. |
| `match` | no | One of `fulltext` (default), `boolean`, `exact`. See [[Keyword Search Match Modes]] for syntax and examples. |
| `exactmatch` | no | Legacy boolean (`true` / `false`). When `true`, behaves as `match=exact`. New code should use `match` directly. |

### `/v3/search/semantic`

| Parameter | Required | Notes |
|---|---|---|
| `query` | yes | Natural-language query. Embedded server-side via the embedding microservice. |
| `limit` | no | Default `20`, max `100`. |
| `threshold` | no | Minimum cosine similarity (`[0.0, 1.0]`) for a verse to be included. Default `0.0`. |

Returns `503` (`application/problem+json`) if the embedding microservice is unreachable; clients should fall back to `/v3/search/keyword`.

### `/v3/search/hybrid`

| Parameter | Required | Notes |
|---|---|---|
| `query` | yes | Used for both legs: keyword search with `match=fulltext`, and semantic search with the query embedded. |
| `limit` | no | Default `20`, max `100`. Each leg fetches `min(300, max(limit × 3, 50))` candidates before fusion. |
| `k` | no | RRF constant, default `60` (positive integer). Larger `k` flattens the advantage of the top ranks. |
| `keyword_weight`, `semantic_weight` | no | Default `1.0` each. Non-negative, not both `0`. A weight of `0` skips that leg entirely; `semantic_weight=0` never calls the embedding service. |
| `model`, `threshold` | no | As for `/v3/search/semantic` (LaBSE by default). |

**Score:** fused with weighted Reciprocal Rank Fusion:

```
score(d) = Σ  wᵢ / (k + rankᵢ(d))
```

`rankᵢ(d)` is the 1-based rank of `d` in leg `i`. A leg that didn't retrieve `d` adds nothing. RRF uses ranks only, so the two legs' score scales (`ts_rank_cd` vs cosine) don't need to be comparable. `score` is the raw sum.

**Extra per-row field:** each row also carries

```jsonc
"components": {
  "keyword":  { "rank": 3,  "score": 0.0913 },  // null if keyword didn't retrieve it
  "semantic": { "rank": 11, "score": 0.4197 }   // null if semantic didn't retrieve it
}
```

**Other behaviour:**
- **Ties** on `score` are broken by the better per-leg rank, then the requested version order, then canonical order.
- **Multi-version** requests are fused globally, under the keyword endpoint's same-`ts_language` constraint.
- **Short queries** (under 4 characters) run the semantic leg only.
- **Embedding service down:** returns `503`, like `/v3/search/semantic`.

### `/v3/search/similar`

| Parameter | Required | Notes |
|---|---|---|
| `reference` | yes | Source verse, e.g. `Gen1:1`, `Ps51:3`, `1Sam3:4`. The book is resolved against the **first** version listed in `version=`. |
| `limit` | no | Default `10`, max `100`. |

For multi-version requests (`version=A,B,C`), the first listed version provides the source verse's embedding; all listed versions are searched for similar verses. The source verse itself is excluded from results across every target version.

> **Note:** the older `crossversion=true` boolean has been removed. Use `version=` with a comma-separated list to search additional versions.

## Response shape

Every endpoint returns the same envelope:

```jsonc
{
  "results": [ /* see Search Response Shape */ ],
  "errors":  [],
  "info":    { "ENDPOINT_VERSION": "3.0" }
}
```

See [[Search Response Shape]] for the per-row schema, including the `score` and `canonical_order` fields and the per-version partition rules.
