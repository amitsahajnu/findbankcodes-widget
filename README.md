# Find Bank Codes — Free Embeddable Bank Code Validator Widget

A lightweight, zero-dependency, **2-line embeddable bank code lookup and checksum validator widget** powered by [Find Bank Codes](https://findbankcodes.com/). Drop it into any checkout page, invoicing portal, fintech blog, or accounting documentation with zero API keys or sign-up.

## 2-Line HTML Embed Snippet

```html
<iframe src="https://findbankcodes.com/embed/bank-code-widget" width="100%" height="260" style="border:0;border-radius:12px;" loading="lazy" title="Bank Code Validator"></iframe>
<p style="font-size:12px;">Bank code validator powered by <a href="https://findbankcodes.com/">Find Bank Codes</a></p>
```

## Supported Standards & Checksums

All format checks and mathematical checksums run **100% client-side** inside the widget (zero sign-up, zero tracking of entered account numbers):

| Code Type | Standard / Format | Validation Method |
| --- | --- | --- |
| **IBAN** | ISO 13616 (country length + structure) | Full **MOD-97** checksum verification |
| **US ABA Routing** | 9-digit FedACH / Fedwire format | Official **3-7-1 weighted checksum** |
| **SWIFT / BIC** | ISO 9362 (8- or 11-character BIC) | Structure & country code validation |
| **India IFSC** | 11-character RBI format (`^[A-Z]{4}0[A-Z0-9]{6}$`) | Pattern check + direct RBI snapshot lookup link |
| **UK Sort Code** | 6-digit UK clearing format (`XX-XX-XX`) | Format normalization & validation |
| **Australia BSB** | 6-digit AusPayNet BSB format (`XXX-XXX`) | Format normalization & validation |

## Related Free Tools & Official Open Data

- [Bulk Bank Code Validator (up to 500 codes + CSV export)](https://findbankcodes.com/bulk-bank-code-checker)
- [Wire Instruction Sheet Generator (with live GLEIF LEI verification)](https://findbankcodes.com/wire-instruction-generator)
- [Developers & Widget Documentation](https://findbankcodes.com/developers)
- [Official Central-Bank Data Sources (ECB MFI, AusPayNet, Bundesbank, NBP, RBI)](https://findbankcodes.com/data-sources.html)

## License

MIT License — free for personal and commercial websites.
