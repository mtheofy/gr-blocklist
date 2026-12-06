# pfBlockerNG and other wildcard filters

[Back to the README](../README.en.md) · [Ελληνικά](wildcard-filters.md)

For filters that block a listed name **and all its subdomains**, use the root-domain list:

```text
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/wildcard/gr-blocklist-wildcard.txt
```

If your filter blocks only exact names, use the plain list instead:

```text
https://raw.githubusercontent.com/mtheofy/gr-blocklist/main/domains/gr-blocklist.txt
```

## pfBlockerNG

1. **Firewall → pfBlockerNG → DNSBL → DNSBL Groups → Add**.
2. Add the root-domain list URL as a source, state **ON**.
3. Enable wildcard blocking for the group (**TLD** must be enabled in the DNSBL settings).
4. Set **Update frequency** to **Once a day**, then save and run **Update → Force → Reload**.

Menu names differ between pfBlockerNG versions.

## Daily updates

Set your filter to download the URL again **once a day**. The file on the main branch changes whenever the catalogue
changes.
