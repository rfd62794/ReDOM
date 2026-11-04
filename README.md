# ReDOM

Extract flat records from HTML where the meaning lives in position.

Some web pages put a record's context above it, not on it. A transaction list shows a date header, then a run of rows with no date of their own:

```html
<h2>Yesterday</h2>
<div class="transaction"><span class="desc">Corner Market</span><span class="amount">-$42.13</span></div>
<div class="transaction"><span class="desc">Sample Coffee Co</span><span class="amount">-$5.67</span></div>

<h2>Thursday, April 9th</h2>
<div class="transaction"><span class="desc">Direct Deposit</span><span class="amount">+$1,250.00</span></div>
```

Scraping the rows gives you amounts with no dates. ReDOM walks the page in document order, remembers the most recent header, and attaches it to every row that follows. You describe the page in a small YAML schema, and the engine stays generic.

The write-up: [The Date Was Forty Rows Away From the Transaction](https://blog.rfditservices.com/2026/10/11/the-date-was-forty-rows-away-from-the-transaction/).

## Example

`schema.yaml`:

```yaml
source: my_transactions
reference_date: "2026-04-15"     # what "Yesterday" and "Today" resolve against
anchors:
  - selector: "h2"
    role: date_header
    resolve: relative_date        # "Yesterday", "Thursday, April 9th" → ISO date
record_selector: ".transaction"
inherits: date_header
fields:
  - name: description
    selector: ".desc"
    kind: string
  - name: amount
    selector: ".amount"
    kind: currency                # strips $ and commas, keeps the sign
on_unresolved: flag
```

```python
from redom import load_schema, extract

schema = load_schema("schema.yaml")
for record in extract(schema, open("page.html", encoding="utf-8").read()):
    print(record.context.get("date_header"), record.fields, record.unresolved)
```

```
2026-04-14 {'description': 'Corner Market', 'amount': '-42.13'} False
2026-04-14 {'description': 'Sample Coffee Co', 'amount': '-5.67'} False
2026-04-09 {'description': 'Direct Deposit', 'amount': '+1250.00'} False
```

A row that appears before any header comes back with `unresolved=True`, so a missing date is visible instead of silently wrong.

## How it works

- `redom/types.py`: frozen dataclasses for the schema and the `Record` it returns (`fields`, `context`, `unresolved`).
- `redom/schema.py`: loads YAML and rejects unknown values. Field kinds are `string`, `currency` and `date`; anchor resolution is `literal` or `relative_date`.
- `redom/engine.py`: `extract(schema, html)` is a pure function. It never reads the clock or the network, so the same input always gives the same output. Relative dates resolve against the schema's `reference_date`.

Selectors support tag names, `#id`, `.class`, chained classes (`.flex.flex-col`) and tag plus classes (`a.group.flex`), which covers Tailwind-style markup. Field selectors inside a record use BeautifulSoup's CSS `select_one`.

The `schemas/` folder has one real-world schema, written for a bank's transaction page. The test fixtures are synthetic: made-up merchants and amounts in the same page structure.

## Install and test

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/rfd62794/ReDOM
cd ReDOM
uv sync --extra dev
uv run pytest
```

9 tests: schema validation, tag-plus-class selectors, date reattachment, relative and absolute dates, the unresolved flag, and purity.

## Status and limits

Phase 1 is complete. Known limits:

- Only `on_unresolved: flag` is implemented. `skip` and `error` are accepted by the schema but behave like `flag`.
- One anchor role is inherited per schema.
- The `date` field kind passes text through unchanged.
- `scripts/` holds one-off analysis scripts from building the first schema. They are not part of the package.
