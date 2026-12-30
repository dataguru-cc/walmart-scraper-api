# Walmart Scraper API

Scrape Walmart with a JSON API. This repo has working Python examples for DataGuru's Walmart scraper APIs: Walmart Product Details and Walmart Search.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0019 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## Walmart APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [Walmart Product Details](#walmart-product-details) | Scrape Walmart product details, pricing, stock, local store pickup, aisle location, and seller info. | $0.0019 | [https://dataguru.cc/apis/walmart-products-details/](https://dataguru.cc/apis/walmart-products-details/) |
| [Walmart Search](#walmart-search) | Search Walmart by keyword or search URL and get matching products, seller details, ratings and reviews. | $0.0036 | [https://dataguru.cc/apis/walmart-search/](https://dataguru.cc/apis/walmart-search/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/walmart-scraper-api.git
cd walmart-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py walmart-products-details
```

## Examples

Every example covers all 2 Walmart APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O walmart.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### Walmart Product Details

Scrape Walmart product details, pricing, stock, local store pickup, aisle location, and seller info.

- Endpoint: `POST https://api.dataguru.cc/api/v1/walmart/products/details`
- Price: $0.0019 per successful request ($1.90 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/walmart-products-details/
- Documentation: https://dataguru.cc/documentation/walmart-products-details/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | no | Two-letter country code to localise results (e.g. US). Default: `US`. |
| `product_url` | string | yes | Provide the full Walmart Product URL to scrape. |
| `zip_code` | string | no | US ZIP code to check local pickup availability and aisle location (e.g. 75001). |

**Response fields:** `search_information`, `product_results`, `reviews_results`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/walmart/products/details" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_url": "https://www.walmart.com/ip/New-Gourmia-1700W-6-Slice-Digital-Toaster-Oven-Air-Fryer-With-19-One-Touch-Presets-Stainless-Steel/1438286796?classType=VARIANT&athbdg=L1102"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "search_information": {
    "location": {
      "postal_code": "95829",
      "province_code": "CA",
      "city": "Sacramento"
    }
  },
  "product_results": {
    "us_item_id": "16101019328",
    "product_id": "67RCRO5D6PS6",
    "variants": [
      "actual_color-whiteicing"
    ],
    "upc": "829486290282",
    "title": "Beautiful 6 Qt Air Fryer with TurboCrisp Technology, EverGood Ceramic Nonstick Coating, White Icing by Drew Barrymore",
    "short_description": "Make weeknight dinners easier (and crispier) with the Beautiful 6qt Air Fryer. Designed with Drew’s signature gold accents and a sleek, touch-activated display, it fits up to 5lb of food—perfect for feeding 5 to 7 people. TurboCrisp™ Technology circulates hot air evenly for fast, golden results with little to no oil. Whether you’re air frying, roasting, reheating or dehydrating, this fryer makes…",
    "detailed_description_html": "<ul>  <li>Made with EverGood™ Ceramic Coating, our signature nonstick coating with no intentionally added PFAS, PTFE, lead or cadmium</li>  <li>TurboCrisp™ technology for fast, crispy and evenly cooked food</li>  <li>75% less fat than traditional deep frying; little to no oil needed</li>  <li>Large 6qt capacity holds up to 5lb food</li>  <li>Feeds 5-7 people and is ideal for chicken wings, small…",
    "category": [
      {
        "name": "Services",
        "url": "https://www.walmart.com/services"
      },
      {
        "name": "Immersive Shopping Suite",
        "url": "https://www.walmart.com/cp/immersive-shopping-suite/2795380"
      }
    ],
    "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
    "seller_name": "Walmart.com",
    "seller_display_name": "Walmart.com",
    "delivery_date": "2026-12-15T22:59:00.000Z",
    "specifications": [
      {
        "name": "Cooking appliance functions",
        "value": "Air Fry, Roast, Reheat, Dehydrate"
      },
      {
        "name": "Volume capacity",
        "value": "6 qt"
      }
    ],
    "product_page_url": "https://www.walmart.com/ip/Beautiful-6-Qt-Air-Fryer-with-TurboCrisp-Technology-EverGood-Ceramic-Nonstick-Coating-White-Icing-by-Drew-Barrymore/16101019328?classType=VARIANT&athbdg=L1300",
    "price_map": {
      "price": 59.0,
      "currency": "USD",
      "was_price": {
        "price": 69.0,
        "price_string": "$69.00",
        "currency_unit": "USD"
      }
    },
    "shipping_fee": {
      "price": 0,
      "priceString": "$0.00"
    },
    "min_quantity": 1,
    "max_quantity": 0,
    "condition_offers": [
      {
        "offer_id": "AB0DB4782BF73F5D92D56A02CCA86420",
        "condition": "New",
        "condition_group": "New",
        "availability": "In stock",
        "in_stock": true,
        "price": 59,
        "price_string": "$59.00"
      }
    ],
    "condition": "New",
    "images": [
      "https://i5.walmartimages.com/seo/Beautiful-6-Qt-Air-Fryer-with-TurboCrisp-Technology-EverGood-Ceramic-Nonstick-Coating-White-Icing-by-Drew-Barrymore_6dbe3973-0fe5-4497-af08-440582489049.bdefddc6b03421093f30c77e4fb81dc7.jpeg",
      "https://i5.walmartimages.com/asr/d6308a3b-c31c-47c0-bc5a-8fc36bac4e29.30655643c3f41f972d0c8013c79008b3.jpeg",
      "https://i5.walmartimages.com/asr/addb5034-40b9-43e8-aada-d730acd90434.eb432bc2671dbc6d2885f13d7771a875.jpeg",
      "https://i5.walmartimages.com/asr/cdd002f7-9af5-4ab4-b0e9-b8637877a883.e78fa27d32de886d6652059b0b8159d2.jpeg",
      "https://i5.walmartimages.com/asr/e4e2e14a-f28c-4d8c-8fce-de462c930f3f.2ddb3fc8cef699f1d042ab49830bd71b.jpeg"
    ],
    "manufacturer": "Beautiful",
    "manufacture_number": "29028",
    "product_type": "Air Fryers",
    "product_type_id": "ib_air_fryers",
    "warranty": {
      "information": "Limited Two-Year Warranty. Sensio Inc. dba Made by Gather™ hereby warrants that for a period of TWO YEARS from the date of purchase, this product will be free from mechanical defects in material and workmanship, and for 90 days in respect to non-mechanical parts. At its sole discretion, Sensio Inc. dba Made by Gather™ will either repair or replace the product found to be defective or issue a…",
      "length": null,
      "url": "https://beautifulbydrew.com/pages/warranty"
    },
    "warnings": [
      {
        "name": "WARNING - California Proposition 65",
        "value": "WARNING: Cancer and Resproductive Harm - www.P65Warnings.ca.gov."
      },
      {
        "name": "State Chemical Disclosure",
        "value": "No"
      }
    ],
    "reviews": 22379,
    "rating": 4.6,
    "offer_id": "AB0DB4782BF73F5D92D56A02CCA86420",
    "offer_type": "ONLINE_AND_STORE",
    "walmart_plus_member": false,
    "early_access_event": false,
    "offers": [
      {
        "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
        "catalog_seller_id": 0,
        "seller_name": "Walmart.com",
        "seller_display_name": "Walmart.com",
        "price": 59.0
      }
    ],
    "variant_swatches": [
      {
        "name": "Actual Color",
        "available_selections": [
          {
            "id": "actual_color-black",
            "name": "Black",
            "products": [
              {
                "product_id": "4GV6N6WHZ2JC",
                "dataguru_link": "https://api.dataguru.com/walmart/product?api_key=&product_id=4GV6N6WHZ2JC",
                "variants": [
                  "actual_color-black"
                ],
                "in_stock": "OUT_OF_STOCK",
                "price_map": {
                  "price": 59.0,
                  "currency": "USD",
                  "was_price": {
                    "price": 69.0,
                    "price_string": "$69.00",
                    "currency_unit": "USD"
                  }
                }
              }
            ]
          },
          {
            "id": "actual_color-blacksesame",
            "name": "Black Sesame",
            "products": [
              {
                "product_id": "7BVKG2L72WKI",
                "dataguru_link": "https://api.dataguru.com/walmart/product?api_key=&product_id=7BVKG2L72WKI",
                "variants": [
                  "actual_color-blacksesame"
                ],
                "in_stock": "OUT_OF_STOCK",
                "price_map": {
                  "price": 59.0,
                  "currency": "USD",
                  "was_price": {
                    "price": 69.0,
                    "price_string": "$69.00",
                    "currency_unit": "USD"
                  }
                }
              }
            ]
          }
        ]
      }
    ],
    "description": "Made with EverGood™ Ceramic Coating, our signature nonstick coating with no intentionally added PFAS, PTFE, lead or cadmium TurboCrisp™ technology for fast, crispy and evenly cooked food 75% less fat than traditional deep frying; little to no oil needed Large 6qt capacity holds up to 5lb food Feeds 5-7 people and is ideal for chicken wings, small roast chickens, pastries, burgers and more 4…",
    "has_seller_badge": null,
    "brand": "Beautiful",
    "standard_delivery_date": "2026-12-15T22:59:00.000Z",
    "fulfillment_type": "FC",
    "in_stock": true,
    "out_of_stock": false,
    "price": 59.0,
    "currency": "USD",
    "was_price": 69.0,
    "fulfillment_badge": null,
    "fulfillment_title": "title_shipToHome_date_delivery"
  },
  "reviews_results": {
    "ratings": [
      {
        "starts": 1,
        "count": 1175,
        "stars": 1,
        "percentage": 5.0
      },
      {
        "starts": 2,
        "count": 376,
        "stars": 2,
        "percentage": 2.0
      }
    ],
    "reviews": {
      "rating": 4.6,
      "count": 22379,
      "recommended_percentage": 45,
      "top_positive": {
        "title": "Excellent!",
        "text": "I've used this air fryer only a few times so far, but I'm already very impressed by it. It's extremely easy to operate, the basket is plenty roomy, and it's easy to clean. The basket is nonstick and my food comes out crispy in a much shorter time than it would take in the oven.\n\nAll of that and it looks good, too. I'm very pleased!",
        "rating": 5.0,
        "positive_feedback": 4,
        "negative_feedback": 0,
        "review_submission_time": "2/23/2026",
        "user_nickname": "Peggy",
        "customer_type": [
          "VerifiedPurchaser"
        ]
      },
      "top_negative": {
        "title": "this is not the same one",
        "text": "I ordered the beautiful six quart air fryer 3 years ago and it was great. I ordered another one and it came previously used obviously and not the same quality as the previous one I had. the plastic looks cheap the door doesn't close flushed. in the description the measurements do not match the item I got.",
        "rating": 1.0,
        "positive_feedback": 5,
        "negative_feedback": 0,
        "review_submission_time": "3/4/2026",
        "user_nickname": "christine",
        "customer_type": [
          "VerifiedPurchaser"
        ]
      },
      "top_mentions": [
        {
          "score_percentage": null,
          "name": "Design",
          "count": 1627
        },
        {
          "score_percentage": null,
          "name": "Ease Of Use",
          "count": 673
        }
      ],
      "customer_reviews": [
        {
          "title": "Beautiful in Every Way! 🩷 ⭐⭐⭐⭐⭐",
          "text": "This is my second Beautiful by Drew Barrymore air fryer, so I already know how well these appliances perform.  My original has served me well, and I was excited to upgrade to this 6-quart model.\n\nFirst, the color is absolutely gorgeous! The soft blush pink is even prettier in person, it's more of a light peach color and the tomato-red trim and gold handle are beautiful finishing touches. It looks…",
          "rating": 5.0,
          "review_submission_time": "11/17/2026",
          "user_nickname": "PBJ",
          "customer_type": [
            "VerifiedPurchaser",
            "top1000Contributor"
          ]
        },
        {
          "title": "Pleasantly surprised Recommend Purchase",
          "text": "Very happy so far! Love the large 6qt drawer but smaller appliance in general than previous one owed and have ordered several and returned bc they were so big on counter. I have used it 5-10 times it air fry's very consistently each use and over entire basket, no one side more done. The reheat options has preselected temp so I haven't overcooked in attempt to thoroughly reheat an item. Easy to…",
          "rating": 5.0,
          "review_submission_time": "12/8/2026",
          "user_nickname": "janice",
          "customer_type": [
            "VerifiedPurchaser"
          ]
        }
      ]
    }
  },
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "Walmart Product Details",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### Walmart Search

Search Walmart by keyword or search URL and get matching products, seller details, ratings and reviews.

- Endpoint: `POST https://api.dataguru.cc/api/v1/walmart/search`
- Price: $0.0036 per successful request ($3.60 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/walmart-search/
- Documentation: https://dataguru.cc/documentation/walmart-search/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | no | Two-letter country code to localise results (e.g. US). Default: `US`. |
| `page` | integer | no | Page number of search results. Default: `1`. |
| `query` | string | yes | Search keyword or full Walmart search URL (e.g. "air fryer" or "https://www.walmart.com/search?q=air+fryer"). |

**Response fields:** `title`, `description`, `totalItemCount`, `item`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/walmart/search" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "https://www.walmart.com/search?q=air+fryer"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "search_results": [
    {
      "title": "Results for \"air fryer\"",
      "description": null,
      "totalItemCount": 2045,
      "item": [
        {
          "title": "Mainstays Air Fryer, 2.2 Quart, 1150W, Arctic Black with Non-Stick Basket",
          "id": "71THXJTTSOJK",
          "usItemId": "14869163406",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/Mainstays-Air-Fryer-2-2-Quart-1150W-Arctic-Black-with-Non-Stick-Basket_febdb09c-4fdd-42fe-bb1a-9a30ee71b20f.a73b397aebcabc4231ab8d1425f36ff9.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/Mainstays-Air-Fryer-2-2-Quart-1150W-Arctic-Black-with-Non-Stick-Basket/14869163406?classType=VARIANT",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "2E21891C1EDC3F2D8B4916E445EC1072"
          },
          "multiple_options_available": true,
          "rating": 4.5,
          "reviews": 8489,
          "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
          "catalogSellerId": "0",
          "seller_name": "Walmart.com",
          "availability_status": "In stock",
          "current_price": "$29.98",
          "before_price": "",
          "price_range_string": "$29.98 - $49.00",
          "sponsored": false
        },
        {
          "title": "7.5 QT Air Fryer, 95% Less Oil, 360°Air Circulation, 8-in-1 Air Fryer Oven with Grill Plate, Digital LED Touch Screen, Visible Window & Light, Large Capacity Air Fryer with 8 Presets, Nonstick Black",
          "id": "643K2B0PIWJP",
          "usItemId": "20651661706",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/7-5-QT-Air-Fryer-95-Less-Oil-360-Air-Circulation-8-in-1-Air-Fryer-Oven-Grill-Plate-Digital-LED-Touch-Screen-Visible-Window-Light-Large-Capacity-Air-F_2711f272-0a76-4e4a-a5cf-606a82b94808.467fe5997edbc25da099f6328e4961de.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/7-5-QT-Air-Fryer-95-Less-Oil-360-Air-Circulation-8-in-1-Air-Fryer-Oven-Grill-Plate-Digital-LED-Touch-Screen-Visible-Window-Light-Large-Capacity-Air-F/20651661706?classType=VARIANT&athbdg=L1800",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "$23.00",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "C332976185F736CA80EC67BDBE1BC7F8"
          },
          "multiple_options_available": false,
          "rating": 4.4,
          "reviews": 508,
          "seller_id": "7CB376F877894EB6967F37B4F6D02DD8",
          "catalogSellerId": "103082009",
          "seller_name": "JINGHUITONG OFFICIAL",
          "availability_status": "In stock",
          "current_price": "$56.99",
          "before_price": "$459.88",
          "price_range_string": "",
          "sponsored": false
        }
      ]
    },
    {
      "title": "4 stars and above",
      "description": null,
      "totalItemCount": 10,
      "item": [
        {
          "title": "7 Qt Air Fryer , 1700W, 8-in-1 Touch Controls, ,Stainless Steel,Glass Viewing Window, Nonstick & Dishwasher Safe Frying Basket",
          "id": "5UL45LKAHDCX",
          "usItemId": "20976522906",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/5-Qt-Large-Capacity-Air-Fryer-Black-LED-Touch-Screen-Nonstick-Dishwasher-Safe-Basket-Healthy-Home-Cooking_d66cade9-f7fe-46a6-b4d1-91dd146376a3.cdcff8f71fc6ec989d320dcb90551d9a.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/5-Qt-Large-Capacity-Air-Fryer-Black-LED-Touch-Screen-Nonstick-Dishwasher-Safe-Basket-Healthy-Home-Cooking/20976522906?classType=VARIANT&athbdg=L1800",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "FBFF28E010293225B61D8E7215243E53"
          },
          "multiple_options_available": false,
          "rating": 4.5,
          "reviews": 796,
          "seller_id": "DBFF3F64084A4945BE0070D81E25A0E2",
          "seller_name": "Mguzdi",
          "availability_status": "In stock",
          "current_price": "$69.98",
          "before_price": "$158.00",
          "price_range_string": "",
          "sponsored": true
        },
        {
          "title": "Ninja Air Fryer Pro XL 6.5-Qt, 4-in-1, Air Crisp Technology, Nonstick Crisper Plate, AF180 Black",
          "id": "4S448MZ287YW",
          "usItemId": "5113283415",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/Ninja-Air-Fryer-Pro-XL-6-5-Qt-4-in-1-Air-Crisp-Technology-Nonstick-Crisper-Plate-AF180-Black_fececc23-a965-4628-b7d4-bf9ba169e510.c49c4f561617fcc1d9843380291a6718.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/Ninja-Air-Fryer-Pro-XL-6-5-Qt-4-in-1-Air-Crisp-Technology-Nonstick-Crisper-Plate-AF180-Black/5113283415?classType=VARIANT&athbdg=L1300",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "0690D5D9B1043071BBDB8582AAB3CEE8"
          },
          "multiple_options_available": false,
          "rating": 4.6,
          "reviews": 8550,
          "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
          "seller_name": "Walmart.com",
          "availability_status": "In stock",
          "current_price": "$98.00",
          "before_price": "$109.00",
          "price_range_string": "",
          "sponsored": true
        }
      ]
    },
    {
      "title": "Results for \"air fryer\"",
      "description": null,
      "totalItemCount": 2045,
      "item": [
        {
          "title": "bella 4 Qt Slim Digital Air Fryer with EverGood™ Ceramic Nonstick Coating, 6 Preset Cooking Options, Oatmilk",
          "id": "2889FBUQ7MQG",
          "usItemId": "5901579739",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/bella-4-Qt-Slim-Digital-Air-Fryer-with-EverGood-Ceramic-Nonstick-Coating-6-Preset-Cooking-Options-Oatmilk_dfa6a515-39d4-4ece-a31a-dcca5d98e65f.5b5a2603e0e0ea720c2cec64e6c0ee7d.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/bella-4-Qt-Slim-Digital-Air-Fryer-with-EverGood-Ceramic-Nonstick-Coating-6-Preset-Cooking-Options-Oatmilk/5901579739?classType=VARIANT",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "9E845DBE790B3D509AD28F1F9782B4DE"
          },
          "multiple_options_available": true,
          "rating": 4.7,
          "reviews": 3905,
          "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
          "catalogSellerId": "0",
          "seller_name": "Walmart.com",
          "availability_status": "In stock",
          "current_price": "$49.99",
          "before_price": "$59.99",
          "price_range_string": "$49.99 - $116.49",
          "sponsored": false
        },
        {
          "title": "HYSapientia 24QT Dual Zone Air Fryer Oven With Rotisserie,10-in-1 Full Stainless Steel Air Fryer Toaster Oven 1800W For Family Cooking",
          "id": "5OLHK28V8CRQ",
          "usItemId": "19976971506",
          "type": "VARIANT",
          "thumbnail": "https://i5.walmartimages.com/seo/HYSapientia-24QT-Dual-Zone-Air-Fryer-Oven-With-Rotisserie-10-in-1-Full-Stainless-Steel-Air-Fryer-Toaster-Oven-1800W-For-Family-Cooking_31f10997-6672-480c-bf6e-a6ca68dd144f.a0e1329b8ecb03d084f157610ad5402d.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
          "brand": null,
          "canonicalUrl": "https://www.walmart.com/ip/HYSapientia-24QT-Dual-Zone-Air-Fryer-Oven-With-Rotisserie-10-in-1-Full-Stainless-Steel-Air-Fryer-Toaster-Oven-1800W-For-Family-Cooking/19976971506?classType=VARIANT&athbdg=L1800",
          "returnPolicy": {
            "returnable": null,
            "freeReturns": null,
            "returnWindow": {
              "value": null,
              "unitType": "Day"
            },
            "returnPolicyText": null
          },
          "shipping": "",
          "free_shipping": false,
          "two_day_shipping": false,
          "free_shipping_with_walmart_plus": false,
          "primary_offer": {
            "offer_id": "15869C5664803CA29ED6EA05ED73C7D3"
          },
          "multiple_options_available": true,
          "rating": 4.0,
          "reviews": 49,
          "seller_id": "F466214D866B4B7096774435F1FAF3CB",
          "catalogSellerId": "101645201",
          "seller_name": "HYSapientia",
          "availability_status": "In stock",
          "current_price": "$149.99",
          "before_price": "$169.99",
          "price_range_string": "$149.99 - $259.99",
          "sponsored": false
        }
      ]
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "Walmart Search",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
