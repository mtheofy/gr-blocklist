# Unbound (RPZ)

[Πίσω στο README](../README.md) · [English](unbound.en.md)

Απαιτείται Unbound 1.10 ή νεότερο. Οι εντολές είναι για συστήματα βασισμένα σε Debian και εκτελούνται ως root.

## Εγκατάσταση

```bash
mkdir -p /etc/unbound/rpz
curl -fsSL -o /etc/unbound/rpz/gr-blocklist.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz
```

Το `gr-blocklist-wildcard.rpz` αποκλείει και τα subdomains· το `gr-blocklist.rpz` αποκλείει μόνο τα ακριβή ονόματα
της λίστας.

Δημιουργήστε το `/etc/unbound/unbound.conf.d/gr-blocklist.conf`. Το RPZ χρειάζεται το module `respip`: αν οι
ρυθμίσεις σας ορίζουν ήδη `module-config`, προσθέστε εκεί το `respip` μπροστά από το `validator`.

```text
server:
    module-config: "respip validator iterator"

rpz:
    name: "rpz.gr-blocklist"
    zonefile: "/etc/unbound/rpz/gr-blocklist.rpz"
    rpz-log: yes
    rpz-log-name: "gr-blocklist"
```

Στη συνέχεια `unbound-checkconf && systemctl restart unbound`.

### Προαιρετικά: λίστα IP

Διαβάστε πρώτα την ενότητα [Διευθύνσεις IP](../README.md#διευθύνσεις-ip).

```bash
curl -fsSL -o /etc/unbound/rpz/gr-blocklist-ips.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz
```

Προσθέστε στο ίδιο αρχείο ρυθμίσεων:

```text
rpz:
    name: "rpz-ip.gr-blocklist"
    zonefile: "/etc/unbound/rpz/gr-blocklist-ips.rpz"
    rpz-log: yes
    rpz-log-name: "gr-blocklist-ips"
```

## Ημερήσια ανανέωση

Αποθηκεύστε το ως `/usr/local/sbin/update-gr-blocklist` και δώστε του `chmod +x`. Αφαιρέστε τη γραμμή IP αν δεν χρησιμοποιείτε τη λίστα IP.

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

Εκτελέστε το κάθε μέρα, για παράδειγμα στις 05:30, από το `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
