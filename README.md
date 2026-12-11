# Komdigi Blocklist Audit

A documentation-first project to examine the structure, freshness, and maintainability of publicly referenced TrustPositif domain-blocking data.

## Scope

Planned checks:

- Retrieval timestamp, source URL, HTTP status, and response metadata
- File size, encoding, line endings, and parseability
- Counts of entries, blank lines, comments, and malformed records
- Exact and normalization-related duplicates
- Aggregate domain/TLD distribution
- DNS resolution and HTTP availability sampling, with caveats
- Change-over-time metrics when historical snapshots are available
- Carefully documented false-positive review

## Source under investigation

`https://trustpositif.komdigi.go.id/assets/dns_zone/trustpositifkominfo`

This URL is a lead to verify, not a guarantee that the resource is currently available or unchanged. Each run must record its retrieval timestamp and response metadata.

## Limitations

- DNS failure or HTTP 404 alone does not prove an entry is obsolete.
- DNS/HTTP checks can be affected by transient outages, geoblocking, redirects, and network conditions.
- Aggregate statistics do not replace manual false-positive review.
- This repository will not republish the raw domain list.

## Status

Project scaffold only. No current dataset has been retrieved or analyzed in this repository, so no counts or quality conclusions are claimed.

## Reproducibility

Every future report should record the exact retrieval timestamp, source URL, tool/version, methodology, and a checksum of the analyzed input. Keep raw input out of version control.
