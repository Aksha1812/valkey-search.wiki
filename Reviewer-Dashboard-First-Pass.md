# First-pass reviewers

_PRs grouped by their first-pass reviewer, sorted by priority. Last run: **2026-08-31 20:24 UTC**._

[← Back to dashboard](Reviewer-Dashboard)

## @Aksha1812 — 14 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#997](https://github.com/valkey-io/valkey-search/pull/997) | Fix GROUPBY to implicitly load group key fields without explicit LOAD | @cnuthalapati | 1 | 🤖 auto | Commented | ☐ | — |
| [#1075](https://github.com/valkey-io/valkey-search/pull/1075) | Fix TAG indexing of non UTF-8 data | @bandalgomsu | 1 | 🤖 auto | Pending | ☐ | — |
| [#1090](https://github.com/valkey-io/valkey-search/pull/1090) | Fix AS parameter substitution for vector score aliases | @bandalgomsu | 1 | ✋ manual | Commented | ☐ | — |
| [#1196](https://github.com/valkey-io/valkey-search/pull/1196) | Allow indexing the same field as both TEXT and TAG (#1195) | @allenss-amazon | 1 | ✋ manual | Changes req. | ☐ | — |
| [#1263](https://github.com/valkey-io/valkey-search/pull/1263) | feat: introduce multi-language support for 12 snowball stemmer languages  | @neerajr0 | 1 | ✋ manual | Commented | ☐ | — |
| [#1279](https://github.com/valkey-io/valkey-search/pull/1279) | RFC for multi-language support in FTS | @neerajr0 | 1 | 🤖 auto | Pending | ☐ | — |
| [#1239](https://github.com/valkey-io/valkey-search/pull/1239) | Extended testing of expression engine. Change from redis_stack to redis:latest | @allenss-amazon | 2 | 🤖 auto | Pending | ☐ | — |
| [#1297](https://github.com/valkey-io/valkey-search/pull/1297) | optimize FixedSizeAllocator with lock-free atomic bitvector per chunk | @yairgott | 2 | 🤖 auto | Pending | ☐ | — |
| [#762](https://github.com/valkey-io/valkey-search/pull/762) | Add debug command to print redacted overview of indexes | @daddaman-amz | 3 | 🤖 auto | Pending | ☐ | — |
| [#948](https://github.com/valkey-io/valkey-search/pull/948) | feat: add Count Distinctish reducer to FT.Aggregate groupby stage | @rileydes-improving | 3 | 🤖 auto | Pending | ☐ | — |
| [#1129](https://github.com/valkey-io/valkey-search/pull/1129) | Startup validation for numeric config ranges | @BCathcart | 3 | 🤖 auto | Commented | ☐ | — |
| [#1225](https://github.com/valkey-io/valkey-search/pull/1225) | Modernize and standardize build system | @mnunberg1 | 3 | ✋ manual | Commented | ☐ | — |
| [#1124](https://github.com/valkey-io/valkey-search/pull/1124) | [backport] Backport sweep for 1.0 | @valkeyrie-ops | 4 | ✋ manual | Commented | ☐ | — |
| [#1319](https://github.com/valkey-io/valkey-search/pull/1319) | ci: add Codecov workflow for unit and integration test coverage | @yairgott |  | ✋ manual | Pending | ☐ | — |

## @Frank-Gu-81 — 7 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#1001](https://github.com/valkey-io/valkey-search/pull/1001) | Implement FLOAT16 and BFLOAT16 | @allenss-amazon | 1 | 🤖 auto | Commented | ☐ | — |
| [#1084](https://github.com/valkey-io/valkey-search/pull/1084) | Implement Renaming in LOAD clause of FT.AGGREGATE (COMPATIBILTY) PLUS FIX JSON on LOAD clause | @allenss-amazon | 1 | 🤖 auto | Commented | ☐ | — |
| [#1287](https://github.com/valkey-io/valkey-search/pull/1287) | Scoring: BM25STD for text, numeric and tag | @boda26 | 1 | 🤖 auto | Approved | ☐ | — |
| [#800](https://github.com/valkey-io/valkey-search/pull/800) | Implement command info | @allenss-amazon | 2 | 🤖 auto | Commented | ☐ | — |
| [#1218](https://github.com/valkey-io/valkey-search/pull/1218) | Support field-scoped text group @field:(a\|b\|c) (#1214) | @Aksha1812 | 2 | 🤖 auto | Pending | ☐ | — |
| [#922](https://github.com/valkey-io/valkey-search/pull/922) | Implement AFL fuzzing for all commands and query and expression parsers. | @allenss-amazon | 3 | 🤖 auto | Pending | ☐ | — |
| [#967](https://github.com/valkey-io/valkey-search/pull/967) | feat: Implement INKEYS parameter for FT.SEARCH | @rileydes-improving | 3 | 🤖 auto | Commented | ☐ | — |

## @VoletiRam — 5 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#924](https://github.com/valkey-io/valkey-search/pull/924) | Fix normalize json wildcard string-array values for TAG indexing | @bandalgomsu | 1 | 🤖 auto | Pending | ☐ | — |
| [#1292](https://github.com/valkey-io/valkey-search/pull/1292) | Avoid main-thread deadlock when draining the multi/exec queue during a fork | @txchmechanicus | 1 | 🤖 auto | Pending | ☐ | — |
| [#1184](https://github.com/valkey-io/valkey-search/pull/1184) | feat: implement alias commands | @rileydes-improving | 2 | 🤖 auto | Pending | ☐ | — |
| [#983](https://github.com/valkey-io/valkey-search/pull/983) | feat: Implement INFIELDs parameter for FT.SEARCH | @rileydes-improving | 3 | 🤖 auto | Pending | ☐ | — |
| [#1095](https://github.com/valkey-io/valkey-search/pull/1095) | [backport] Backport sweep for 1.1 | @valkeyrie-ops | 4 | 🤖 auto | Pending | ☐ | — |

## @boda26 — 6 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#1083](https://github.com/valkey-io/valkey-search/pull/1083) | FT.Hybrid Initial Implementation | @allenss-amazon | 1 | 🤖 auto | Commented | ☐ | — |
| [#1217](https://github.com/valkey-io/valkey-search/pull/1217) | Fix SORTBY with NOCONTENT returning unsorted results (#1215) | @Aksha1812 | 1 | 🤖 auto | Commented | ☐ | — |
| [#1263](https://github.com/valkey-io/valkey-search/pull/1263) | feat: introduce multi-language support for 12 snowball stemmer languages  | @neerajr0 | 1 | 🤖 auto | Approved | ☐ | — |
| [#949](https://github.com/valkey-io/valkey-search/pull/949) | feat: add Random Sample reducer to FT.Aggregate groupby stage | @rileydes-improving | 3 | 🤖 auto | Pending | ☐ | — |
| [#1000](https://github.com/valkey-io/valkey-search/pull/1000) | Add INDEXSTATS to ft._debug command | @allenss-amazon | 3 | 🤖 auto | Approved | ☐ | — |
| [#1139](https://github.com/valkey-io/valkey-search/pull/1139) | Fix ThreadPool suspend/resume hang from stale thread count | @allenss-amazon | 3 | 🤖 auto | Commented | ☐ | — |

## @mnunberg1 — 8 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#1204](https://github.com/valkey-io/valkey-search/pull/1204) | Remove continue in OnFlushDBEnded, to async free when recreate fails | @KarthikSubbarao | 1 | 🤖 auto | Pending | ☐ | — |
| [#1277](https://github.com/valkey-io/valkey-search/pull/1277) | rdb restore percent metric bug fix | @Nivesh-01 | 1 | 🤖 auto | Pending | ☐ | — |
| [#759](https://github.com/valkey-io/valkey-search/pull/759) | Handle ipv6 in coordinator | @zykovd | 2 | 🤖 auto | Pending | ☐ | — |
| [#1296](https://github.com/valkey-io/valkey-search/pull/1296) | Address inefficiency related to creating and returning tag values as `absl::flat_hash_set`  by value during predicate evaluation | @yairgott | 2 | 🤖 auto | Pending | ☐ | — |
| [#908](https://github.com/valkey-io/valkey-search/pull/908) | Support testing against external Valkey servers | @Nikhil-Manglore | 3 | 🤖 auto | Pending | ☐ | — |
| [#947](https://github.com/valkey-io/valkey-search/pull/947) | feat: add Quantile reducer to FT.Aggregate groupby stage | @rileydes-improving | 3 | 🤖 auto | Pending | ☐ | — |
| [#1236](https://github.com/valkey-io/valkey-search/pull/1236) | build change unit test removal and cmake parallelism | @Nivesh-01 | 3 | 🤖 auto | Pending | ☐ | — |
| [#1124](https://github.com/valkey-io/valkey-search/pull/1124) | [backport] Backport sweep for 1.0 | @valkeyrie-ops | 4 | 🤖 auto | Pending | ☐ | — |

## @mohanrajendran — 5 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#1090](https://github.com/valkey-io/valkey-search/pull/1090) | Fix AS parameter substitution for vector score aliases | @bandalgomsu | 1 | 🤖 auto | Pending | ☐ | — |
| [#923](https://github.com/valkey-io/valkey-search/pull/923) | Implement metric to CPU consumption for remote query | @bandalgomsu | 2 | 🤖 auto | Approved | ☐ | — |
| [#864](https://github.com/valkey-io/valkey-search/pull/864) | Implement Regex to FT._LIST command | @bandalgomsu | 3 | 🤖 auto | Approved | ☐ | — |
| [#1225](https://github.com/valkey-io/valkey-search/pull/1225) | Modernize and standardize build system | @mnunberg1 | 3 | 🤖 auto | Pending | ☐ | — |
| [#1005](https://github.com/valkey-io/valkey-search/pull/1005) | Reimplement contention processing, eliminate polling | @allenss-amazon | 4 | 🤖 auto | Pending | ☐ | — |

## @neerajr0 — 6 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#984](https://github.com/valkey-io/valkey-search/pull/984) | Implement FILTER option on FT.CREATE | @allenss-amazon | 1 | 🤖 auto | Pending | ☐ | — |
| [#1271](https://github.com/valkey-io/valkey-search/pull/1271) | Extended Array compatibility fixes | @allenss-amazon | 1 | 🤖 auto | Pending | ☐ | — |
| [#1023](https://github.com/valkey-io/valkey-search/pull/1023) | Add FT.EXPLAINCLI support | @KarthikSubbarao | 2 | 🤖 auto | Pending | ☐ | — |
| [#1193](https://github.com/valkey-io/valkey-search/pull/1193) | Optimize HNSW ChunkedArray with large-page-aligned allocation | @bandalgomsu | 2 | 🤖 auto | Pending | ☐ | — |
| [#936](https://github.com/valkey-io/valkey-search/pull/936) | Implement Index Default Timeout | @bandalgomsu | 3 | 🤖 auto | Pending | ☐ | — |
| [#1113](https://github.com/valkey-io/valkey-search/pull/1113) | LUA Scripting RFC Extension to FT.AGGREGATE | @allenss-amazon | 4 | 🤖 auto | Pending | ☐ | — |

## @zackcam — 5 PRs

| PR | Title | Author | Priority | Via | Status | Done | Notes |
|----|-------|--------|:--------:|:---:|:------:|:----:|-------|
| [#985](https://github.com/valkey-io/valkey-search/pull/985) | feat: add Vector Range query support to FT.SEARCH | @AlexFilipImproving | 1 | 🤖 auto | Pending | ☐ | — |
| [#1068](https://github.com/valkey-io/valkey-search/pull/1068) | Fixup compatibility testing to latest Redis server | @allenss-amazon | 1 | 🤖 auto | Pending | ☐ | — |
| [#1196](https://github.com/valkey-io/valkey-search/pull/1196) | Allow indexing the same field as both TEXT and TAG (#1195) | @allenss-amazon | 1 | 🤖 auto | Commented | ☐ | — |
| [#1295](https://github.com/valkey-io/valkey-search/pull/1295) | perf(query): cancel pending shards when fan-out fails | @mohanrajendran | 1 | 🤖 auto | Pending | ☐ | — |
| [#1116](https://github.com/valkey-io/valkey-search/pull/1116) | fix: save ccache only on push to prevent cross-workflow eviction | @Aksha1812 | 3 | 🤖 auto | Approved | ☐ | — |

