# Unbound (RPZ)

[Back to the README](../README.en.md) · [Ελληνικά](unbound.md)

Needs Unbound 1.10 or newer. Commands are for Debian-based systems, run as root.

## Install

```bash
mkdir -p /etc/unbound/rpz
curl -fsSL -o /etc/unbound/rpz/gr-blocklist.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz
```

`gr-blocklist-wildcard.rpz` also blocks subdomains; `gr-blocklist.rpz` blocks only the exact names listed.

Create `/etc/unbound/unbound.conf.d/gr-blocklist.conf`. RPZ needs the `respip` module: if your configuration
already sets `module-config`, add `respip` in front of `validator` there instead.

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

### Optional: IP list

See [IP addresses](../README.en.md#ip-addresses) first.

```bash
curl -fsSL -o /etc/unbound/rpz/gr-blocklist-ips.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz
```

Add to the same configuration file:

```text
rpz:
    name: "rpz-ip.gr-blocklist"
    zonefile: "/etc/unbound/rpz/gr-blocklist-ips.rpz"
    rpz-log: yes
    rpz-log-name: "gr-blocklist-ips"
```

## Daily updates

Save as `/usr/local/sbin/update-gr-blocklist` and `chmod +x` it. Remove the IP line if you do not use the IP list.

```bash
#!/usr/bin/env bash
# Refresh GR Blocklist from the main branch; restart Unbound only if a file changed.
set -euo pipefail
base=https://raw.githubusercontent.com/mtheofy/gr-blocklist/main
changed=0

fetch() { # fetch PATH DEST
    local tmp
    tmp="$(mktemp)"
    trap 'rm -f "${tmp}"' RETURN
    curl -fsSL --retry 3 -o "${tmp}" "${base}/$1"
    # Install only a complete zone: header first, SOA present.
    if ! head -n 1 "${tmp}" | grep -q 'Title: GR Blocklist' || ! grep -q 'SOA' "${tmp}"; then
        echo "bad download: $1" >&2
        return 1
    fi
    cmp -s "${tmp}" "$2" || { install -m 644 "${tmp}" "$2"; changed=1; }
}

fetch rpz/gr-blocklist-wildcard.rpz /etc/unbound/rpz/gr-blocklist.rpz
fetch rpz/gr-blocklist-ips.rpz /etc/unbound/rpz/gr-blocklist-ips.rpz

if ((changed)); then
    unbound-checkconf && systemctl restart unbound
fi
```

Run it every day, for example at 05:30, from `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
