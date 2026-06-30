[Indeed Search Scraper](https://apify.com/dtrungtin/indeed-search-scraper?fpr=data)

### Canva Templates Scraper

Canva Templates Scraper is an [Apify actor](https://apify.com/actors) for extracting templates from [Canva](https://www.canva.com/). It is build on top of [Apify SDK](https://sdk.apify.com/) and you can run it both on [Apify platform](https://my.apify.com) and locally.
You should go to [www.canva.com](http://www.canva.com) and mouse over the "Templates" dropdown on the header and there you choose a category you want to scrape. It always has to have the format [https://www.canva.com/xxxx/templates/](https://www.canva.com/xxxx/templates/).

- Input
- Output
- Compute units consumption

### Input

| Field | Type | Description | Default value |
| --- | --- | --- | --- |
| startUrls | array | List of [Request](https://sdk.apify.com/docs/api/request#docsNav) objects that will be crawled. The URL can be a template list page `https://www.canva.com/banners/templates/`. | `https://www.canva.com/banners/templates/` |
| proxyConfiguration | object | Proxy must be always used when running on the platform | `{ "useApifyProxy": true }` |

### Output

Output is stored in a dataset. Each item is an information about a template. Example:

```
[{
  "url": "https://www.canva.com/templates/EAEeJtdDwwI-blue-and-orange-organic-and-handcrafted-welcome-message-elementary-back-to-school-banner/",
  "name": "Blue and Orange Organic and Handcrafted Welcome Message Elementary Back to School Banner",
  "colorList": [
    "#f0efed",
    "#0c5eaf",
    "#ed9f54",
    "#685347",
    "#cb4642"
  ],
  "fontList": [
    "Hero",
    "Marykate"
  ],
  "size": null,
  "categoryId": "tAEAieI2jOU",
  "templateId": "EAEeJtdDwwI",
  "typeId": "TAEJIJ68vc8",
  "frontImageUrl": "https://marketplace.canva.com/EAEeJtdDwwI/1/0/1600w/canva-blue-and-orange-organic-and-handcrafted-welcome-message-elementary-back-to-school-banner-0wSP4WNLyvw.jpg",
  "frontThumbImageUrl": "https://marketplace.canva.com/EAEeJtdDwwI/1/0/400w/canva-blue-and-orange-organic-and-handcrafted-welcome-message-elementary-back-to-school-banner-h2Zp-IRxzSU.jpg",
  "backImageUrl": null,
  "backThumbImageUrl": null
},
{
  "url": "https://www.canva.com/templates/EAEnshLmzZQ-blue-school-admission-registration-banner/",
  "name": "Blue School Admission Registration Banner",
  "colorList": [
    "#0e2e48",
    "#d5e2e9",
    "#94726e",
    "#a6b55c",
    "#e47b2b"
  ],
  "fontList": [
    "Montserrat Extra-Bold",
    "Montserrat Semi-Bold"
  ],
  "size": "72 × 36 in",
  "categoryId": false,
  "typeId": "CANVA_FOR_WORK",
  "frontImageUrl": "https://marketplace.canva.com/EAEnshLmzZQ/1/0/1600w/canva-blue-school-admission-registration-banner-_UNubrJDPn0.jpg",
  "frontThumbImageUrl": "https://marketplace.canva.com/EAEnshLmzZQ/1/0/400w/canva-blue-school-admission-registration-banner-dYsmwnrRXPU.jpg",
  "backImageUrl": null,
  "backThumbImageUrl": null
}]
```

### Compute units consumption

Keep in mind that it is much more efficient to run one longer scrape (at least one minute) than more shorter ones because of the startup time.

The average consumption is **1 Compute unit for crawling 800 templates** scraped

### Epilogue

Thank you for trying my actor. I will be very glad for a feedback that you can send to my email `dtrungtin@gmail.com`.