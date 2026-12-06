# GR Blocklist

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/mtheofy/gr-blocklist?display_name=tag)](https://github.com/mtheofy/gr-blocklist/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/mtheofy/gr-blocklist)](https://github.com/mtheofy/gr-blocklist/commits/main)

The Hellenic National Cybersecurity Authority's catalogue of malicious websites (phishing, scam and malware domains
aimed at Greek users), republished in the formats that DNS filters understand: AdBlock, dnsmasq, RPZ, root-domain and
plain lists. The IP addresses in the catalogue are published as separate lists (RPZ, dnsmasq and a plain list for
firewalls).

It is meant **only for defensive purposes**: DNS filtering, threat intelligence, home and enterprise network
protection, and security research.

- [Why this project exists](#why-this-project-exists)
- [Source](#source)
- [Formats and download URLs](#formats-and-download-urls)
- [Installation examples](#installation-examples)
- [Blocking the catalogue's IP addresses](#blocking-the-catalogues-ip-addresses)
- [Usage examples](#usage-examples)
- [Updates](#updates)
- [Reporting problems](#reporting-problems)
- [Statistics](#statistics)
- [FAQ](#faq)
- [License](#license) and [Disclaimer](#disclaimer)

## Why this project exists

Scam campaigns aimed at Greek users (fake courier notices, fake bank and tax-authority pages, fake shops, fake
public-service portals) use domains that global blocklists often learn about late, because the lures are written in
Greek and the volume per campaign is small. The Hellenic National Cybersecurity Authority publishes a national
catalogue of malicious websites, but only as a web page, which cannot be loaded into a DNS filter as it is.

This project fills that gap. It follows the catalogue, checks every entry for correct syntax, and publishes the result
in ready-to-use formats, with the history of every change kept in this repository.

## Source

The list is a replica of one source only:

**[Hellenic National Cybersecurity Authority, National Catalogue of Malicious Websites](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/)**
(Εθνικός Κατάλογος Αποκλεισμού Κακόβουλων Ιστότοπων)

- Entries the Authority adds are added here; entries it withdraws are removed here.
- No domains are added from any other source, and none are removed on request.
- Only entries the catalogue marks as active are included; revoked entries are left out.
- Domains and IP addresses are published in separate files: the domain lists contain domains only, and the
  [IP lists](#blocking-the-catalogues-ip-addresses) contain the catalogue's IPv4 addresses only.
- The only filtering is a safety check: entries that are malformed, that would block a public suffix (such as
  `gr` or `com.gr`) or a Greek public-sector domain, or that are private, reserved or well-known public DNS resolver
  addresses, are left out.

This project is **not affiliated with, endorsed by or operated by** the Hellenic National Cybersecurity Authority or
any other public body, and it does not speak for them. The Authority's page remains the authoritative record of the
catalogue.

## Formats and download URLs

| Format | Used by | File | Behaviour |
| --- | --- | --- | --- |
| AdBlock | AdGuard Home, AdGuard DNS, uBlock Origin, Adblock Plus | [`adblock/gr-blocklist.txt`](adblock/gr-blocklist.txt) | `\|\|example.com^` blocks the domain and its subdomains. |
| dnsmasq | dnsmasq, Pi-hole (FTL) | [`dnsmasq/gr-blocklist.conf`](dnsmasq/gr-blocklist.conf) | `address=/example.com/0.0.0.0` blocks the domain and its subdomains. |
| RPZ, exact | BIND, Unbound, Knot Resolver, PowerDNS Recursor | [`rpz/gr-blocklist.rpz`](rpz/gr-blocklist.rpz) | `example.com CNAME .` answers NXDOMAIN for exactly that name. |
| RPZ, wildcard | The same resolvers | [`rpz/gr-blocklist-wildcard.rpz`](rpz/gr-blocklist-wildcard.rpz) | Root domains, each with `*.root` as well, so subdomains are covered. |
| Wildcard domains | pfBlockerNG, NextDNS denylists, and other filters that block subdomains of a listed name | [`wildcard/gr-blocklist-wildcard.txt`](wildcard/gr-blocklist-wildcard.txt) | Only root domains. If `example.com` and `login.example.com` are both listed, only `example.com` is kept. No `*.` prefixes. |
| Plain list | Anything else | [`domains/gr-blocklist.txt`](domains/gr-blocklist.txt) | One domain per line, exactly as in the catalogue. |
| IP addresses, RPZ | BIND, Unbound, PowerDNS Recursor | [`rpz/gr-blocklist-ips.rpz`](rpz/gr-blocklist-ips.rpz) | `32.D.C.B.A.rpz-ip CNAME .` answers NXDOMAIN for any name that resolves to a listed address. See [below](#blocking-the-catalogues-ip-addresses). |
| IP addresses, dnsmasq | dnsmasq | [`dnsmasq/gr-blocklist-ips.conf`](dnsmasq/gr-blocklist-ips.conf) | `bogus-nxdomain=A.B.C.D` answers NXDOMAIN for any name that resolves to a listed address. |
| IP addresses, plain | Firewalls (nftables, iptables/ipset, pfSense/OPNsense aliases) | [`ips/gr-blocklist-ips.txt`](ips/gr-blocklist-ips.txt) | One IPv4 address per line. |

Every file starts with a header giving the version, the number of entries and a fingerprint of the domain set (or,
for the IP lists, of the address set). The
same domains always produce the same files. Do not edit them by hand: they are regenerated on every update.

Download URLs (replace the path for other formats):

```text
Latest list on the main branch (changes whenever the catalogue changes):
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/adblock/gr-blocklist.txt

Latest tagged release (stable, with checksums):
https://github.com/mtheofy/gr-blocklist/releases/latest/download/gr-blocklist-adblock.txt
```

Release file names: `gr-blocklist-adblock.txt`, `gr-blocklist-dnsmasq.conf`, `gr-blocklist.rpz`,
`gr-blocklist-wildcard.rpz`, `gr-blocklist-wildcard.txt`, `domains.txt`, `gr-blocklist-ips.txt`,
`gr-blocklist-ips-dnsmasq.conf`, `gr-blocklist-ips.rpz` and `SHA256SUMS`.

## Installation examples

Pick the one that matches your DNS software. Commands are for Debian-based systems and are run as root.

### AdGuard Home

1. Open **Filters, DNS blocklists, Add blocklist, Add a custom list**.
2. Name: `GR Blocklist`.
3. URL: `https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/adblock/gr-blocklist.txt`
4. Save. AdGuard Home refreshes the list automatically.

### dnsmasq

```bash
# Download the list into dnsmasq's drop-in directory.
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist.conf \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf

# Check the configuration, then reload.
dnsmasq --test
systemctl restart dnsmasq
```

### Pi-hole

Pi-hole's resolver (FTL) is built on dnsmasq, so the dnsmasq file works once drop-in files are enabled.

```bash
# Pi-hole v6: allow /etc/dnsmasq.d/ files (for Pi-hole v5 this is already the default).
pihole-FTL --config misc.etc_dnsmasq_d true

curl -fsSL -o /etc/dnsmasq.d/99-gr-blocklist.conf \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf

pihole reloaddns
```

Settings differ between Pi-hole versions. If a step does not match your version, check the Pi-hole documentation for
"dnsmasq.d".

### BIND 9 (RPZ)

```bash
mkdir -p /etc/bind/rpz
curl -fsSL -o /etc/bind/rpz/gr-blocklist.rpz \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz

# Validate the zone file before using it.
named-checkzone rpz.gr-blocklist /etc/bind/rpz/gr-blocklist.rpz
```

Add to `named.conf.options` (inside `options { ... };`):

```text
response-policy { zone "rpz.gr-blocklist"; };
```

Add to `named.conf.local`:

```text
zone "rpz.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist.rpz";
    allow-query { none; };
};
```

Then `named-checkconf && rndc reconfig`. Use the `-wildcard.rpz` file to cover subdomains, or `gr-blocklist.rpz`
to match only the exact names that are listed.

### Unbound (RPZ)

```bash
mkdir -p /etc/unbound/rpz
curl -fsSL -o /etc/unbound/rpz/gr-blocklist.rpz \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz
```

Create `/etc/unbound/unbound.conf.d/gr-blocklist.conf`. Unbound needs the `respip` module for RPZ, so if your
configuration already sets `module-config`, add `respip` in front of `validator` instead of this line:

```text
server:
    module-config: "respip validator iterator"

rpz:
    name: "rpz.gr-blocklist"
    zonefile: "/etc/unbound/rpz/gr-blocklist.rpz"
    rpz-log: yes
    rpz-log-name: "gr-blocklist"
```

Then `unbound-checkconf && systemctl restart unbound`.

### pfBlockerNG, NextDNS and other wildcard-capable filters

Use the **root-domain list**, which is designed for systems that block a name together with all of its subdomains:

```text
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/wildcard/gr-blocklist-wildcard.txt
```

In pfBlockerNG add it as a DNSBL feed and enable wildcard blocking for that feed. Other products differ, so check
whether your product blocks subdomains of a listed name. If it only blocks exact names, use the plain list
(`domains/gr-blocklist.txt`) instead.

## Blocking the catalogue's IP addresses

Some catalogue entries are IPv4 addresses rather than domains. They are kept out of the domain lists and published
in three separate files. Using them is optional; read these limits first:

- **DNS can only stop names that resolve to a listed address.** A DNS filter answers NXDOMAIN when a lookup's answer
  contains a listed address. A link that uses the bare address (`http://192.0.2.1/...`) never asks DNS, so only a
  firewall can block it.
- **Shared hosting.** One address can serve many unrelated websites. Blocking it blocks all of them, including
  legitimate ones. If a site you need stops working, remove that address from your copy or allowlist the site.
- Private, reserved and well-known public DNS resolver addresses are never included.

### BIND 9

Load `rpz/gr-blocklist-ips.rpz` as a second response-policy zone next to the domain zone (same steps as
[above](#bind-9-rpz)):

```text
response-policy { zone "rpz.gr-blocklist"; zone "rpz-ip.gr-blocklist"; };

zone "rpz-ip.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist-ips.rpz";
    allow-query { none; };
};
```

Check it first with `named-checkzone rpz-ip.gr-blocklist /etc/bind/rpz/gr-blocklist-ips.rpz`.

### Unbound

Unbound 1.10 or newer, with `respip` in `module-config` as shown [above](#unbound-rpz). Add a second `rpz:` block:

```text
rpz:
    name: "rpz-ip.gr-blocklist"
    zonefile: "/etc/unbound/rpz/gr-blocklist-ips.rpz"
    rpz-log: yes
    rpz-log-name: "gr-blocklist-ips"
```

### dnsmasq and Pi-hole

```bash
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist-ips.conf \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf
dnsmasq --test && systemctl restart dnsmasq
```

For Pi-hole, put the file in `/etc/dnsmasq.d/` as for the [domain list](#pi-hole) and run `pihole reloaddns`. The file
has been tested with dnsmasq, not with Pi-hole itself.

### Firewalls

Use `ips/gr-blocklist-ips.txt`, which also stops direct connections. Example with nftables:

```bash
curl -fsSL -o /etc/gr-blocklist-ips.txt \
  https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt

nft add table inet grbl
nft add set inet grbl bad '{ type ipv4_addr; }'
nft add chain inet grbl out '{ type filter hook output priority 0; }'
nft add chain inet grbl fwd '{ type filter hook forward priority 0; }'
nft add rule inet grbl out ip daddr @bad drop
nft add rule inet grbl fwd ip daddr @bad drop
nft add element inet grbl bad "{ $(grep -vE '^\s*(#|$)' /etc/gr-blocklist-ips.txt | paste -sd, -) }"
```

These commands do not survive a reboot; add the table to `/etc/nftables.conf` or your firewall's own configuration
to keep it.

pfSense and OPNsense can load the same URL as a URL table alias.

### AdGuard Home

No IP list is published for AdGuard Home, because its handling of address rules has not been verified. Use the
domain list there, and a firewall for the addresses.

## Usage examples

```bash
# Is a domain in the list?
curl -fsSL https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt \
  | grep -vE '^\s*(#|$)' | grep -Fx 'example.com'

# After installing a list, a listed domain should not resolve (dnsmasq: 0.0.0.0, RPZ: NXDOMAIN).
dig +short example.com @127.0.0.1

# Verify a release download against the published checksums.
base=https://github.com/mtheofy/gr-blocklist/releases/latest/download
curl -fsSLO "${base}/gr-blocklist-adblock.txt"
curl -fsSLO "${base}/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS
```

## Updates

The files on `main` are updated whenever the Authority's catalogue changes. Choose how fresh you need to be:

- **Stable:** use the release URLs. Releases are published about once a month.
- **Fresh:** use the `main` branch URLs and refresh them daily or weekly.

Example daily refresh for dnsmasq with a safety check, saved as `/usr/local/sbin/update-gr-blocklist`
(`chmod +x` it, then run it from cron or a systemd timer):

```bash
#!/usr/bin/env bash
set -euo pipefail
url="https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf"
dest="/etc/dnsmasq.d/gr-blocklist.conf"
tmp="$(mktemp)"
trap 'rm -f "${tmp}"' EXIT

curl -fsSL --retry 3 -o "${tmp}" "${url}"
# Refuse an obviously broken download: it must contain address= lines.
grep -q '^address=/' "${tmp}" || { echo "download looks wrong, keeping old list" >&2; exit 1; }

if ! cmp -s "${tmp}" "${dest}" 2>/dev/null; then
    install -m 644 "${tmp}" "${dest}"
    dnsmasq --test && systemctl restart dnsmasq
fi
```

```text
# /etc/cron.d/gr-blocklist : every day at 05:30
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```

## Reporting problems

Please [open an issue](../../issues/new/choose) only for a **technical problem with the files**, for example:

- a file does not load in your DNS software, or fails a check such as `named-checkzone` or `dnsmasq --test`;
- a file is empty, truncated, or differs from the others;
- a download URL or release file is missing;
- the list is clearly out of step with the Authority's catalogue.

**Requests to add or remove a domain are not accepted here**, because the list only mirrors the official catalogue.
If you believe a domain is wrongly listed, or a malicious domain is missing, contact the
[National Cybersecurity Authority](https://cyber.gov.gr/) directly. Any change it makes to its catalogue will reach
this list at the next update. To unblock a domain on your own network straight away, add it to your DNS filter's
allowlist.

Security problems with the published files are reported privately: see [SECURITY.md](SECURITY.md).

## Statistics

<!-- STATS:START -->

| Metric | Value |
| --- | ---: |
| Release version | 0.2.0 |
| Domains listed | 335 |
| Root domains (wildcard list) | 328 |
| IPv4 addresses (IP lists) | 11 |
| Entries under `.gr` | 10 |
| Distinct top-level domains | 53 |

Most common top-level domains:

| TLD | Entries |
| --- | ---: |
| `.com` | 114 |
| `.top` | 34 |
| `.app` | 27 |
| `.lol` | 23 |
| `.shop` | 18 |
| `.cc` | 12 |
| `.gr` | 10 |
| `.net` | 8 |
| `.br` | 7 |
| `.org` | 7 |

<!-- STATS:END -->

## FAQ

**Does this list replace the Authority's catalogue?**
No. It republishes the catalogue's entries in machine-readable form. The official page remains the authoritative
record.

**Does a listed domain mean the owner committed a crime?**
No. Domains are listed because they are used for attacks, whoever is behind them. Listing is a technical security
measure, not an accusation.

**Will this break normal websites?**
It should not: the list contains only the catalogue's entries, and public suffixes and Greek public-sector domains are
never included. If a site you need is blocked, add it to your own filter's allowlist and contact the Authority.

**Why are some domains in the list that no longer resolve?**
Attack domains often go dark and come back. An entry stays as long as it is in the catalogue. Inactive entries cost
nothing in a DNS filter.

**Which format should I choose?**
Use the format your software reads natively (see the table above). If it blocks subdomains of a listed name, the
wildcard root list is the smallest.

**Why are the IP addresses in separate files?**
DNS filters treat an address very differently from a domain (it matches answers, not names), and blocking an address
can affect unrelated sites on the same server. Keeping them separate lets you choose. See
[Blocking the catalogue's IP addresses](#blocking-the-catalogues-ip-addresses).

**Are IDN (non-Latin) domains supported?**
Yes, as punycode (`xn--...`).

**Can I use the data commercially?**
Yes, within the terms of the GPL-3.0. Read the [License](#license) section and the licence text.

**Where is the code that builds the lists?**
The tooling is maintained privately; this repository holds the published lists only.

## License

The lists are released under the **GNU General Public License v3.0 (GPL-3.0)**. The complete licence text is in the
[LICENSE](LICENSE) file.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

## Disclaimer

This list is provided **"as is", without warranty of any kind**, express or implied, including fitness for a
particular purpose. It can contain mistakes and it will never be complete. The maintainers are not liable for any
damage, loss or blocked service resulting from its use. Test it in your environment before relying on it, and keep a
way to allow legitimate domains.

The list is for defensive security use. A listing is not a finding of guilt, not legal advice, and not an
accusation against any person or organisation. Names, brands and domains mentioned belong to their respective owners.
This project is independent and is not affiliated with the Hellenic National Cybersecurity Authority or any
government body.
