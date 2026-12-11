# Repairing a Copy

A **repair** replaces a copy whose storage provider stopped storing the data.
A new deal, matched by the market like any other, gets the dataset from a
**healthy SP** that still serves it — not from the client's bucket, which
may be gone by then. It runs on the PoRep Market tooling's
`client repair <deal-id>`, wrapped by `propose-filecoin-deal.sh
repair-quote` / `repair-execute`.

## When to repair, and when not to

| Situation | What to do |
|---|---|
| A copy's deal **ended** (terminated, expired) and the bucket still serves the manifest and pieces | `quote` + `execute` again with the same terms: it proposes a fresh copy from the bucket. No retrieval cost |
| A copy's SP **lost or stopped serving the data**, deal still live — or the bucket is gone | Repair (this page) |
| Still setting up copies (`execute` hasn't finished) | Not a repair: re-run `execute` |
| The deal is PRIVATE, or not paid in USDFC | Can't be repaired today (large-paid-retrievals settles in USDFC and serves private data only with an owner voucher, which repairs don't support yet). Take it to the market operator |
| The deal (or another copy of the dataset) was onboarded under the older DataCap evidence adapter | Out of scope: repairs are only supported for deals onboarded under the current SECTOR_PLACEMENT adapter, and the skill refuses the rest |

Deciding that a copy has "failed" is the client's call (with the market
operator); the skill does not diagnose SPs. `status` shows each copy's
on-chain evidence result, which is a good first signal.

## Prerequisite: retrieval-client

Repairs find and price the healthy SP with large-paid-retrievals'
`retrieval-client fetch --dry-run` — needed even to quote. It is never
given a wallet key. It needs Go to build; **ask the client before
installing Go or anything else**:

```bash
git clone https://github.com/fidlabs/large-paid-retrievals && cd large-paid-retrievals
CGO_ENABLED=0 go build -o bin/retrieval-client ./cmd/retrieval-client
# then: put bin/retrieval-client in PATH, or
export RETRIEVAL_CLIENT_PATH=/full/path/to/bin/retrieval-client
```

`setup` reports whether it is found.

## The two steps

```bash
./propose-filecoin-deal.sh repair-quote --deal <failed-deal-id>
# relay the source, the one-off retrieval cost and the new deal's monthly cost; get explicit approval
./propose-filecoin-deal.sh repair-execute --deal <failed-deal-id> \
  --source-url <source repair-quote printed> --max-retrieval-usdfc <cost it printed>
```

**`repair-quote`** — read-only. Refuses (nothing sent) when the deal can't
be repaired through the skill (see the table, and the safety checks below).
Otherwise it dry-runs `client repair`:

- looks for other providers' ACTIVE, PUBLIC deals of the same dataset (same
  piece set) whose advertised HTTP endpoint serves every piece, and quotes
  each — free sources first, then the cheapest;
- prints the **one-off retrieval cost** (0 for a free source) and simulates
  proposing the new deal with the old deal's terms (its "This will cost you"
  line is the new copy's monthly ceiling);
- prints the exact `repair-execute` command to run after approval.

If the old deal's price or duration can't be reused exactly, the tooling
says so; pass `--price-per-tib-per-month` / `--duration-months` to both
commands (only with the client's agreement — it changes the new copy's
terms).

**`repair-execute`** — moves real money; needs its own explicit approval of
what `repair-quote` showed. It re-quotes the approved source first and
**stops if the cost rose** above `--max-retrieval-usdfc`, then runs
`client repair` for real. The tooling quotes the source again when it
proposes and again when it pays, so the script answers the tooling's
questions one by one instead of with a blanket "yes": the proposal and the
retrieval deposit are confirmed only if that moment's quote is from the
approved source and its total is within `--max-retrieval-usdfc`, and any
question it doesn't recognise is answered "no". A "no" stops the tooling, so
nothing past that question is sent; a repair deal already proposed stays
on-chain and the next run (after a fresh `repair-quote` and approval)
continues it.

1. proposes the repair deal, marked on-chain as the repair of the failed
   deal (`<manifest URL>#fcss-repair-of=<deal-id>`; a URL fragment is never
   sent to the server);
2. waits up to 10 minutes for the new SP to accept (deals normally land
   `ACCEPTED` immediately; if not, re-run the same command later);
3. **paid source only:** deposits the quoted retrieval cost into the new
   SP's payee FilecoinPay account — the healthy SP's sp-proxy only accepts
   payment from the wallet that downloads, so the client can't pay it
   directly. **Not refundable through the CLI or FilecoinPay; only the SP
   can return it.** It is never made before the SP accepts;
4. `init-deal` (first month), `submit-ddo` (free source: the new SP's Curio
   downloads from the healthy SP itself; paid source: offline data for the
   new SP to download), `deposit-for-deals`.

It is resumable: a re-run finds the marked repair deal on-chain and
continues without proposing or depositing twice. On a re-run the approved
source is re-quoted by dry-running only the payment step (a full dry run
would trip over a simulated `init-deal`); if earlier deposits already cover
the cost, nothing more is paid. While the repair deal is still `PROPOSED`,
both commands stop and ask for a re-run later, so a payment never happens
without a fresh check. When the repair deal is
`ACTIVE`, both commands report the repair as done.

## What the new SP does

- **Free source:** nothing — its Curio downloads the pieces itself.
- **Paid source:** with its own tooling, as the deal payee:

  ```bash
  python3 porep_tooling_cli.py sp onboard-data <repair-deal-id> --output-dir <dir> \
    --downloader lpr --payee-key-file ./payee.key
  ```

  It waits (`Waiting for client funding: quote …, available …, short …`)
  until the client's deposit covers the quote. The skill never runs this.

## Safety checks the skill does itself

`client repair` asks some questions whose safe answer is "no". The script
answers the deal's routine questions "yes" once a human has approved, the
proposal and the retrieval deposit only within the approved source and cap,
and anything else "no". On top of that, before anything runs, the script
refuses unless it is provably safe:

- **Unmarked pending deals of the same dataset** (the tooling asks "propose
  another deal anyway?"): allowed only when they are this skill's own
  ordinary copies — same manifest URL, no repair marker. Anything else is
  refused for the client and operator to sort out.
- **`--repair-deal`** (continuing an unmarked deal as the repair) is never
  used.
- **`--allow-unverified-history` / `--allow-repeat-deposit`** are never
  used. If the tooling refuses because earlier deposits to that payee
  can't be checked or already cover the cost, take it to the operator.

## Known limitations (upstream)

- The new SP's payee account also collects that SP's earnings, and
  large-paid-retrievals has no spend cap: if the healthy SP's price rises
  mid-download, the difference comes out of those funds.
- With `--source-url` pinned, the tooling doesn't exclude the source's own
  SP when matching the repair deal. If the source is another client's copy,
  the market could match the repair to that same SP, and the client would
  pay it to retrieve from itself. The cap still holds; check the new deal's
  provider against the source before the SP starts downloading.
- The funding check counts all of the client's deposits to that payee since
  the deal was proposed, so concurrent repairs between the same client and
  SP share one budget.

After a repair, `status --manifest-url <url>` lists the repair deal as
"repair of deal N", and `fund` covers it with the rest of the wallet's deals.
