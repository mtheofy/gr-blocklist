# BIND 9 (RPZ)

[Back to the README](../README.en.md) · [Ελληνικά](bind.md)

Commands are for Debian-based systems, run as root.

## Install

```bash
mkdir -p /etc/bind/rpz
curl -fsSL -o /etc/bind/rpz/gr-blocklist.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz
named-checkzone rpz.gr-blocklist /etc/bind/rpz/gr-blocklist.rpz
```

`gr-blocklist-wildcard.rpz` also blocks subdomains; `gr-blocklist.rpz` blocks only the exact names listed.

In `named.conf.options`, inside `options { ... };`:

```text
response-policy { zone "rpz.gr-blocklist"; };
```

In `named.conf.local`:

```text
zone "rpz.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist.rpz";
    allow-query { none; };
};
```

Then `named-checkconf && rndc reconfig`.

### Optional: IP list

See [IP addresses](../README.en.md#ip-addresses) first.

```bash
curl -fsSL -o /etc/bind/rpz/gr-blocklist-ips.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz
named-checkzone rpz-ip.gr-blocklist /etc/bind/rpz/gr-blocklist-ips.rpz
```

Add the zone to `response-policy` and `named.conf.local`:

```text
response-policy { zone "rpz.gr-blocklist"; zone "rpz-ip.gr-blocklist"; };

zone "rpz-ip.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist-ips.rpz";
    allow-query { none; };
};
```

## Daily updates

Save as `/usr/local/sbin/update-gr-blocklist` and `chmod +x` it. Remove the IP line if you do not use the IP list.

```bash
#!/usr/bin/env bash
# Refresh GR Blocklist from the main branch; reload each zone only if it changed.
set -euo pipefail
base=https://raw.githubusercontent.com/mtheofy/gr-blocklist/main

fetch() { # fetch PATH DEST ZONE
    local tmp
    tmp="$(mktemp)"
    trap 'rm -f "${tmp}"' RETURN
    curl -fsSL --retry 3 -o "${tmp}" "${base}/$1"
    # Install only a zone that BIND accepts.
    named-checkzone -q "$3" "${tmp}" || { echo "invalid zone: $1" >&2; return 1; }
    if ! cmp -s "${tmp}" "$2"; then
        install -m 644 "${tmp}" "$2"
        rndc reload "$3"
    fi
}

fetch rpz/gr-blocklist-wildcard.rpz /etc/bind/rpz/gr-blocklist.rpz rpz.gr-blocklist
fetch rpz/gr-blocklist-ips.rpz /etc/bind/rpz/gr-blocklist-ips.rpz rpz-ip.gr-blocklist
```

Run it every day, for example at 05:30, from `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
