# MyRealTrip Hotel Scraper: Python & JavaScript examples

Download the hotel prices that Korean travelers see on MyRealTrip (마이리얼트립), for any destination and travel dates, as JSON, CSV or Excel.

MyRealTrip is a South Korean travel platform that sells stays in Korea and worldwide, from hotels and resorts to Korean-run guesthouses.

These examples use the [MyRealTrip Hotel Scraper](https://apify.com/knagymate/my-real-trip-hotels-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by MyRealTrip.

## What you get

- **Price per night** without taxes and **total price** of the stay with taxes, in Korean won (`pricePerNight`, `totalPrice`)
- **Crossed-out price and discount** in percent (`originalPricePerNight`, `discountPercent`)
- **Coupons and promotions** (`deals`)
- **Free cancellation and sold-out status** (`freeCancellation`, `isSoldOut`)
- **Notes** such as "1 room left at this rate", in Korean (`availabilityNote`)
- **Guest score** and number of reviews (`reviewScore`, `reviewCount`)
- **MyRealTrip's AI summary** of the reviews (`aiReviewSummary`)
- **Property type, star rating, city**, coordinates and main photo (`propertyType`, `starRating`, `city`, `latitude`, `longitude`, `image`)
- **Filters** for price, rating, stars, meals, facilities and room views (`maxPrice`, `minRating`, `meals`, `facilities`, `roomViews`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Hotels and revenue managers:** check the price Korean guests see for your hotel and for the ones around it
- **Travel agencies and travel apps:** compare your own rates with the Korean market for the same dates
- **Newsletter and deal editors:** find the biggest discounts of a city
- **Market analysts:** follow prices and sold-out properties around Korean holidays

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "도쿄",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/my-real-trip-hotels-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("pricePerNight"), item.get("discountPercent"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "도쿄",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/my-real-trip-hotels-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.pricePerNight, item.discountPercent);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 properties or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Track competitor rates | 4 to 4.5-star hotels in Tokyo for a fixed weekend in cherry blossom season. Run it on a schedule to see how rates move. | [competitor-rates.json](examples/competitor-rates.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |
| Find cheap, well-rated hotels | Lowest total price first, only hotels in and around Osaka with a guest score of at least 4.0 out of 5. | [cheapest-hotels.json](examples/cheapest-hotels.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |
| Find the biggest discounts | 5-star hotels in Bangkok, highest discount first, with the crossed-out price. | [biggest-discounts.json](examples/biggest-discounts.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |
| Plan a family stay | Resorts with a pool in and around Da Nang for two adults and two children (5 and 9), up to 400,000 won a night. | [family-resorts.json](examples/family-resorts.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |
| List Korean-run guesthouses | Korean-run guesthouses and apartments (minbak, 한인민박) in and around Paris, often with coupons in `deals`. | [korean-guesthouses.json](examples/korean-guesthouses.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |
| Check holiday availability | 5-star hotels in Busan over the Lunar New Year 2027, from a pasted search URL. `isSoldOut` shows which ones are already full. | [holiday-availability.json](examples/holiday-availability.json) | [Run it](https://apify.com/knagymate/my-real-trip-hotels-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new prices to Google Sheets or Slack and compare `totalPrice` by `propertyId`.
- **Apify API**: start runs and read results from your own code, as in the scripts above.
- **AI agents**: let an assistant look up Korean hotel prices through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What can I search for?** A city, region or country, or a hotel name. Korean names such as `도쿄` or `오사카` match best. You can also paste the URL of a MyRealTrip stay search (`https://accommodation.myrealtrip.com/union/products?keyword=...`) with the filters you set on the site. Links to a single property don't work. Results can include places next to the city you searched for.

**What are the limits?** One destination per run. The Actor returns up to 100 properties by default; `maxItems` changes that. Check-in can be at most 365 days ahead and a stay at most 30 nights. Without dates it searches one night, seven days from the day of the run.

**Which price should I compare?** `totalPrice` is the whole stay with taxes, `pricePerNight` is one night without taxes. The low to high sort follows the price with taxes, so `pricePerNight` can jump a little. All prices are in Korean won, and they are empty when a property is sold out.

**What is not included?** Room types, separate room rates and the texts of guest reviews. You get one row per property with the price shown in the search results. Names, labels and notes are in Korean, as on the site.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of MyRealTrip and with the privacy laws that apply to you.

## Related Actors by the same author

- [MyRealTrip Tours & Tickets Scraper](https://apify.com/knagymate/my-real-trip-tours-scraper): tours, tickets and activities on the same site.
- [Yeogi Hotel Scraper](https://apify.com/knagymate/yeogi-scraper): hotel, motel and pension prices in Korea.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices and availability on Agoda.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/my-real-trip-hotels-scraper/issues). The [Store page](https://apify.com/knagymate/my-real-trip-hotels-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
