# Search Endpoints

The BibleGet API exposes three sibling search endpoints plus one legacy alias. They share a common response row shape (see [[Search Response Shape]]) and converge on the same `version=` idiom, but each backs onto a different retriever.

## At a glance

| Endpoint | What it searches by | When to use |
|---|---|---|
| `/v3/search/keyword` | the verse text directly, via PostgreSQL full-text search (with stemming) or regex | the user typed a word or phrase and wants to find it |
| `/v3/search/semantic` | the **meaning** of a natural-language query, via pre-computed verse embeddings | the user asked a conceptual question (e.g. *"passages about forgiveness after betrayal"*) and the exact words may not appear in the verse |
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
