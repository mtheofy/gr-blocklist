# Pi-hole

[Back to the README](../README.en.md) · [Ελληνικά](pi-hole.md)

Pi-hole's DNS server (FTL) is built on dnsmasq, so it reads the dnsmasq files. Run the commands as root. Loading the
files has been tested with FTL 6.9, not with a full Pi-hole installation.

## Install

```bash
# Pi-hole v6 only: allow /etc/dnsmasq.d/ files (v5 already does).
pihole-FTL --config misc.etc_dnsmasq_d true

curl -fsSL -o /etc/dnsmasq.d/99-gr-blocklist.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf
pihole-FTL dnsmasq-test && systemctl restart pihole-FTL
```

Optional [IP list](../README.en.md#ip-addresses):

```bash
curl -fsSL -o /etc/dnsmasq.d/99-gr-blocklist-ips.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf
pihole-FTL dnsmasq-test && systemctl restart pihole-FTL
```

## Daily updates

Save as `/usr/local/sbin/update-gr-blocklist` and `chmod +x` it. Remove the IP line if you do not use the IP list.

```bash
#!/usr/bin/env bash
# Refresh GR Blocklist from the main branch; restart Pi-hole's DNS only if a file changed.
set -euo pipefail
base=https://raw.githubusercontent.com/mtheofy/gr-blocklist/main
changed=0

fetch() { # fetch PATH DEST
    local tmp
    tmp="$(mktemp)"
    trap 'rm -f "${tmp}"' RETURN
    curl -fsSL --retry 3 -o "${tmp}" "${base}/$1"
    # Install only a complete file.
    head -n 1 "${tmp}" | grep -q 'Title: GR Blocklist' || { echo "bad download: $1" >&2; return 1; }
    cmp -s "${tmp}" "$2" || { install -m 644 "${tmp}" "$2"; changed=1; }
}

fetch dnsmasq/gr-blocklist.conf /etc/dnsmasq.d/99-gr-blocklist.conf
fetch dnsmasq/gr-blocklist-ips.conf /etc/dnsmasq.d/99-gr-blocklist-ips.conf

if ((changed)); then
    pihole-FTL dnsmasq-test && systemctl restart pihole-FTL
fi
```

Run it every day, for example at 05:30, from `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
