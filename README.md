[Adobe Stock Search Scraper](https://apify.com/easyapi/adobe-stock-search-scraper?fpr=data)

Extract comprehensive data from Adobe Stock's vast library of digital assets including photos, illustrations, vectors, videos, and 3D models.

## 🎯 Use Cases

- Monitor pricing and licensing trends on Adobe Stock
- Track popular content creators and their portfolios
- Research visual content trends in specific categories
- Build image databases with detailed metadata
- Analyze market demand for different content types

## ✨ Features

- 🔍 Scrape from multiple search URLs simultaneously
- 📊 Get detailed asset metadata (dimensions, format, ID)
- 👤 Extract creator information
- 💰 Capture licensing and pricing details
- 🏷️ Include category and classification data
- ⚡ Fast and efficient pagination handling
- 🛡️ Built-in proxy rotation support

## 🔢 Output

The actor provides detailed information for each asset including:

- Asset ID and unique identifiers
- Title and description
- Content type and format
- Original dimensions
- Preview/thumbnail URLs
- Author details
- Licensing options and pricing
- Category information
- Technical metadata
- Creation and scraping timestamps

## 💡 Tips

- Use specific search filters in URLs for targeted results
- Adjust `maxItems` based on your needs
- Enable proxy for better reliability
- Search results are sorted by relevance by default

### Input Example

A full explanation of an input example in JSON.

```
{
    "searchUrls": [
        "https://stock.adobe.com/nl/search?filters%5Bcontent_type%3Aphoto%5D=1&filters%5Bcontent_type%3Aillustration%5D=1&filters%5Bcontent_type%3Azip_vector%5D=1&filters%5Bcontent_type%3Avideo%5D=1&filters%5Bcontent_type%3Atemplate%5D=1&filters%5Bcontent_type%3A3d%5D=1&filters%5Bcontent_type%3Aaudio%5D=0&filters%5Binclude_stock_enterprise%5D=0&filters%5Bis_editorial%5D=0&filters%5Bfree_collection%5D=0&filters%5Bcontent_type%3Aimage%5D=1&k=sea&order=relevance&limit=100&search_page=1&search_type=usertyped&acp=&aco=sea&get_facets=0"
    ],
    "maxItems": 150
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "searchUrl": "https://stock.adobe.com/nl/search?filters%5Bcontent_type%3Aphoto%5D=1&filters%5Bcontent_type%3Aillustration%5D=1&filters%5Bcontent_type%3Azip_vector%5D=1&filters%5Bcontent_type%3Avideo%5D=1&filters%5Bcontent_type%3Atemplate%5D=1&filters%5Bcontent_type%3A3d%5D=1&filters%5Bcontent_type%3Aaudio%5D=0&filters%5Binclude_stock_enterprise%5D=0&filters%5Bis_editorial%5D=0&filters%5Bfree_collection%5D=0&filters%5Bcontent_type%3Aimage%5D=1&k=sea&order=relevance&limit=100&search_page=1&search_type=usertyped&acp=&aco=sea&get_facets=0",
        "scrapedAt": "2025-01-25T03:38:16.106Z",
        "item": {
            "id32": "yw6zacmnk93H1MbKgov6ZFrwdgMlLdj9",
            "content_id": 40392942,
            "title": "Rain over the stormy sea",
            "content_type_id": 1,
            "content_type": "image/jpeg",
            "content_thumb_large_url": "https://as2.ftcdn.net/v2/jpg/00/40/39/29/500_F_40392942_yw6zacmnk93H1MbKgov6ZFrwdgMlLdj9.jpg",
            "content_thumb_extra_large_url": "https://as2.ftcdn.net/v2/jpg/00/40/39/29/1000_F_40392942_yw6zacmnk93H1MbKgov6ZFrwdgMlLdj9.jpg",
            "content_original_height": 3731,
            "content_original_width": 4177,
            "format": "jpeg",
            "comp_file_path": "https://stock.adobe.com/nl/Download/Watermarked/40392942",
            "author": "Elena Schweitzer",
            "creator_id": 234787,
            "content_url": "https://stock.adobe.com/nl/images/rain-over-the-stormy-sea/40392942",
            "content_path": "/nl/images/rain-over-the-stormy-sea/40392942",
            "is_purchasable": true,
            "is_template": false,
            "is_chin_below": false,
            "is_video": false,
            "is_3D": false,
            "is_image": true,
            "is_vector": false,
            "is_audio": false,
            "is_illustrative": false,
            "is_similar_id": false,
            "is_similarity_search_allowed": true,
            "is_offensive": false,
            "possible_licenses": [
                1,
                2
            ],
            "asset_type": "Image",
            "category": {
                "id": 612,
                "name": "Wildernis"
            },
            "premium_level": {
                "1": "image|standard|core|full|PT1",
                "2": "image|extended|core|full|PT5"
            },
            "premium_level_id": 0,
            "is_lazy_loaded": true,
            "can_license_with_cct_pro": true,
            "file_extension": "jpeg",
            "microdata_itemtype": "https://schema.org/ImageObject",
            "is_transparent": false,
            "is_gentech": false,
            "offensive_level": -10,
            "is_panoramic": false,
            "thumbnail_url": "https://t4.ftcdn.net/jpg/00/40/39/29/360_F_40392942_yw6zacmnk93H1MbKgov6ZFrwdgMlLdj9.jpg",
            "thumbnail_width": 403,
            "thumbnail_height": 360,
            "getSubtypeLabel": null,
            "is_licensed": false,
            "media_type_label": "Foto",
            "video_small_preview_url": null,
            "order_key": 57,
            "category_hierarchy": "",
            "is_free": false,
            "is_firefly_generated": false,
            "avatar": null,
            "artist_page_url": "/nl/contributor/234787/elena-schweitzer?load_type=author",
            "content_supported_by_ccxqa": false,
            "is_premium": false,
            "thumbnail_url_webp": "https://t4.ftcdn.net/jpg/00/40/39/29/360_F_40392942_yw6zacmnk93H1MbKgov6ZFrwdgMlLdj9.webp",
            "extended_license_price": "€ 63,99",
            "default_license_id": 1,
            "license_details": {
                "1": {
                    "product_key": "/Applications/StockPT1",
                    "license_price": "",
                    "facing_price": "",
                    "user_facing_detail_panel_license_tab_label": "Standaardafbeelding",
                    "user_facing_license_type_label": "Standaard",
                    "license_type_label": "Standaardlicentie"
                },
                "2": {
                    "product_key": "/Applications/StockPT5",
                    "license_price": "€ 63,99",
                    "facing_price": "",
                    "user_facing_detail_panel_license_tab_label": "Standaardafbeelding",
                    "user_facing_license_type_label": "Uitgebreid",
                    "license_type_label": "Uitgebreide licentie"
                }
            },
            "is_allowed_and_purchasable": false,
            "is_quotable": false,
            "is_not_allowed_by_org_admin": false,
            "is_standard": true,
            "is_eligible_for_buy_choice": false,
            "is_extended_plan_eligible": true
        }
    },
    ...
]
```