# Input and output fields of the MyRealTrip Hotel Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string | `도쿄` | What you would type into MyRealTrip's accommodation search: a city, region or country (e.g. 도쿄, Tokyo, 오사카, 제주, 방콕, Paris) or a hotel name. Korean names match best. Not needed when you set `searchUrl`. |
| `searchUrl` | string | – | Full URL of a MyRealTrip accommodation search results page, e.g. https://accommodation.myrealtrip.com/union/products?keyword=도쿄&checkIn=2027-01-12&checkOut=2027-01-13&adultCount=2&selected=starRating%3Afivestar. Set the search and filters on MyRealTrip, then paste the URL here. When given, it overrides `search` and all filters; its dates and guests are used when it has them. |
| `maxItems` | integer | `100` | Maximum number of properties to scrape. |
| `checkIn` | string | – | Check-in date, YYYY-MM-DD, at most 365 days from today. Leave both dates empty to search a 1-night stay 7 days from today. |
| `checkOut` | string | – | Check-out date, YYYY-MM-DD, later than the check-in date. |
| `adults` | integer | `2` | Number of adult guests. |
| `childAges` | array | – | Age of each child traveling, one entry per child (0–17), e.g. [5, 9] for two children. Leave empty when no children travel. |
| `sortBy` | string | `recommended` | Order of the results, as on MyRealTrip's search page. One of `recommended`, `price_low_to_high`, `price_high_to_low`, `discount_high_to_low`. |
| `stayTypes` | array | – | Only properties of any of these types. Leave empty for all types. Any of `hotel`, `bnb`, `budget_hotel`, `hostel`, `korean_minbak`, `traditional`, `pension_villa`, `resort`, `apartment`, `camping_glamping`, `local_homestay`. |
| `minPrice` | integer | – | Lowest nightly price in Korean won. |
| `maxPrice` | integer | – | Highest nightly price in Korean won. |
| `minRating` | string | `any` | Only properties with at least this guest review score (out of 5). One of `any`, `3.5`, `4.0`, `4.5`. |
| `starRating` | array | – | Only properties with any of these star ratings. Any of `1`, `2`, `3`, `4`, `5`. |
| `freeCancellation` | boolean | `false` | Only properties with a free-cancellation rate. |
| `meals` | array | – | Only properties with a rate that includes any of these meals. Any of `all_inclusive`, `breakfast`, `dinner`. |
| `facilities` | array | – | Only properties with any of these facilities. Any of `wifi`, `laundry`, `parking`, `spa_sauna`, `fitness`, `pool`, `barbecue`, `pets`. |
| `roomViews` | array | – | Only properties with rooms that have any of these views. Any of `city`, `sea`, `mountain`. |
| `roomFeatures` | array | – | Only properties with rooms that have any of these features. Any of `air_conditioner`, `kitchen`, `terrace`, `washer`, `indoor_spa`. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
A value the site does not show is `null` or empty.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | integer | MyRealTrip property ID | `6894240` |
| `name` | string | Property name, in Korean | `신주쿠 워싱턴 호텔 메인` |
| `url` | string | Property page for your dates and guests | `https://accommodation.myrealtrip.com/union/products/6894240?…` |
| `propertyType` | string | Property type, in Korean | `호텔` |
| `propertyTypeCode` | string | Code of the property type | `HOTEL_V2` |
| `position` | integer | Place in the results, ads not counted | `1` |
| `isPromoted` | boolean | Shown as a promotion card in the results | `false` |
| `image` | string | Main photo URL | `https://dry7pvlp22cox.cloudfront.net/mrt-images-prod/2026/12…` |
| `city` | string | City or region, in Korean | `도쿄` |
| `latitude` | number | GPS latitude | `35.68718` |
| `longitude` | number | GPS longitude | `139.69296` |
| `starRating` | number | Star class, empty if unrated | `4` |
| `reviewScore` | number | Guest score out of 5, empty without reviews | `4.1` |
| `reviewCount` | integer | Number of reviews | `4553` |
| `reviewLabel` | string | Label of the score, such as 아주 좋음 (very good) | `아주 좋음` |
| `aiReviewSummary` | string | MyRealTrip's AI summary of the reviews | `신주쿠역과 도쿄도청이 가까워서 관광지 이동이 편하고, 공항 리무진 버스가 호텔 앞에서 바로 내려줘서 무거운…` |
| `facilities` | array | Facilities highlighted in the search results | `세탁 시설` |
| `rankLabel` | string | Popularity badge | `도쿄 인기 숙소 1위` |
| `pricePerNight` | number | Price per night without taxes | `236490` |
| `originalPricePerNight` | number | Crossed-out price, empty without a discount | `287551` |
| `discountPercent` | number | Discount in % shown by MyRealTrip, based on prices with taxes | `9` |
| `totalPrice` | number | Price of the whole stay with taxes | `525261` |
| `priceCurrency` | string | Always KRW | `KRW` |
| `extraFeesAtProperty` | boolean | Extra fees are due at the property, empty if sold out | `false` |
| `freeCancellation` | boolean | A free-cancellation rate is available | `true` |
| `isSoldOut` | boolean | No room for your dates and guests; all prices are then empty | `false` |
| `deals` | array | Coupons and promotions | `1/18~2/28최저가` |
| `bookingNote` | string | Note about recent bookings | `최근 23회 예약됨` |
| `availabilityNote` | string | Note about the rooms left at this rate | `해당 요금에 단 3개 남았어요` |
| `search` | string | Search text used, also when it came from a URL | `도쿄` |
| `checkIn` | string | Check-in date searched | `2027-03-26` |
| `checkOut` | string | Check-out date searched | `2027-03-28` |
| `nights` | integer | Length of the stay in nights | `2` |
| `adults` | integer | Adults searched | `2` |
| `children` | integer | Children searched | `0` |
| `scrapedAt` | string | Time of scraping, UTC | `2026-12-23T22:56:26Z` |
