# GR Blocklist

**[Ελληνική έκδοση](README.md)**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/mtheofy/gr-blocklist?display_name=tag)](https://github.com/mtheofy/gr-blocklist/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/mtheofy/gr-blocklist)](https://github.com/mtheofy/gr-blocklist/commits/main)

The Hellenic National Cybersecurity Authority's
[catalogue of malicious websites](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/)
(phishing, scam and malware sites aimed at Greek users), in formats that DNS filters and firewalls can load. For
defensive use only.

- [Source](#source)
- [Formats](#formats)
- [Installation](#installation)
- [IP addresses](#ip-addresses)
- [Usage examples](#usage-examples)
- [Reporting problems](#reporting-problems)
- [Statistics](#statistics)
- [FAQ](#faq)
- [Credits](#credits)
- [How this project was made](#how-this-project-was-made)
- [License](#license) and [Disclaimer](#disclaimer)

## Source

**[Hellenic National Cybersecurity Authority, National Catalogue of Malicious Websites](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/)**
(Εθνικός Κατάλογος Αποκλεισμού Κακόβουλων Ιστότοπων)

- A mirror of the catalogue: what the Authority adds or removes is added or removed here, with the exceptions
  below. Nothing is added from other sources and nothing is removed on request.
- Entries stay until the Authority removes them, even after their validity period has ended. The Authority's page
  shows only entries within their period, so it shows fewer.
- Left out for safety: malformed entries, public suffixes (`gr`, `com.gr`), Greek public-sector domains (e.g.
  gov.gr), and private, reserved or public DNS resolver addresses (e.g. Cloudflare 1.1.1.1, Google 8.8.8.8,
  Quad9 9.9.9.9, OpenDNS 208.67.222.222).
- Also left out, each with the reason in [`review.txt`](review.txt):
  - names that **no longer exist in DNS** for 14 days in a row (checked daily against Quad9's unfiltered
    resolver); a name comes back the day it exists again;
  - entries that look like a **shared host of a widely used service** (for example a newsletter service's link
    host): blocking them would break the service for everyone, so they are held until the maintainer reviews them.
- Not affiliated with the Authority. Its page is the authoritative record.

## Formats

| Format | For | File | Blocks |
| --- | --- | --- | --- |
| AdBlock | AdGuard Home, AdGuard DNS, uBlock Origin | [`adblock/gr-blocklist.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/adblock/gr-blocklist.txt) | the domain and its subdomains |
| dnsmasq | dnsmasq, Pi-hole | [`dnsmasq/gr-blocklist.conf`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf) | the domain and its subdomains |
| RPZ, wildcard | BIND, Unbound, Knot Resolver, PowerDNS Recursor | [`rpz/gr-blocklist-wildcard.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz) | the domain and its subdomains |
| RPZ, exact | the same resolvers | [`rpz/gr-blocklist.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist.rpz) | exactly the listed names |
| Root domains | pfBlockerNG and other filters that block subdomains | [`wildcard/gr-blocklist-wildcard.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/wildcard/gr-blocklist-wildcard.txt) | root domains only, no `*.` prefix |
| Plain list | anything else | [`domains/gr-blocklist.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt) | one domain per line |
| IP, RPZ | BIND, Unbound, PowerDNS Recursor | [`rpz/gr-blocklist-ips.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz) | names that resolve to a listed IP |
| IP, dnsmasq | dnsmasq, Pi-hole | [`dnsmasq/gr-blocklist-ips.conf`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf) | names that resolve to a listed IP |
| IP, plain | firewalls | [`ips/gr-blocklist-ips.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt) | one IPv4 address per line |

Each file's header shows the version, the day the Authority last updated its catalogue, the number of entries and a
fingerprint of the data. The links above always serve the latest list. Fixed versions with SHA-256 checksums are on
the [Releases](https://github.com/mtheofy/gr-blocklist/releases) page.

## Installation

Each page covers installation and a daily update job:

- [AdGuard Home](install/adguard-home.en.md)
- [dnsmasq](install/dnsmasq.en.md)
- [Pi-hole](install/pi-hole.en.md)
- [BIND 9 (RPZ)](install/bind.en.md)
- [Unbound (RPZ)](install/unbound.en.md)
- [pfBlockerNG and other wildcard filters](install/wildcard-filters.en.md)
- [Firewalls: nftables, pfSense, OPNsense (IP list)](install/firewall.en.md)

## IP addresses

The catalogue's IPv4 addresses are in separate files, so using them is a choice:

- A DNS filter blocks only names that **resolve** to a listed address. Links that use the bare address need a
  firewall.
- One address can host many unrelated sites. Blocking it blocks all of them.
- There is no IP file for AdGuard Home.

## Usage examples

```bash
# Is a domain in the list?
curl -fsSL https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt | grep -Fx 'example.com'

# After installing, a listed domain should not resolve (dnsmasq: 0.0.0.0, RPZ: NXDOMAIN).
dig +short example.com @127.0.0.1
```

## Reporting problems

[Open an issue](../../issues/new/choose) only for a **technical problem with the files**: a file that does not load
or fails `named-checkzone` or `dnsmasq --test`, an empty or truncated file, a broken URL, or a list out of step with
the catalogue.

**Requests to add or remove a domain are not accepted here**, because the list only mirrors the official catalogue.
If you believe a domain is wrongly listed, or a malicious domain is missing, contact the
[National Cybersecurity Authority](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/).
Its changes usually reach this list the same day.

## Statistics

<!-- STATS:START -->

| Metric | Value |
| --- | ---: |
| Release version | 0.3.0 |
| Domains in the catalogue (after safety exclusions) | 413 |
| Held for review | 0 |
| Declined after review | 3 |
| Gone from DNS for 14+ days (left out) | 0 |
| Domains listed | 413 |
| Root domains (wildcard list) | 409 |
| IPv4 addresses (IP lists) | 11 |
| Validity period ended, still in the Authority's table (on 2026-12-23) | 91 |
| Entries under `.gr` | 15 |
| Distinct top-level domains | 57 |

Most common top-level domains:

| TLD | Entries |
| --- | ---: |
| `.com` | 134 |
| `.top` | 47 |
| `.app` | 32 |
| `.shop` | 30 |
| `.lol` | 26 |
| `.gr` | 15 |
| `.cc` | 14 |
| `.net` | 10 |
| `.org` | 10 |
| `.br` | 7 |

<!-- STATS:END -->

## FAQ

**My domain or site is blocked. What can I do?**
Requests to add or remove a domain are not accepted here, because the list only mirrors the official catalogue. If
you believe a domain is wrongly listed, or a malicious domain is missing, contact the
[National Cybersecurity Authority](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/).
To unblock a site on your own network straight away, add it to your filter's allowlist.

**Does a listed domain mean its owner committed a crime?**
No. Listing is a technical security measure, not an accusation.

**Will this break normal websites?**
It should not: public suffixes and Greek public-sector domains (e.g. gov.gr) are never included. The IP lists can,
because of shared hosting (see [IP addresses](#ip-addresses)).

**Why do some listed domains no longer resolve?**
A name that has not existed in DNS for 14 days in a row is removed, and comes back if it reappears. A name in its
first 14 days, or one whose lookups fail for other reasons (for example a server failure), stays listed.

**Why is an entry of the catalogue missing from the list?**
See [`review.txt`](review.txt): it lists, with the reason, the entries that are held for review, declined after
review or gone from DNS. Malformed entries and the safety exclusions are left out too (see [Source](#source)).

**Which format should I choose?**
The one your software reads natively (see [Formats](#formats)).

**Are IDN (non-Latin) domains supported?**
Yes, as punycode (`xn--...`).

**Where is the code that builds the lists?**
It is maintained privately; this repository holds the published lists only.

## Credits

- **George Kargiotakis** ([void.gr](https://void.gr/)), maintainer of
  [greek-adblockplus-filter](https://github.com/kargig/greek-adblockplus-filter), for his feedback, which led to
  additional checks before catalogue entries are published.

## How this project was made

This repository and the private tooling that builds the lists were developed with the help of AI tools
(Claude Code, by Anthropic), directed and reviewed by the maintainer. The maintainer has extensive experience in
network and DNS administration and in traditional Unix/Linux system administration.

- The published lists match the Authority's catalogue, apart from the exceptions described under [Source](#source).
  Every sync compares the lists with the catalogue, and the data and files are checked before anything is published.
  More than 300 automated tests check every change to the tooling.
- The DNS files have been loaded and tested in BIND, Unbound and dnsmasq.
- The maintainer uses these lists on his own systems.

AI-assisted code can contain mistakes, like any code. See the [Disclaimer](#disclaimer), and report technical
problems by [opening an issue](../../issues/new/choose).

## License

[GNU General Public License v3.0](LICENSE).

## Disclaimer

Provided **"as is", without warranty of any kind**. The list can contain mistakes and will never be complete; the
maintainer is not liable for any damage, loss or blocked service resulting from its use. Test it before relying on
it, and keep a way to allow legitimate domains. A listing is not a finding of guilt or an accusation against anyone.
This project is independent and not affiliated with the Hellenic National Cybersecurity Authority or any government
body.
