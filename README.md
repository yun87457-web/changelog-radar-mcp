# ChangelogRadar SaaS Changelogs & GitHub Releases MCP Server

Extract dated SaaS `/changelog`, `/releases`, RSS 2.0 / Atom 1.0 feeds, and GitHub Releases with breaking-change/pricing/AI/API category tags and deterministic 0 to 100 momentum scores in pure Go.

- **Docs & Live Reference:** https://yun87457-web.github.io/changelog-radar-mcp/
- **Apify Store:** https://apify.com/spiky_closet/changelog-radar-mcp
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.yun87457-web/changelog-radar-mcp
- **OpenAPI 3.0.3:** https://api.openagentgateway.shop/openapi/changelog.openapi-3.0.3.json
- **npm stdio wrapper:** `npx -y changelog-radar-mcp`
- **MCP Endpoint:** `https://linkedin.openagentgateway.shop/changelog/mcp` (read-only discovery open; tool calls require marketplace auth)

<!-- H2H_100_BENCHMARK_2027_01_02 -->
## Verified 100-Item Matched-Scale Benchmarks (2027-01-02)

Live same-scale (`100`-item target) head-to-head runs measured on `2027-01-02` across identical queries and regions (`dupes = 0` on all our runs; our figures show Apify platform compute cost, rival figures show billed run totals):

| Category | Actor | Status | Items | Time | Key Field Fill | Dupes | Cost (USD) |
| :--- | :--- | :--- | ---: | ---: | :--- | ---: | ---: |
| LinkedIn Jobs (US) | **Ours (`linkedin-jobs-scraper`, default)** | `SUCCEEDED` | `100` | `107.2s` | `salary 89.0%` · `desc 100.0%` · `ATS 46.0%` | `0` | `$0.00288` (comp) |
| LinkedIn Jobs (US) | **Ours (`linkedin-jobs-scraper`, `fastMode: true`)** | `SUCCEEDED` | `100` | **`20.94s`** | `postedAt 100.0%` · `applyUrl 100.0%` | `0` | `$0.00112` (comp) |
| LinkedIn Jobs (US) | `valig/linkedin-jobs-scraper` | `TIMED-OUT` | `90` | `183.98s` | `salary 12.22%` · `desc 100.0%` | `3` | `$0.0370` |
| LinkedIn Jobs (US) | `curious_coder/linkedin-jobs-scraper` | `SUCCEEDED` | `94` | `127.91s` | `salary 10.64%` · `desc 100.0%` | `0` | `$0.1781` |
| LinkedIn Ad Library (DE) | **Ours (`linkedin-ad-library-scraper`, `includeDetails`)** | `SUCCEEDED` | `100` | **`15.83s`** | **`clickUrl 96.0%`** · `ctas 86.0%` · `headline 86.0%` · `euDSA 100.0%` | `0` | `$0.00121` (comp) |
| LinkedIn Ad Library (DE) | `silva95gustavo/linkedin-ad-library-scraper` | `SUCCEEDED` | `99` | `245.35s` | `clickUrl 87.88%` · `ctas 81.82%` · `headline 85.86%` · `euDSA 100.0%` | `0` | `$0.3841` |
| LinkedIn Ad Library (DE) | `memo23/linkedin-ads-scraper` | `SUCCEEDED` | `10` | `5.4s` | `clickUrl 0.0%` · `ctas 0.0%` · `euDSA 0.0%` | `0` | `$0.0050` |
| Workday (NVIDIA) | **Ours (`workday-jobs-scraper`)** | `SUCCEEDED` | `100` | **`4.38s`** | **`salary 61.0%`** · **`desc 100.0%`** · `applyUrl 100.0%` | `0` | `$0.00019` (comp) |
| Workday (NVIDIA) | `glitchbound/workday-jobs-scraper` | `SUCCEEDED` | `100` | `46.29s` | `salary 0.0%` · `desc 18.0%` · `applyUrl 100.0%` | `0` | `$0.1001` |

### Free Live Dataset: 35,992 Global 4-ATS Tech Jobs (Q4 2026)

Inspect real output schema and quality before spending a cent:
- **Hugging Face:** [kannsky1/ats-jobs-36k-2026-q4](https://huggingface.co/datasets/kannsky1/ats-jobs-36k-2026-q4)
- **Kaggle:** [hyunle/ats-jobs-36k-live-tech-jobs](https://www.kaggle.com/datasets/hyunle/ats-jobs-36k-live-tech-jobs)
