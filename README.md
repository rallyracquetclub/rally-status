# rally-status

Public status page for Rally, served by GitHub Pages at
https://rallyracquetclub.github.io/rally-status/

**This repo is written by machines.** Sentinel — Rally's out-of-band monitor —
publishes `index.html`, `status.json` and incident notes here over the GitHub
contents API. Do not hand-edit `index.html`; it is regenerated on every publish
and your changes will be overwritten.

## Why this lives outside Rally's infrastructure

Rally's apex domain, its Workers and its DNS zone are all on Cloudflare. This
page is deliberately not: it is the status surface that survives a Cloudflare
zone break, an account suspension or a registrar lapse, because the
`github.io` hostname depends on none of them. That is why this URL — not the
custom domain — is the one printed in Sentinel's alerts.

`status.rallyracquet.club` will CNAME here (DNS-only, never proxied) so GitHub
can issue and renew the certificate itself. Both surfaces serve the same page;
the `github.io` one is the fallback when the zone is the thing that is broken.

## What is safe to appear here

Capability language only. No check names, hostnames, vendor names, latencies,
thresholds, Supabase project refs or secret names ever reach this repo —
Sentinel enforces that with a redaction gate that fails closed rather than
publishing something it cannot verify as clean.

`docs/history/` is the append-only public incident record: one Markdown file
per published note, git-audited.

## Pull requests

Each ready (not draft) pull request from this repo gets an advisory automated review
(`.github/workflows/claude-review.yml`). It never blocks a merge.
