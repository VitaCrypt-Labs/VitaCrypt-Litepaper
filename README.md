# VitaCrypt — Litepaper

Open litepaper for the **[VitaCrypt](https://vitacrypt.xyz)** project.

## About VitaCrypt

VitaCrypt builds a unified health profile from environmental data, genetics, wearables, labs and self-reports, and answers questions against it, with every finding tied to real literature.

Data is encrypted at rest under per-user keys. The master key is still server-side, so the platform is not blind today. A standalone blind-compute proof runs on Zama Concrete ML (client-held key, server computes on ciphertext alone); production blind compute is on the roadmap.

## What's in this repo

The public-facing litepaper covering:

- **Problem statement** — fragmented health data, generic advice, privacy risks
- **The VitaCrypt approach** — unified profile, evidence-checked guidance, blind compute as the trust layer
- **Architecture** — how encrypted data flows through the engine
- **Privacy model** — per-user keys, on-device key management, the blind-compute roadmap
- **Roadmap** — MVP → production blind compute → community governance

User journey case studies:
- [David's User Journey](David's%20User%20Journey%20with%20VitaCrypt.md)
- [Elena's User Journey: Hormonal Health & Longevity](Elena's%20User%20Journey%3A%20Hormonal%20Health%20%26%20Longevity.md)
- [Marcus's User Journey: Holistic Performance](Marcus's%20User%20Journey%3A%20Holistic%20Performance.md)

## Evidence, not vibes

Every recommendation cites real literature retrieved live from PubMed, Europe PMC and OpenAlex, graded by publication type; the model cannot invent citations, and fabricated PMIDs are stripped. Genetics is grounded on ClinVar, dbSNP and the GWAS Catalog. Anything preliminary is labelled as such, and anything clinical goes to a doctor.

## Why blind compute

Fully Homomorphic Encryption lets a server compute on encrypted data without decrypting it. That is the trust layer that makes centralising sensitive health data acceptable, and it is why it sits on the roadmap rather than in the headline: today the proof exists as a standalone run, not as the live path.

## Related

- Product site: [vitacrypt.xyz](https://vitacrypt.xyz)
- Landing repo: [vitacrypt-landing](https://github.com/VitaCrypt-Labs/vitacrypt-landing)
- Waitlist: on the site

## License

Creative Commons — Attribution-NonCommercial-ShareAlike (CC BY-NC-SA 4.0). Feel free to reference, quote, and build on — just credit and share alike.
