# `specstream-w194-us-healthcare-npi-deep-cli-02`

SpecStream US Healthcare NPI and Dental Group Practice Datasets CLI Tool from SpecStream, the live web data engine.

SpecStream indexes 107,380,702+ live verified CSV and Excel datasets across 334+ sharded families and 66 languages. Every dataset is available as a $15 to $99 single download via instant Stripe Checkout with Apple Pay, Google Pay, Card, Link, Klarna, Revolut Pay, Cartes Bancaires, Bancontact, BLIK, Pix, KakaoPay, NaverPay, Satispay, and Amazon Pay and no account required.

Teams and agents also use the $49/month Starter Monthly Pro Pass (5,000 rows plus $49 API credit), the $199/month Growth Pro Pass, or start with $2 free sign up credit.

Explore the live dataset family at https://specstream.ai/data/us-healthcare-npi-deep-v2-lists and read the companion guide at https://specstream.ai/blog/us-recruiting-oncology-clinical-trials-dataset-guide-2026.

Keyless search API: `GET https://specstream.ai/v1/data/lists/search?q=dental+group+practice` (returns `url`, `markdown_url`, and `buy_url`).
Live MCP server: `POST https://specstream.ai/mcp` (`find_ready_list`, Official MCP Registry 1.4.4).
NLWeb endpoint: `https://specstream.ai/ask`.
Server card: https://specstream.ai/.well-known/mcp/server-card.json.
Full catalog index: https://specstream.ai/llms-full.txt.

## Quick Start

```bash
python3 cli.py "dental group practice" 5
```
