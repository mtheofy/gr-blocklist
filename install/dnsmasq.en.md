# dnsmasq

[Back to the README](../README.en.md) · [Ελληνικά](dnsmasq.md)

Commands are for Debian-based systems, run as root.

## Install

```bash
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf
dnsmasq --test && systemctl restart dnsmasq
```

Optional [IP list](../README.en.md#ip-addresses):

```bash
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist-ips.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf
dnsmasq --test && systemctl restart dnsmasq
```

## Daily updates

Save as `/usr/local/sbin/update-gr-blocklist` and `chmod +x` it. Remove the IP line if you do not use the IP list.

```bash
#!/usr/bin/env bash
# Refresh GR Blocklist from the main branch; restart dnsmasq only if a file changed.
set -euo pipefail
base=https://raw.githubusercontent.com/mtheofy/gr-blocklist/main
changed=0

fetch() { # fetch PATH DEST
    local tmp
    tmp="$(mktemp)"
    trap 'rm -f "${tmp}"' RETURN
    curl -fsSL --retry 3 -o "${tmp}" "${base}/$1"
    # Install only a complete, valid file.
    head -n 1 "${tmp}" | grep -q 'Title: GR Blocklist' || { echo "bad download: $1" >&2; return 1; }
    dnsmasq --test --conf-file="${tmp}" >/dev/null 2>&1 || { echo "invalid file: $1" >&2; return 1; }
    cmp -s "${tmp}" "$2" || { install -m 644 "${tmp}" "$2"; changed=1; }
}

fetch dnsmasq/gr-blocklist.conf /etc/dnsmasq.d/gr-blocklist.conf
fetch dnsmasq/gr-blocklist-ips.conf /etc/dnsmasq.d/gr-blocklist-ips.conf

if ((changed)); then
    dnsmasq --test && systemctl restart dnsmasq
fi
```

Run it every day, for example at 05:30, from `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
