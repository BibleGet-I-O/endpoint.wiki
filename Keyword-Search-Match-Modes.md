# Keyword Search Match Modes

The `match` parameter on `/v3/search/keyword` selects the matching strategy. Three modes are currently implemented: `fulltext` (default), `boolean`, and `exact`. They differ in syntax, stemming behavior, and minimum keyword length.

## At a glance

| `match=` | Backing query | Stemming | Min length | Operator surface |
|---|---|---|---|---|
| `fulltext` (default) | `websearch_to_tsquery` | yes | 4 chars | quoted phrases `"..."`, `OR`, leading `-` for NOT |
| `boolean` | `to_tsquery` | yes | 4 chars | `&` `\|` `!` `<->` `:*` `( )` |
| `exact` | regex word-boundary (`text_plain ~* '\y...\y'`) | no | none | none -- literal match |

All three modes search the `text_plain` column, i.e. the verse text with the edition's layout tags removed (see [[Database Schema#postgresql-only-columns]]). So `LORD` matches NABRE's `L<sm>ORD</sm>`, a phrase that runs across two poetic lines matches, and tag names such as `pof` never match.

The 4-character minimum on `fulltext` and `boolean` is enforced *after* stripping operator characters from the input, so `"a"` (1 character) is rejected but `"abcd"` (4 characters) is accepted. For shorter literal lookups, use `match=exact`.

## `match=fulltext` (default)

Backed by PostgreSQL's [`websearch_to_tsquery`](https://www.postgresql.org/docs/current/textsearch-controls.html#TEXTSEARCH-PARSING-QUERIES). Designed for user-friendly natural-language input -- the same syntax familiar from web search engines.

```
GET /v3/search/keyword?keyword=light&version=NABRE
GET /v3/search/keyword?keyword=love%20your%20neighbor&version=NABRE
GET /v3/search/keyword?keyword=%22kingdom%20of%20heaven%22&version=NABRE
GET /v3/search/keyword?keyword=light%20OR%20darkness&version=NABRE
GET /v3/search/keyword?keyword=light%20-darkness&version=NABRE
```

| Input | Meaning |
|---|---|
| `light` | matches verses containing `light` or any stemmed inflection (`lights`, `lighting`, ...) |
| `love your neighbor` | implicit AND: each token must be present (in any order) |
| `"kingdom of heaven"` | exact phrase, allowing for stemming of each word |
| `light OR darkness` | matches either lexeme |
| `light -darkness` | `light` present, `darkness` absent |

Stemming is applied via the version's configured dictionary (the `ts_language` column in `versions_available` -- `english`, `italian`, `simple`, etc.). A query for `creat` will match `create`, `created`, `creator`, etc.

### Score

Each result row includes a `score: float|null` -- the PostgreSQL `ts_rank_cd` cover-density score, raw. Higher means more relevant. Scores are query-relative and not portable across queries. See [[Search Response Shape]].

## `match=boolean`

Backed by PostgreSQL's [`to_tsquery`](https://www.postgresql.org/docs/current/textsearch-controls.html#TEXTSEARCH-PARSING-QUERIES). Designed for power users who want explicit boolean operators including phrase distance and prefix matching.

### Operators

| Operator | Meaning | Example |
|---|---|---|
| `&` | AND | `light & dark` |
| `\|` | OR | `creation \| destruction` |
| `!` | NOT | `light & !destroy` |
| `<->` | followed-by (adjacent) | `kingdom <-> heaven` |
| `<N>` | within N tokens | `love <2> neighbor` |
| `:*` | prefix match | `creat:*` matches `create`, `created`, `creator`... |
| `( )` | grouping | `(love \| mercy) & God` |

Operands are stemmed individually (per the version's dictionary), but no operator is implicit -- two adjacent words without an operator between them is a parse error. For natural-language input, use `match=fulltext`.

### Examples

```
GET /v3/search/keyword?keyword=light%20%26%20dark&version=NABRE&match=boolean
GET /v3/search/keyword?keyword=creation%20%7C%20destruction&version=NABRE&match=boolean
GET /v3/search/keyword?keyword=kingdom%20%3C-%3E%20heaven&version=NABRE&match=boolean
GET /v3/search/keyword?keyword=(love%20%7C%20mercy)%20%26%20God&version=NABRE&match=boolean
GET /v3/search/keyword?keyword=creat%3A*&version=NABRE&match=boolean
```

### URL-encoding

Boolean operators collide with URL syntax and **must** be percent-encoded in query strings:

| Character | Encoded | Notes |
|---|---|---|
| `&` | `%26` | unencoded `&` is the query-string separator |
| `\|` | `%7C` | unencoded `\|` is invalid in URLs per RFC 3986 |
| `!` | `%21` | usually safe but encode for portability |
| `<` `>` | `%3C` `%3E` | required |
| `:` | `%3A` | required when adjacent to `*` |
| `*` | `%2A` | required when used as a prefix marker |
| `( )` | `%28` `%29` | required |

`POST` requests with `application/x-www-form-urlencoded` bodies sidestep the `&` separator collision. JSON bodies sidestep all of it.

### Score

Same as `fulltext`: raw `ts_rank_cd`, query-relative.

## `match=exact`

Backed by PostgreSQL's regex word-boundary operator: `text_plain ~* ('\y' || ? || '\y')`. Case-insensitive literal match, no stemming, no minimum length.

```
GET /v3/search/keyword?keyword=God&version=NABRE&match=exact
GET /v3/search/keyword?keyword=YHWH&version=NABRE&match=exact
GET /v3/search/keyword?keyword=Mt&version=NABRE&match=exact
```

Use this mode when:

- The keyword is shorter than 4 characters (`fulltext` and `boolean` reject those).
- Stemming would produce false positives (e.g. searching `God` should not match `goddess`).
- You want literal-character matching without operator interpretation.

Regex metacharacters in the input are escaped automatically -- `Foo.Bar` is matched as the literal seven characters, not as a regex `.`.

### Score

`match=exact` produces no relevance signal. `score` is `null` for every row. Results are returned in the version's canonical order.

## Legacy `exactmatch=true`

The legacy alias `/v3/search` (and the `/v3/search/keyword` endpoint itself for back-compat) accepts `exactmatch=true` as a synonym for `match=exact`. New code should use `match` directly.

```
# These are equivalent:
GET /v3/search?keyword=God&version=NABRE&exactmatch=true
GET /v3/search/keyword?keyword=God&version=NABRE&match=exact
```

## See also

- [[Search Endpoints]] -- overview of all four search routes
- [[Search Response Shape]] -- result row schema, `score`, `canonical_order`
