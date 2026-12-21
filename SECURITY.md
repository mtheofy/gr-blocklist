# Security Policy

## What counts as a security problem here

This repository publishes generated DNS block lists. Please report privately if you find:

- a published file that could harm the systems that load it, for example a malformed RPZ zone or dnsmasq directive
  that does more than block a name;
- an entry that blocks a public suffix, a whole hosting platform or a widely used legitimate service;
- release files that do not match their `SHA256SUMS`, or any other sign that the files were tampered with.

A single domain you believe is wrongly listed is **not** a security problem, and it is not handled here: the list
mirrors the National Cybersecurity Authority's catalogue, so please contact the
[Authority](https://cyber.gov.gr/) (see [Reporting problems](README.en.md#reporting-problems)).

## How to report

Use GitHub's private vulnerability reporting:

1. Open the [Security tab](https://github.com/mtheofy/gr-blocklist/security) of this repository.
2. Choose **Report a vulnerability** and describe the problem, how to reproduce it and the possible impact.

Please do not open a public issue for a vulnerability.

## What to expect

- An acknowledgement within **7 days**.
- An assessment and a plan, or a request for more information, within **14 days**.
- A fix as soon as is practical, published as a new version of the lists.

This is a volunteer project, so these are targets, not guarantees.

## Using the lists safely

- Prefer tagged releases and verify the download against `SHA256SUMS` from the same release.
- Keep an allowlist in your own filter so that a mistaken entry can never lock you out of something essential.
- Validate files before loading them (for example `named-checkzone` for RPZ and `dnsmasq --test` for dnsmasq). The
  update scripts on the [installation pages](README.en.md#installation) show a safe pattern.
