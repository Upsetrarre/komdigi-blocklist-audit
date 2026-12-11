# Retrieval status — 2026-12-11

## Result

The current audit environment could not retrieve the official TrustPositif DNS-zone endpoint.

- Source under investigation: `https://trustpositif.komdigi.go.id/assets/dns_zone/trustpositifkominfo`
- Attempt: HTTP metadata request (HEAD)
- Result: failed before HTTP response because DNS name resolution was unavailable in the audit environment.
- HTTP status: unavailable
- Content length: unavailable
- Last-Modified / ETag: unavailable
- Dataset checksum: unavailable

This is an environment/network failure, not evidence that the official endpoint is offline.

## What can be concluded

No current dataset bytes were obtained. Therefore this report intentionally contains no entry count, duplicate count, file-size claim, TLD distribution, or freshness conclusion.

Official Komdigi reporting describes TrustPositif data being used in access restriction workflows involving RPZ and TKPPSE. That establishes the general role of the system, not the current state or quality of this particular file.

## Publication policy

This repository records aggregate audit findings and methodology only. It does not publish the raw domain list or domain-level extracts.

## Next reproducible run

When network access is available, record:
1. Retrieval timestamp in UTC and local time.
2. HTTP status, Content-Type, Content-Length, Last-Modified, and ETag.
3. SHA-256 of the retrieved input (keep the input outside version control).
4. Parsing and validation counts, including duplicates and malformed records.
5. Aggregate-only statistics and documented limitations.

A failed DNS lookup, a missing HTTP response, or an HTTP 404 must not be interpreted as proof that individual entries are stale.
