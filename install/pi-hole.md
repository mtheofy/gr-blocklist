# Pi-hole

[Πίσω στο README](../README.md) · [English](pi-hole.en.md)

Ο DNS server του Pi-hole (FTL) βασίζεται στο dnsmasq, οπότε διαβάζει τα αρχεία dnsmasq. Οι εντολές εκτελούνται ως
root. Η φόρτωση των αρχείων έχει δοκιμαστεί με το FTL 6.9, όχι με πλήρη εγκατάσταση του Pi-hole.

## Εγκατάσταση

```bash
# Pi-hole v6 only: allow /etc/dnsmasq.d/ files (v5 already does).
pihole-FTL --config misc.etc_dnsmasq_d true

curl -fsSL -o /etc/dnsmasq.d/99-gr-blocklist.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf
pihole-FTL dnsmasq-test && systemctl restart pihole-FTL
```

Προαιρετικά, η [λίστα IP](../README.md#διευθύνσεις-ip):

```bash
curl -fsSL -o /etc/dnsmasq.d/99-gr-blocklist-ips.conf https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf
pihole-FTL dnsmasq-test && systemctl restart pihole-FTL
```

## Ημερήσια ανανέωση

Αποθηκεύστε το ως `/usr/local/sbin/update-gr-blocklist` και δώστε του `chmod +x`. Αφαιρέστε τη γραμμή IP αν δεν
χρησιμοποιείτε τη λίστα IP.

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

Εκτελέστε το κάθε μέρα, για παράδειγμα στις 05:30, από το `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
