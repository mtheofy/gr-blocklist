# GR Blocklist

**[English version](README.en.md)**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/mtheofy/gr-blocklist?display_name=tag)](https://github.com/mtheofy/gr-blocklist/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/mtheofy/gr-blocklist)](https://github.com/mtheofy/gr-blocklist/commits/main)

Ο [Εθνικός Κατάλογος Αποκλεισμού Κακόβουλων Ιστότοπων](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/) της Εθνικής Αρχής Κυβερνοασφάλειας (ιστότοποι
phishing, απάτης και malware που στοχεύουν Έλληνες χρήστες), σε μορφές που διαβάζουν τα φίλτρα DNS και τα
firewalls. Μόνο για αμυντική χρήση.

- [Πηγή](#πηγή)
- [Μορφές](#μορφές)
- [Εγκατάσταση](#εγκατάσταση)
- [Διευθύνσεις IP](#διευθύνσεις-ip)
- [Παραδείγματα χρήσης](#παραδείγματα-χρήσης)
- [Αναφορά προβλημάτων](#αναφορά-προβλημάτων)
- [Στατιστικά](#στατιστικά)
- [Συχνές ερωτήσεις](#συχνές-ερωτήσεις)
- [Ευχαριστίες](#ευχαριστίες)
- [Πώς δημιουργήθηκε το έργο](#πώς-δημιουργήθηκε-το-έργο)
- [Άδεια](#άδεια) και [Αποποίηση ευθύνης](#αποποίηση-ευθύνης)

## Πηγή

**[Εθνική Αρχή Κυβερνοασφάλειας, Εθνικός Κατάλογος Αποκλεισμού Κακόβουλων Ιστότοπων](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/)**

- Πιστό αντίγραφο του καταλόγου: ό,τι προσθέτει ή αφαιρεί η Αρχή, προστίθεται ή αφαιρείται και εδώ, με τις
  εξαιρέσεις παρακάτω. Δεν προστίθεται τίποτα από άλλες πηγές και δεν αφαιρείται τίποτα κατόπιν αιτήματος.
- Οι εγγραφές μένουν μέχρι να τις αφαιρέσει η Αρχή, ακόμη και μετά τη λήξη της περιόδου ισχύος τους. Η σελίδα της
  Αρχής δείχνει μόνο όσες βρίσκονται εντός της περιόδου ισχύος τους, γι' αυτό εμφανίζει λιγότερες.
- Παραλείπονται για λόγους ασφάλειας: λανθασμένες εγγραφές, public suffixes (`gr`, `com.gr`), domains του ελληνικού
  δημόσιου τομέα (π.χ. gov.gr), καθώς και ιδιωτικές και δεσμευμένες διευθύνσεις IP και διευθύνσεις δημόσιων DNS
  resolvers (π.χ. Cloudflare 1.1.1.1, Google 8.8.8.8, Quad9 9.9.9.9, OpenDNS 208.67.222.222).
- Παραλείπονται επίσης, το καθένα με τον λόγο στο [`review.txt`](review.txt):
  - ονόματα που **δεν υπάρχουν πλέον στο DNS** για 14 συνεχόμενες ημέρες (ελέγχονται καθημερινά με τον
    unfiltered resolver της Quad9)· ένα όνομα επιστρέφει την ημέρα που θα υπάρξει ξανά·
  - εγγραφές που μοιάζουν με **shared host μιας ευρέως χρησιμοποιούμενης υπηρεσίας** (π.χ. τον host συνδέσμων μιας
    υπηρεσίας newsletter): ο αποκλεισμός τους θα χαλούσε την υπηρεσία για όλους, οπότε κρατούνται σε αναμονή μέχρι
    να τις ελέγξει ο συντηρητής.
- Δεν συνδέεται με την Αρχή. Η σελίδα της Αρχής Κυβερνοασφάλειας είναι η επίσημη πηγή του καταλόγου.

## Μορφές

| Μορφή | Για | Αρχείο | Αποκλείει |
| --- | --- | --- | --- |
| AdBlock | AdGuard Home, AdGuard DNS, uBlock Origin | [`adblock/gr-blocklist.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/adblock/gr-blocklist.txt) | το domain και τα subdomains του |
| dnsmasq | dnsmasq, Pi-hole | [`dnsmasq/gr-blocklist.conf`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist.conf) | το domain και τα subdomains του |
| RPZ, wildcard | BIND, Unbound, Knot Resolver, PowerDNS Recursor | [`rpz/gr-blocklist-wildcard.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-wildcard.rpz) | το domain και τα subdomains του |
| RPZ, ακριβής | τους ίδιους DNS servers | [`rpz/gr-blocklist.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist.rpz) | ακριβώς τα ονόματα της λίστας |
| Root domains | pfBlockerNG και άλλα φίλτρα που αποκλείουν subdomains | [`wildcard/gr-blocklist-wildcard.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/wildcard/gr-blocklist-wildcard.txt) | μόνο root domains, χωρίς πρόθεμα `*.` |
| Απλή λίστα | οτιδήποτε άλλο | [`domains/gr-blocklist.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt) | ένα domain ανά γραμμή |
| IP, RPZ | BIND, Unbound, PowerDNS Recursor | [`rpz/gr-blocklist-ips.rpz`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/rpz/gr-blocklist-ips.rpz) | ονόματα που κάνουν resolve σε διεύθυνση IP της λίστας |
| IP, dnsmasq | dnsmasq, Pi-hole | [`dnsmasq/gr-blocklist-ips.conf`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/dnsmasq/gr-blocklist-ips.conf) | ονόματα που κάνουν resolve σε διεύθυνση IP της λίστας |
| IP, απλή | firewalls | [`ips/gr-blocklist-ips.txt`](https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/ips/gr-blocklist-ips.txt) | μία διεύθυνση IPv4 ανά γραμμή |

Το header κάθε αρχείου δείχνει την έκδοση, την ημέρα που η Αρχή ενημέρωσε τελευταία τον κατάλογό της, το πλήθος των
εγγραφών και ένα fingerprint των δεδομένων. Οι παραπάνω σύνδεσμοι δίνουν πάντα την τελευταία λίστα. Σταθερές
εκδόσεις με SHA-256 checksums υπάρχουν στη σελίδα
[Releases](https://github.com/mtheofy/gr-blocklist/releases).

## Εγκατάσταση

Κάθε σελίδα περιγράφει την εγκατάσταση και ένα παράδειγμα ημερήσιας ανανέωσης:

- [AdGuard Home](install/adguard-home.md)
- [dnsmasq](install/dnsmasq.md)
- [Pi-hole](install/pi-hole.md)
- [BIND 9 (RPZ)](install/bind.md)
- [Unbound (RPZ)](install/unbound.md)
- [pfBlockerNG και άλλα φίλτρα wildcard](install/wildcard-filters.md)
- [Firewalls: nftables, pfSense, OPNsense (λίστα IP)](install/firewall.md)

## Διευθύνσεις IP

Οι διευθύνσεις IPv4 του καταλόγου βρίσκονται σε ξεχωριστά αρχεία. Η χρήση τους είναι κατ' επιλογήν:

- Ένα φίλτρο DNS αποκλείει μόνο ονόματα που **κάνουν resolve** σε διεύθυνση της λίστας. Για συνδέσμους που
  χρησιμοποιούν απευθείας τη διεύθυνση χρειάζεται firewall.
- Μία διεύθυνση μπορεί να φιλοξενεί πολλούς άσχετους ιστότοπους (shared hosting). Ο αποκλεισμός της τους αποκλείει
  όλους.
- Δεν υπάρχει αρχείο IP για το AdGuard Home.

## Παραδείγματα χρήσης

```bash
# Είναι ένα domain στη λίστα;
curl -fsSL https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt | grep -Fx 'example.com'

# Μετά την εγκατάσταση, ένα domain της λίστας δεν πρέπει να κάνει resolve (dnsmasq: 0.0.0.0, RPZ: NXDOMAIN).
dig +short example.com @127.0.0.1
```

## Αναφορά προβλημάτων

[Ανοίξτε ένα issue](../../issues/new/choose) μόνο για **τεχνικό πρόβλημα με τα αρχεία**: αρχείο που δεν φορτώνεται ή
αποτυγχάνει στο `named-checkzone` ή στο `dnsmasq --test`, κενό ή κομμένο αρχείο, URL που δεν λειτουργεί, ή λίστα που
δεν συμφωνεί με τον κατάλογο.

**Αιτήματα για προσθήκη ή αφαίρεση domain δεν γίνονται δεκτά εδώ**, επειδή η λίστα απλώς αντιγράφει τον επίσημο
κατάλογο. Αν πιστεύετε ότι ένα domain έχει καταχωριστεί λανθασμένα ή ότι λείπει ένα κακόβουλο domain, επικοινωνήστε
με την [Εθνική Αρχή Κυβερνοασφάλειας](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/).
Οι αλλαγές της φτάνουν σε αυτή τη λίστα συνήθως την ίδια μέρα.

## Στατιστικά

<!-- STATS:START -->

| Μέτρηση | Τιμή |
| --- | ---: |
| Έκδοση | 0.3.0 |
| Domains στον κατάλογο (μετά τις εξαιρέσεις ασφαλείας) | 413 |
| Σε αναμονή ελέγχου | 0 |
| Απορρίφθηκαν μετά από έλεγχο | 3 |
| Ανύπαρκτα στο DNS για 14+ ημέρες (εκτός λίστας) | 0 |
| Domains στη λίστα | 413 |
| Root domains (λίστα wildcard) | 409 |
| Διευθύνσεις IPv4 (λίστες IP) | 11 |
| Λήξη περιόδου ισχύος, ακόμη στον πίνακα της Αρχής (στις 2026-12-23) | 91 |
| Εγγραφές κάτω από `.gr` | 15 |
| Διαφορετικά top-level domains | 57 |

Συχνότερα top-level domains:

| TLD | Εγγραφές |
| --- | ---: |
| `.com` | 134 |
| `.top` | 47 |
| `.app` | 32 |
| `.shop` | 30 |
| `.lol` | 26 |
| `.gr` | 15 |
| `.cc` | 14 |
| `.net` | 10 |
| `.org` | 10 |
| `.br` | 7 |

<!-- STATS:END -->

## Συχνές ερωτήσεις

**Το domain ή ο ιστότοπός μου είναι αποκλεισμένος. Τι μπορώ να κάνω;**
Αιτήματα για προσθήκη ή αφαίρεση domain δεν γίνονται δεκτά εδώ, επειδή η λίστα απλώς αντιγράφει τον επίσημο κατάλογο.
Αν πιστεύετε ότι ένα domain έχει καταχωριστεί λανθασμένα ή ότι λείπει ένα κακόβουλο domain, επικοινωνήστε με την
[Εθνική Αρχή Κυβερνοασφάλειας](https://cyber.gov.gr/ethnikos-katalogos-apokleismoy-kakovoylon-istotopon/). Για να επιτρέψετε άμεσα έναν ιστότοπο στο δικό σας δίκτυο, προσθέστε τον στην
allowlist του φίλτρου σας.

**Σημαίνει η καταχώριση ενός domain ότι ο κάτοχός του διέπραξε έγκλημα;**
Όχι. Η καταχώριση είναι τεχνικό μέτρο ασφάλειας, όχι κατηγορία.

**Θα σταματήσουν να λειτουργούν κανονικοί ιστότοποι;**
Δεν θα έπρεπε: public suffixes και domains του ελληνικού δημόσιου τομέα (π.χ. gov.gr) δεν περιλαμβάνονται ποτέ. Οι λίστες IP
μπορεί να επηρεάσουν άλλους ιστότοπους λόγω shared hosting (δείτε [Διευθύνσεις IP](#διευθύνσεις-ip)).

**Γιατί κάποια domains της λίστας δεν κάνουν πια resolve;**
Ένα όνομα που δεν υπάρχει στο DNS για 14 συνεχόμενες ημέρες αφαιρείται, και επιστρέφει αν εμφανιστεί ξανά. Ένα
όνομα στις πρώτες του 14 ημέρες, ή ένα όνομα που το lookup του αποτυγχάνει για άλλους λόγους (π.χ. server failure),
παραμένει στη λίστα.

**Γιατί λείπει από τη λίστα μια εγγραφή του καταλόγου;**
Δείτε το [`review.txt`](review.txt): περιέχει κάθε εγγραφή του καταλόγου που δεν δημοσιεύεται, με τον λόγο.

**Ποια μορφή να επιλέξω;**
Αυτή που διαβάζει απευθείας το λογισμικό σας (δείτε [Μορφές](#μορφές)).

**Υποστηρίζονται IDN domains (με μη λατινικούς χαρακτήρες);**
Ναι, σε μορφή punycode (`xn--...`).

**Πού είναι ο κώδικας που δημιουργεί τις λίστες;**
Συντηρείται ιδιωτικά· αυτό το repository περιέχει μόνο τις δημοσιευμένες λίστες.

## Ευχαριστίες

- Στον **Γιώργο Καργιωτάκη** ([void.gr](https://void.gr/)), συντηρητή του
  [greek-adblockplus-filter](https://github.com/kargig/greek-adblockplus-filter), για το feedback του, που οδήγησε σε
  πρόσθετους ελέγχους πριν δημοσιευτούν οι εγγραφές του καταλόγου.

## Πώς δημιουργήθηκε το έργο

Το repository αυτό και τα ιδιωτικά εργαλεία που δημιουργούν τις λίστες αναπτύχθηκαν με τη βοήθεια εργαλείων AI
(Claude Code, της Anthropic), με καθοδήγηση και έλεγχο από τον συντηρητή. Ο συντηρητής έχει μεγάλη εμπειρία στη
διαχείριση δικτύων και DNS, καθώς και στην κλασική διαχείριση συστημάτων Unix/Linux.

- Οι δημοσιευμένες λίστες συμφωνούν με τον κατάλογο της Αρχής, εκτός από τις εξαιρέσεις ασφαλείας που περιγράφονται
  στην ενότητα [Πηγή](#πηγή). Σε κάθε sync οι λίστες συγκρίνονται με τον κατάλογο, και πριν από κάθε δημοσίευση
  εκτελούνται πάνω από 200 αυτόματα tests.
- Τα αρχεία DNS έχουν φορτωθεί και δοκιμαστεί σε BIND, Unbound και dnsmasq.
- Ο συντηρητής χρησιμοποιεί τις λίστες στα δικά του συστήματα.

Ο κώδικας που γράφεται με τη βοήθεια AI μπορεί να περιέχει λάθη, όπως κάθε κώδικας. Δείτε την
[Αποποίηση ευθύνης](#αποποίηση-ευθύνης) και αναφέρετε τεχνικά προβλήματα [ανοίγοντας ένα issue](../../issues/new/choose).

## Άδεια

[GNU General Public License v3.0](LICENSE). Το κείμενο της άδειας είναι στα αγγλικά, που είναι η επίσημη γλώσσα του.

## Αποποίηση ευθύνης

Παρέχεται **«ως έχει», χωρίς καμία εγγύηση**. Η λίστα μπορεί να περιέχει λάθη και δεν θα είναι ποτέ πλήρης· οι
συντηρητές δεν ευθύνονται για οποιαδήποτε ζημία, απώλεια ή αποκλεισμό υπηρεσίας από τη χρήση της. Δοκιμάστε την πριν
βασιστείτε σε αυτήν και κρατήστε έναν τρόπο να επιτρέπετε νόμιμα domains. Η καταχώριση δεν αποτελεί διαπίστωση ενοχής
ούτε κατηγορία κατά οποιουδήποτε. Το έργο είναι ανεξάρτητο και δεν συνδέεται με την Εθνική Αρχή Κυβερνοασφάλειας ή
οποιονδήποτε κρατικό φορέα.
