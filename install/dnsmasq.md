# dnsmasq

[Πίσω στο README](../README.md) · [English](dnsmasq.en.md)

Οι εντολές είναι για συστήματα βασισμένα σε Debian και εκτελούνται ως root.

## Εγκατάσταση

```bash
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf
dnsmasq --test && systemctl restart dnsmasq
```

Προαιρετικά, η [λίστα IP](../README.md#διευθύνσεις-ip):

```bash
curl -fsSL -o /etc/dnsmasq.d/gr-blocklist-ips.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf
dnsmasq --test && systemctl restart dnsmasq
```

## Ημερήσια ανανέωση

Αποθηκεύστε το ως `/usr/local/sbin/update-gr-blocklist` και δώστε του `chmod +x`. Αφαιρέστε τη γραμμή IP αν δεν χρησιμοποιείτε τη λίστα IP.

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

Εκτελέστε το κάθε μέρα, για παράδειγμα στις 05:30, από το `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
