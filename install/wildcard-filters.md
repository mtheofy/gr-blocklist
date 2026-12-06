# pfBlockerNG και άλλα φίλτρα wildcard

[Πίσω στο README](../README.md) · [English](wildcard-filters.en.md)

Για φίλτρα που αποκλείουν ένα όνομα **και όλα τα subdomains του**, χρησιμοποιήστε τη λίστα root domains:

```text
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/wildcard/gr-blocklist-wildcard.txt
```

Αν το φίλτρο σας αποκλείει μόνο ακριβή ονόματα, χρησιμοποιήστε την απλή λίστα:

```text
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt
```

## pfBlockerNG

1. **Firewall → pfBlockerNG → DNSBL → DNSBL Groups → Add**.
2. Προσθέστε ως πηγή το URL της λίστας root domains, με κατάσταση **ON**.
3. Ενεργοποιήστε το wildcard blocking για το group (το **TLD** πρέπει να είναι ενεργό στις ρυθμίσεις DNSBL).
4. Ορίστε το **Update frequency** σε **Once a day**, αποθηκεύστε και εκτελέστε **Update → Force → Reload**.

Τα ονόματα των μενού διαφέρουν ανάμεσα στις εκδόσεις του pfBlockerNG.

## Ημερήσια ανανέωση

Ρυθμίστε το φίλτρο σας να κατεβάζει ξανά το URL **μία φορά την ημέρα**. Το αρχείο στο branch main αλλάζει κάθε φορά
που αλλάζει ο κατάλογος.
