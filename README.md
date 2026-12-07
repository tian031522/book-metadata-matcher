# Book Metadata Matcher

Internal tooling that resolves a fixed catalogue of ISBNs to open bibliographic
metadata, used by a small book-procurement workflow.

## Purpose

Given an ISBN, determine whether a legal open-access copy exists before a title
is routed to purchase. Titles with no open-access edition are retained as
procurement leads rather than fetched from unofficial sources.

## External services queried

- **Semantic Scholar Graph API** — `GET /graph/v1/paper/ISBN:{isbn}` with fields
  `title, externalIds, openAccessPdf, isOpenAccess, year, venue`. Read only for
  the `openAccessPdf` reference.
- **Unpaywall** — DOI-level OA status, using a contact email.
- **OpenAlex** — title-scoped search (`filter=title.search`).
- **Crossref** — DOI resolution and licence metadata.

## Usage constraints

- ISBN-scoped lookups only; no bulk harvesting, no crawling.
- Hard cap of 1 request per second per service.
- Exponential backoff on HTTP 429 / 5xx responses.
- Responses cached locally for 30 days; never redistributed or resold.

## Status

Internal, non-commercial. No public API, no user accounts, no user data collected.

