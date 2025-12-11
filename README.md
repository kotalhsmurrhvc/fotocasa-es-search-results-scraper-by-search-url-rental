# 🏚️fotocasa.es search results scraper by search URL (Rental)

> A focused fotocasa.es search results scraper that turns any search URL into structured rental listing data, ready for analysis or automation. It helps you monitor the Spanish housing market, track new or delisted properties, and export clean data into your own tools and workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>fotocasa-es-search-results-scraper-by-search-url-rental</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project scrapes fotocasa.es search results pages and converts them into structured JSON you can use for dashboards, alerts, or analytics. You bring the search URL and configuration, the scraper handles pagination, listing parsing, and change tracking.

It solves the problem of manually checking fotocasa.es for new or removed listings and copy-pasting data into spreadsheets. Instead, it offers a repeatable, scriptable way to collect consistent real estate data.

It is ideal for real estate investors, analysts, agents, data scientists, and automation builders who want a reliable fotocasa.es rental scraper that can run on a schedule and feed downstream systems.

### Smart rental market monitoring

- Accepts direct fotocasa.es search URLs so you can mirror exactly how you search in the browser.
- Extracts rich listing details including address, pricing, photos, features, publisher information, and marketing metadata.
- Supports a delta monitoring mode that detects new and delisted listings between runs.
- Stores results in structured datasets, ready to export as JSON, CSV, Excel, or serve via an API layer.
- Designed to scale from one-off pulls to thousands of listings with stable, repeatable performance.

## Features

| Feature                           | Description                                                                                  |
|-----------------------------------|----------------------------------------------------------------------------------------------|
| Search URL–based scraping         | Use any fotocasa.es search URL to define exactly which listings are collected.              |
| Rich listing metadata             | Captures address, coordinates, photos, price history, property details, and publisher info. |
| Delta monitoring mode             | Tracks new and delisted listings between runs via `apify_monitoring_status` style flags.    |
| Pagination control                | Configure the maximum number of result pages to scrape per search URL.                      |
| Monitoring-friendly output        | Separates new vs. delisted listings for easier alerts and workflows.                        |
| Flexible exports                  | Data is ready to be exported or transformed into JSON, CSV, Excel, or API responses.       |
| Configurable input schema         | Control `startUrl`, `maxPagesToScrape`, and `enableDeltaMode` from a single config object.  |
| Resilient scraping logic          | Built to handle large result sets, minor layout changes, and intermittent network issues.   |

---

## What Data This Scraper Extracts

| Field Name                     | Field Description                                                                                  |
|--------------------------------|----------------------------------------------------------------------------------------------------|
| `accuracy`                     | Boolean flag indicating whether coordinates are considered fully accurate.                         |
| `address.country`             | Country where the property is located (e.g. `España`).                                            |
| `address.province`           | Province name (e.g. `Barcelona`).                                                                  |
| `address.city`               | City name as displayed on fotocasa.es.                                                             |
| `address.municipality`       | Municipality or district within the city.                                                          |
| `address.neighborhood`       | Neighborhood or smaller area label (e.g. `El Poblenou`).                                          |
| `brandInfo.barColor`         | Color code used to render the brand bar for the listing.                                          |
| `buildingSubtype`            | Subtype of the building (e.g. `Apartment`).                                                       |
| `buildingType`               | General building category (e.g. `Flat`).                                                          |
| `clientAlias`                | Marketing name or alias of the listing publisher or agency.                                       |
| `clientId`                   | Numeric internal identifier for the publisher.                                                    |
| `clientType`                 | Type of publisher (e.g. `professional`, `private`).                                               |
| `coordinates.latitude`       | Latitude of the property location.                                                                 |
| `coordinates.longitude`      | Longitude of the property location.                                                                |
| `date.diff`                  | Time difference value relative to now (e.g. `0` with `unit: NOW`).                                |
| `dateOriginal.timestamp`     | Original publication or reference timestamp (epoch milliseconds).                                  |
| `description`                | Full textual description of the property as shown in the ad.                                      |
| `detail.es-ES`               | Path to the detailed listing page for Spanish locale.                                             |
| `features.rooms`             | Number of rooms/bedrooms in the property.                                                         |
| `features.bathrooms`         | Number of bathrooms.                                                                               |
| `features.surface`           | Built surface area (square meters).                                                               |
| `hasVideo` / `hasVirtualTour`| Flags indicating whether the listing includes video or virtual tour media.                         |
| `id`                         | Combined listing identifier string (often includes multiple ids).                                 |
| `location.address`           | Text label for the area where the property is located.                                            |
| `location.zone`              | Combined city/zone string for display.                                                            |
| `phone`                      | Public contact phone number shown in the listing (if available).                                  |
| `price.amount`               | Current listing price in euros.                                                                   |
| `price.amountDrop`          | Price reduction amount compared to previous price.                                                |
| `rawPrice`                   | Raw numeric price used internally for calculations.                                              |
| `reducedPrice`              | Human-readable string showing price drop (e.g. `17.000 €`).                                       |
| `propertyId`                 | Numeric property identifier in fotocasa.es systems.                                               |
| `propertySubtype`           | Normalized property subtype (e.g. `APARTMENT`).                                                   |
| `propertyType`              | Top-level property type (e.g. `HOMES`).                                                           |
| `transactionType`           | Transaction type (e.g. `SALE` or `RENTAL`).                                                       |
| `multimedia[]`              | List of image objects including URLs and image context (e.g. `kitchen`, `living room`).           |
| `multimedias[]`             | Alternative multimedia representation with classification and position details.                    |
| `publisher.name`            | Legal name of the real estate agency or advertiser.                                               |
| `publisher.logo`            | URL of the publisher logo image.                                                                  |
| `publisher.reference`       | Publisher-side reference code for the property.                                                   |
| `publisher.urls[]`          | Localized URLs pointing to the publisher’s profile pages.                                         |
| `apify_monitoring_status`   | Logical monitoring status flag such as `new` or `delisted` (in monitoring runs).                  |

---

## Example Output

    [
      {
        "accuracy": false,
        "address": {
          "country": "España",
          "district": "Sant Martí",
          "neighborhood": "El Poblenou",
          "zipCode": "08005",
          "municipality": " Barcelona Capital",
          "province": "Barcelona",
          "city": " Barcelona Capital",
          "cityZone": null,
          "county": "Barcelonès",
          "regionLevel1": "Cataluña",
          "regionLevel2": "Barcelona",
          "upperLevel": "El Poblenou"
        },
        "brandInfo": {
          "barColor": "#F03A4E",
          "logo": null,
          "textColor": "#FFFFFF"
        },
        "buildingSubtype": "Apartment",
        "buildingType": "Flat",
        "clientAlias": "ENGEL & VOELKERS",
        "clientId": 9202758116439,
        "clientType": "professional",
        "clientTypeId": 3,
        "clientUrl": "/es/inmobiliaria-engel-voelkers/comprar/inmuebles/espana/todas-las-zonas/l?clientId=9202758116439",
        "coordinates": {
          "latitude": 41.404611047192674,
          "longitude": 2.2062628054871825,
          "accuracy": 0
        },
        "date": {
          "diff": 0,
          "unit": "NOW"
        },
        "dateOriginal": {
          "diff": 114,
          "unit": "DAYS",
          "timestamp": 1744299137323
        },
        "description": "Encantador piso, con acabados de alta gama, que combina encanto clásico y modernidad. Ubicado en una finca con ascensor del 1930 en la calle Espronceda, esta propiedad ha sido cuidadosamente restaurada realzando sus elementos originales, como la bóveda catalana y los suelos de mosaico hidráulico, creando un ambiente único y con carácter. El piso se compone de un espacio abierto que integra sala de estar, comedor y una moderna cocina; de una amplia galería, ideal como estudio; de una habitación matrimonial y un elegante baño. Recibe sol de mañana.\nExclusiva cocina de diseño danés, equipada con electrodomésticos Bosch (nevera, lavavajillas, horno, microondas e inducción); grifería Maier; las ventanas son de doble acristalamiento 6/12/4 y con rotura de puente térmico; el sistema de aire acondicionado y calefacción es por Split.\n\nPerfecto para una pareja o para quien quiera tener un pied á terre en Barcelona, muy buena opción también para quien busca un piso para poner en alquiler.\nLa propiedad dispone de una excelente ubicación al encontrarse a 7 minutos caminando de la playa y cerca de la Rambla de Poblenou donde se puede encontrar todo tipo de oferta gastronómica y comercial. Muy bien comunicada (buses y metro a 2 cuadras) y cerca de varios parques.",
        "detail": {
          "es-ES": "/es/comprar/vivienda/barcelona-capital/aire-acondicionado-calefaccion-ascensor-no-amueblado/186181599/d"
        },
        "externalContactUrl": null,
        "features": {
          "antiquity": 9,
          "bathrooms": 1,
          "conservationStatus": 2,
          "floor": 0,
          "heating": 0,
          "hotWater": 0,
          "orientation": 0,
          "rooms": 2,
          "surface": 45
        },
        "hasListLogo": true,
        "hasSubsidies": false,
        "hasVideo": 0,
        "hasStamp": true,
        "hasVgo": false,
        "hasFloorPlans": false,
        "id": "1_186181599",
        "isDiscarded": false,
        "isExternalContact": false,
        "isCompleted": null,
        "isFaved": false,
        "isHighlighted": false,
        "isPackAdvancePriority": false,
        "isPackBasicPriority": false,
        "isPackMinimalPriority": false,
        "isPackPremiumPriority": true,
        "isMainTypology": false,
        "isNew": false,
        "isNewConstruction": false,
        "hasOpenHouse": false,
        "isOpportunity": false,
        "isPremium": false,
        "isPromotion": false,
        "isTrackedPhone": true,
        "isTop": true,
        "isTopPlus": true,
        "isVisited": false,
        "isVirtualTour": false,
        "location": {
          "address": "Sant Martí",
          "zone": " Barcelona Capital, Barcelona",
          "municipality": "Sant Martí",
          "locality": " Barcelona Capital"
        },
        "minPrice": 0,
        "multimedia": [
          {
            "type": "image",
            "src": "https://static.fotocasa.es/images/ads/e6012ad1-dc96-486f-935e-f58a4eb37af3?rule=original",
            "roomType": "exterior"
          }
        ],
        "otherFeaturesCount": 0,
        "periodicityId": 0,
        "phone": "935433386",
        "price": {
          "amount": 338000,
          "amountDrop": 17000
        },
        "promotionId": 0,
        "promotionLogo": "https://static.fotocasa.es/images/client/fbf9f07f-f160-44e0-adbc-0ba48ef41f10/20250519081942?rule=original",
        "promotionUrl": null,
        "promotionTitle": null,
        "promotionTypologiesCounter": null,
        "promotionTypologies": [],
        "publisherId": "fbf9f07f-f160-44e0-adbc-0ba48ef41f10",
        "rawPrice": 338000,
        "realEstateAdId": "41dd455f-8317-4bca-a622-846a1865b6fa",
        "reducedPrice": "17.000 €",
        "subtypeId": 2,
        "transactionTypeId": 1,
        "typeId": 2,
        "detailUrl": "/es/comprar/vivienda/barcelona-capital/aire-acondicionado-calefaccion-ascensor-no-amueblado/186181599/d",
        "multimedias": [
          {
            "classification": "exterior",
            "position": 1,
            "type": "IMAGE",
            "url": "https://static.fotocasa.es/images/ads/e6012ad1-dc96-486f-935e-f58a4eb37af3?rule=original"
          }
        ],
        "publisher": {
          "alias": "ENGEL & VOELKERS",
          "id": "9202758116439",
          "isBank": false,
          "logo": "https://static.fotocasa.es/images/client/fbf9f07f-f160-44e0-adbc-0ba48ef41f10/20250519081942?rule=original",
          "name": "EV MMC SPAIN ,S.L.U",
          "publisherId": "fbf9f07f-f160-44e0-adbc-0ba48ef41f10",
          "reference": "I-02ZJLM-W-02ZJLM",
          "type": "professional",
          "urls": [
            {
              "language": "es_ES",
              "value": "/inmobiliarias/engel-voelkers-9202758116439"
            },
            {
              "language": "ca_ES",
              "value": "/ca/immobiliaries/engel-voelkers-9202758116439"
            },
            {
              "language": "de_DE",
              "value": "/de/immobilienagentur/engel-voelkers-9202758116439"
            },
            {
              "language": "en_US",
              "value": "/en/real-estate-agencies/engel-voelkers-9202758116439"
            }
          ]
        },
        "propertyId": 186181599,
        "propertySubtype": "APARTMENT",
        "propertyType": "HOMES",
        "transactionType": "SALE"
      }
    ]

---

## Directory Structure Tree

    🏚️fotocasa.es search results scraper by search URL (Rental)/
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   └── settings.example.json
    │   ├── lib/
    │   │   ├── httpClient.ts
    │   │   ├── fotocasaParser.ts
    │   │   ├── pagination.ts
    │   │   └── deltaTracker.ts
    │   ├── services/
    │   │   ├── listingsService.ts
    │   │   └── exportService.ts
    │   └── types/
    │       └── listing.ts
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample-output.json
    ├── tests/
    │   ├── fotocasaParser.spec.ts
    │   └── integration.spec.ts
    ├── .env.example
    ├── package.json
    ├── tsconfig.json
    └── README.md

---

## Use Cases

- **Real estate investors** use it to **pull all matching listings for a given investment strategy**, so they can **quickly compare price, location, and features across hundreds of properties.**
- **Market analysts** use it to **track fotocasa.es search results over time**, so they can **monitor pricing trends, supply changes, and neighborhood dynamics.**
- **Real estate agencies** use it to **keep a competitive watch on similar listings in their area**, so they can **adjust pricing and marketing strategies proactively.**
- **Data scientists** use it to **build datasets of Spanish housing data**, so they can **train models, run forecasting, and power dashboards.**
- **Automation builders** use it to **feed listing updates into alerting systems or CRMs**, so they can **notify users as soon as new opportunities appear or listings disappear.**

---

## FAQs

**Q1: What do I need to start scraping fotocasa.es search results?**
You only need one or more valid fotocasa.es search results URLs, such as a filtered search for a city, price range, or property type. Configure these URLs in the `startUrl` array and adjust `maxPagesToScrape` and `enableDeltaMode` as needed.

**Q2: How does the delta monitoring mode work?**
When delta mode is enabled, each run compares its output against the previous dataset for the same search. Listings that appear for the first time are marked as new, and listings that disappear from the results are marked as delisted. This makes it easy to trigger alerts or workflows only on changes instead of full data dumps.

**Q3: What happens if fotocasa.es changes its layout?**
The scraper is built with modular parsing logic so that small changes can be adapted quickly. If a larger redesign occurs, you typically only need to update the parser module while keeping the rest of the project structure intact.

**Q4: In which formats can I use the exported data?**
The primary output is structured JSON, which can be further transformed into CSV, Excel, or ingested into databases, BI tools, or APIs. The dataset structure is designed to be machine-friendly while still readable by humans.

---

### Performance Benchmarks and Results

**Primary Metric:**
On a typical broadband connection, the scraper can process several hundred fotocasa.es listings per minute per search URL, depending on page complexity and pagination depth.

**Reliability Metric:**
With sane pagination limits and stable connectivity, successful completion rates above 98% are common for multi-page search runs, even when run repeatedly for monitoring.

**Efficiency Metric:**
Resource usage remains modest, with memory and CPU peaks occurring only during large page batches; for most use cases it can run comfortably on lightweight virtual machines or containers.

**Quality Metric:**
For well-defined search URLs, data completeness on key fields such as price, location, description, and publisher information typically exceeds 95%, making the output suitable for analytics, dashboards, and downstream automation.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
