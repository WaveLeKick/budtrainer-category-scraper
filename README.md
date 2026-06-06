[Budtrainer Category Scraper](https://apify.com/getdataforme/budtrainer-category-scraper?fpr=data)

## Introduction

The Budtrainer Category Scraper is a powerful Apify Actor designed to extract product data from budtrainer.com, a leading resource for cannabis education and product information. It enables users to search for specific categories or products and retrieve detailed listings efficiently, making it ideal for data-driven insights in the cannabis industry. With robust scraping capabilities, this Actor delivers high-quality, structured data to support research, monitoring, and automation needs.

## Features

- **Targeted Scraping**: Precisely queries budtrainer.com based on user-defined search terms to fetch relevant product categories and details.
- **Customizable Limits**: Allows setting maximum items to scrape, ensuring control over data volume and processing time.
- **High Reliability**: Built with error-handling mechanisms to manage site changes and network issues, minimizing failed runs.
- **Structured Output**: Produces clean, JSON-formatted data for easy integration with analytics tools, databases, or spreadsheets.
- **Fast Performance**: Optimized for speed, handling large queries efficiently without overwhelming the target site.
- **No Coding Required**: User-friendly interface in the Apify Store, perfect for non-technical users.
- **Scalable**: Supports batch processing and can be integrated into automated workflows for continuous data collection.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| searchQuery | string | Yes | The search term to query on budtrainer.com, such as a product category or keyword. | "cbd oil" |
| maxItems | integer | Yes | The maximum number of products to scrape from the search results. | 50 |

## Example Usage

To run the Actor, provide the following input JSON:

```
{
  "searchQuery": "cbd oil",
  "maxItems": 50
}
```

Example output JSON (structured data from scraped products):

```
[
  {
    "productName": "Premium CBD Oil 500mg",
    "category": "CBD Products",
    "price": "$29.99",
    "description": "High-quality CBD oil extracted from hemp.",
    "url": "https://budtrainer.com/products/premium-cbd-oil",
    "imageUrl": "https://budtrainer.com/images/cbd-oil.jpg",
    "rating": 4.5,
    "reviewsCount": 120
  },
  {
    "productName": "Full Spectrum CBD Tincture",
    "category": "CBD Products",
    "price": "$39.99",
    "description": "Full-spectrum tincture for wellness.",
    "url": "https://budtrainer.com/products/full-spectrum-tincture",
    "imageUrl": "https://budtrainer.com/images/tincture.jpg",
    "rating": 4.7,
    "reviewsCount": 85
  }
]
```

## Use Cases

- **Market Research**: Analyze trends in cannabis products by scraping category data for competitive analysis.
- **Price Monitoring**: Track pricing changes across products to inform pricing strategies.
- **Content Aggregation**: Collect product details for blogs, e-commerce sites, or educational content.
- **Competitive Intelligence**: Gather insights on competitors' offerings in the cannabis space.
- **Academic Research**: Support studies on cannabis products by accessing structured data.
- **Business Automation**: Integrate into workflows for automated reporting or inventory management.

## Installation and Usage

1. Search for "Budtrainer Category Scraper" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs data in JSON format as an array of objects, each representing a scraped product. Key fields include:

- `productName`: The name of the product.
- `category`: The category it belongs to.
- `price`: Current price as a string.
- `description`: Brief product description.
- `url`: Direct link to the product page.
- `imageUrl`: URL of the product image.
- `rating`: Average user rating (numeric).
- `reviewsCount`: Number of reviews.

This structure ensures easy parsing and use in downstream applications.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---