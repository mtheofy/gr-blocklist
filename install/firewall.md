# Firewalls (λίστα IP)

[Πίσω στο README](../README.md) · [English](firewall.en.md)

`https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt`

Μία διεύθυνση IPv4 ανά γραμμή, με σχόλια `#`. Σε αντίθεση με τις λίστες DNS, ένα firewall σταματά και τις
συνδέσεις απευθείας στη διεύθυνση. Διαβάστε πρώτα την ενότητα [Διευθύνσεις IP](../README.md#διευθύνσεις-ip): ο αποκλεισμός μιας διεύθυνσης
αποκλείει κάθε ιστότοπο που φιλοξενείται σε αυτήν.

## nftables

Αποθηκεύστε το ως `/usr/local/sbin/update-gr-blocklist-ips` και δώστε του `chmod +x`. Κάθε εκτέλεση κατεβάζει τη
λίστα και αντικαθιστά το table `inet grbl` σε ένα βήμα, οπότε κάνει και την εγκατάσταση και την ανανέωση.
Κάνει drop την κίνηση από αυτόν τον host, καθώς και την κίνηση που κάνει forward (routers), προς τις διευθύνσεις της
λίστας.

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

Εκτελέστε το κατά την εκκίνηση και κάθε μέρα, από το `/etc/cron.d/gr-blocklist-ips`:

```text
@reboot   root sleep 60 && /usr/local/sbin/update-gr-blocklist-ips
30 5 * * * root /usr/local/sbin/update-gr-blocklist-ips
```

Έλεγχος: `nft list set inet grbl bad`.

## pfSense και OPNsense

1. **Firewall → Aliases → Add**, τύπος **URL Table (IPs)**, το παραπάνω URL, **Refresh frequency** `1` ημέρα.
2. Προσθέστε έναν κανόνα στο LAN interface που αποκλείει την κίνηση **προς** αυτό το alias.
