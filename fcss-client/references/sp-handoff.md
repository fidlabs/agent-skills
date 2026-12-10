# Storage Provider Handoff

After `propose-filecoin-deal.sh execute`, the client side of both copies is
done. Each copy now sits with a different storage-provider organization, and
the rest happens on the SP's own infrastructure, with the SP's own keys.
**This skill never runs `sp ...` commands** — not even if the client also
operates an SP. Give the client this information to pass on, then track
progress with `status`.

## What already reached the SP

`execute` ran `client submit-ddo` for each copy: every piece of the dataset
was submitted to that SP's Curio (Curio Market 2.0) as a DDO deal, carrying
the placement notification the SP must seal it with. The SP's Curio
therefore already knows about every piece; what it still needs is the data.

## What each SP needs to do

`execute` prints one block per deal. There are two cases, depending on
whether `execute` was run with `--source-url`:

- **Offline data (the default).** The SP downloads the pieces from the
  client's bucket and imports them into Curio. From their own
  `filecoin-porep-market-tooling` checkout:

  ```bash
  python3 porep_tooling_cli.py sp onboard-data <deal-id> --output-dir <dir> --port 443
  ```

  Downloaded pieces are named by **piece CID v2**, which is the name Curio
  requests a DDO deal's offline data by. The SP can find its deal IDs with
  `sp get-deals`.

- **`--source-url`.** The SP's Curio downloads every piece from
  `<public_base_url>/piece/<pieceCid>` itself. The SP has nothing to run;
  sealing proceeds on its own.

**Why `--port 443`:** `onboard-data` builds every download URL as
`<scheme>://<manifest host>:<port>/piece/<pieceCid>`, with the port
defaulting to `7777` (Singularity's own server). The pieces live in the
client's public bucket, which only serves HTTPS on `443`. Passing `--host`
does not change this — the port is still appended.

**Old instructions:** earlier versions of this flow (DataCap deals) told
SPs to add `--claim-allocations <curio|boost>`. That option no longer
exists, and `onboard-data` passes options it doesn't know straight to
`aria2c` instead of rejecting them, so an SP following old instructions
gets a confusing downloader error. Drop it.

## Timing the client should expect

- **Start promptly.** There are no DataCap allocations to expire any more,
  but nothing counts as stored until the SP has sealed every piece. (The
  first month's deposit sits in the client's FilecoinPay account; payment
  to the SP only starts when the deal activates.)
- **Sealing takes time.** Downloading and sealing tens of TiB typically takes
  days to weeks. The deal stays `ACCEPTED` the whole time; that is normal.
  `status` shows each piece's Curio DDO status meanwhile.
- **Done means `ACTIVE`.** A copy is stored when `status` shows its deal
  `ACTIVE` with evidence covering all requested bytes. Payment to the SP
  starts at activation, from the client's FilecoinPay deposit, which the
  client keeps funded with `fund`.

## What the client keeps doing

- Keep the bucket online and public, and never change the manifest or the
  pieces — the SP (or its Curio) may re-download at any point during
  onboarding.
- Check `status` periodically (daily is plenty) rather than polling tightly.
- Top up payment with `fund` before the first month's deposit runs out.

## How to reach an SP

The chain records the SP's provider ID and organization address (both shown
by `status`), not contact details. If the client has no direct channel to
the SPs, the PoRep Market / FCSS operator coordinates SP onboarding — point
the client there rather than guessing contact details. That includes a
piece that shows as `failed` in `status`: re-running `execute` will not
resubmit it, so it needs the SP or the operator.
