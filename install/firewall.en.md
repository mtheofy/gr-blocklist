# Firewalls (IP list)

[Back to the README](../README.en.md) · [Ελληνικά](firewall.md)

`https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt`

One IPv4 address per line, `#` comments. Unlike the DNS lists, a firewall also stops connections to the bare
address. Read [IP addresses](../README.en.md#ip-addresses) first: blocking an address blocks every site hosted on it.

## nftables

Save as `/usr/local/sbin/update-gr-blocklist-ips` and `chmod +x` it. Each run downloads the list and replaces the
`inet grbl` table in one step, so it both installs and updates. It drops traffic from this host and traffic it
forwards (routers) to the listed addresses.

```bash
#!/usr/bin/env bash
# Load the GR Blocklist IP list from the main branch into the nftables table "inet grbl".
set -euo pipefail
url=https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt
tmp="$(mktemp)"
trap 'rm -f "${tmp}"' EXIT

curl -fsSL --retry 3 -o "${tmp}" "${url}"
head -n 1 "${tmp}" | grep -q 'Title: GR Blocklist' || { echo "bad download" >&2; exit 1; }
ips="$(grep -vE '^\s*(#|$)' "${tmp}" | paste -sd, - || true)"
elements=""
[[ -n "${ips}" ]] && elements="elements = { ${ips} }"

# "table ... delete table ..." removes the old version, if any; nft applies the file as one transaction.
nft -f - <<NFT
table inet grbl
delete table inet grbl
table inet grbl {
    set bad {
        type ipv4_addr
        ${elements}
    }
    chain block_out { type filter hook output priority 0; ip daddr @bad drop; }
    chain block_forward { type filter hook forward priority 0; ip daddr @bad drop; }
}
NFT
echo "gr-blocklist: $(grep -cvE '^\s*(#|$)' "${tmp}" || true) addresses loaded"
```

Run it at boot and every day, from `/etc/cron.d/gr-blocklist-ips`:

```text
@reboot   root sleep 60 && /usr/local/sbin/update-gr-blocklist-ips
30 5 * * * root /usr/local/sbin/update-gr-blocklist-ips
```

Check it: `nft list set inet grbl bad`.

## pfSense and OPNsense

1. **Firewall → Aliases → Add**, type **URL Table (IPs)**, URL as above, **Refresh frequency** `1` day.
2. Add a firewall rule on the LAN interface that blocks traffic **to** that alias.
