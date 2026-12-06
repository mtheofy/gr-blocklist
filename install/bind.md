# BIND 9 (RPZ)

[Πίσω στο README](../README.md) · [English](bind.en.md)

Οι εντολές είναι για συστήματα βασισμένα σε Debian και εκτελούνται ως root.

## Εγκατάσταση

```bash
mkdir -p /etc/bind/rpz
curl -fsSL -o /etc/bind/rpz/gr-blocklist.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz
named-checkzone rpz.gr-blocklist /etc/bind/rpz/gr-blocklist.rpz
```

Το `gr-blocklist-wildcard.rpz` αποκλείει και τα subdomains· το `gr-blocklist.rpz` αποκλείει μόνο τα ακριβή ονόματα
της λίστας.

Στο `named.conf.options`, μέσα στο `options { ... };`:

```text
response-policy { zone "rpz.gr-blocklist"; };
```

Στο `named.conf.local`:

```text
zone "rpz.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist.rpz";
    allow-query { none; };
};
```

Στη συνέχεια `named-checkconf && rndc reconfig`.

### Προαιρετικά: λίστα IP

Διαβάστε πρώτα την ενότητα [Διευθύνσεις IP](../README.md#διευθύνσεις-ip).

```bash
curl -fsSL -o /etc/bind/rpz/gr-blocklist-ips.rpz https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz
named-checkzone rpz-ip.gr-blocklist /etc/bind/rpz/gr-blocklist-ips.rpz
```

Προσθέστε τη zone στο `response-policy` και στο `named.conf.local`:

```text
response-policy { zone "rpz.gr-blocklist"; zone "rpz-ip.gr-blocklist"; };

zone "rpz-ip.gr-blocklist" {
    type primary;
    file "/etc/bind/rpz/gr-blocklist-ips.rpz";
    allow-query { none; };
};
```

## Ημερήσια ανανέωση

Αποθηκεύστε το ως `/usr/local/sbin/update-gr-blocklist` και δώστε του `chmod +x`. Αφαιρέστε τη γραμμή IP αν δεν χρησιμοποιείτε τη λίστα IP.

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

Εκτελέστε το κάθε μέρα, για παράδειγμα στις 05:30, από το `/etc/cron.d/gr-blocklist`:

```text
30 5 * * * root /usr/local/sbin/update-gr-blocklist
```
