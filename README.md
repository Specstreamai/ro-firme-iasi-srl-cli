# Romanian SRL Companies in Iasi County ONRC Firme (2026 Sample)

Zero dependency MIT Python CLI and 50 row zero PII open sample extracted from the live SpecStream dataset (93,321 verified records as of December 2026). Every row includes a verifiable public source URL with zero personal emails or phone numbers.

Download the full 93,321 row CSV and Excel dataset on SpecStream:

* Full verified dataset: [https://specstream.ai/data/ro-firme-lists/firme-srl-judetul-iasi](https://specstream.ai/data/ro-firme-lists/firme-srl-judetul-iasi)
* Full vertical directory: [https://specstream.ai/data/ro-firme-lists](https://specstream.ai/data/ro-firme-lists)
* Ready CSV dataset catalog (2.515M+ buyable lists): [https://specstream.ai/data/lists](https://specstream.ai/data/lists)
* Live API and MCP documentation: [https://specstream.ai/docs/api](https://specstream.ai/docs/api)

## Usage

```bash
git clone https://github.com/Specstreamai/ro-firme-iasi-srl-cli.git
cd ro-firme-iasi-srl-cli
python3 cli.py --limit 10
python3 cli.py --search "a" --json
python3 cli.py --live
```

## Schema

| Column | Description |
|---|---|
| `Denumire firmă` | Verified field from the live SpecStream ro firme lists dataset |
| `CUI` | Verified field from the live SpecStream ro firme lists dataset |
| `Nr. Reg. Comerțului` | Verified field from the live SpecStream ro firme lists dataset |
| `Formă juridică` | Verified field from the live SpecStream ro firme lists dataset |
| `Localitate` | Verified field from the live SpecStream ro firme lists dataset |
| `Județ` | Verified field from the live SpecStream ro firme lists dataset |
| `Stare` | Verified field from the live SpecStream ro firme lists dataset |
| `Data înregistrării` | Verified field from the live SpecStream ro firme lists dataset |
| `Source` | Verified field from the live SpecStream ro firme lists dataset |

## Coverage

* Sample rows included: 50
* Total verified rows in full dataset: 93,321
* Sample license: MIT (code) and CC BY 4.0 (sample data, attribution to SpecStream at https://specstream.ai/data/ro-firme-lists)
