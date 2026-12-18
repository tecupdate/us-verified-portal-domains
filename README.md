# U.S. Verified Portal Domains (Open Reference Dataset — 2026)

Machine-readable JSON and CSV datasets of verified official login hostnames, parent servicing institutions, and customer/patient support helplines maintained by [Tecupdate](https://tecupdate.com/).

## Included Datasets

1. **U.S. Retail Store Credit Cards (`42` active cards)**
   - JSON: [`data/store-credit-cards-2026.json`](data/store-credit-cards-2026.json)
   - CSV: [`data/store-credit-cards-2026.csv`](data/store-credit-cards-2026.csv)
   - Fields: `card_name`, `issuing_bank`, `official_domain`, `helpline`, `guide_url`
   - Human-searchable directory: [Store Credit Cards Login Directory (2026)](https://tecupdate.com/store-credit-cards-directory)

2. **U.S. Hospital Epic MyChart Portals (`377` hospitals & medical centers)**
   - JSON: [`data/hospital-mychart-portals-2026.json`](data/hospital-mychart-portals-2026.json)
   - CSV: [`data/hospital-mychart-portals-2026.csv`](data/hospital-mychart-portals-2026.csv)
   - Fields: `hospital_name`, `region`, `official_domain`, `support_phone`, `guide_url`
   - Human-searchable directory: [Epic MyChart Hospital Portals Directory (2026)](https://tecupdate.com/mychart-patient-portals-directory)

## Common Use Cases

- Building anti-phishing allowlists for password managers and browser extensions
- Verifying authentic issuing-bank subdomains (`*.syf.com`, `d.comenity.net`, `*.accountonline.com`, `*.barclaysus.com`)
- Helping caregivers and digital literacy programs identify authentic hospital `mychart.*` subdomains and IT helpdesk numbers

## Verification Methodology

Every hostname in these datasets is cross-checked against official corporate root DNS records and cardholder/patient documentation. Full password reset steps, error-code matrices, and Guest Pay references are documented on each linked guide at [tecupdate.com](https://tecupdate.com/).

## License

Released under the [MIT License](LICENSE) for open research, security tooling, and non-commercial or commercial reference with attribution.
