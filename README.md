[Databaza Cz A Sk Firiem Z Google Maps Cz Sk Business Leads](https://apify.com/xmiso_scrapers/databaza-cz-a-sk-firiem-z-google-maps-cz-sk-business-leads?fpr=data)

# CZ & SK Business Leads with Emails, scraped from Google Maps

**🇸🇰 Databáza českých a slovenských firiem s kontaktmi:**

Hľadáš cenovo dostupný zdroj kvalitných B2B kontaktov na Slovensku a v Českej republike?

Náš **CZ & SK Business Leads Scraper** ti poskytne tisíce overených obchodných kontaktov priamo z Google Maps, vrátane **e-mailov a odkazov na sociálne siete** – za zlomok ceny oproti iným poskytovateľom.

---

The **CZ & SK Business Leads Scraper** is a high-volume, continuously updated tool that extracts business leads directly from Google Maps and found websites, including **emails and social links**.

---

## Features

- **CZ & SK Leads**: Business contacts enriched with emails and websites.
- **Category Search**: Choose from hundreds of Google Business categories.
- **Country Filtering**: Target **Czech Republic (CZ)**, **Slovakia (SK)**, or both.
- **Social Links Included**: Facebook, Instagram, and LinkedIn when available.
- **Review Data**: Reviews count and average score included.
- **Flexible Output**: Download as CSV, Excel, or JSON—ready for CRM or marketing tools.
- **Up to 50,000 Leads Per Run**: Adjustable `max_results` parameter.
- **Continuously Updated**: New leads added and verified daily.

---

## Input Options

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| `category` | string | Preddefinovaná kategória podnikania (napr. `pekáreň`, `zubár`). | `dentist` |
| `country` | string | `CZ`, `SK`, alebo `ALL` pre obe krajiny. | `CZ` |
| `max_results` | integer | Maximálny počet výsledkov na jeden beh (1–50,000). | `2000` |

---

## Output Fields

Each lead contains:

- `name`
- `street`
- `city`
- `country`
- `country_code`
- `url`
- `phone_number`
- `email`
- `google_business_categories`
- `google_maps_url`
- `review_score`
- `reviews_number`
- `facebook`
- `instagram`
- `linkedin`

---

## Example Usage

**Example Input**

```
{
  "category": "dentist",
  "country": "CZ",
  "max_results": 500
}
```