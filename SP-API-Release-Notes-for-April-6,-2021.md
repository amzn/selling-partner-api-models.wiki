### Tokens API
**Version: 2020-03-01**
**new API**

We released the [Tokens API](https://github.com/amzn/selling-partner-api-models/blob/main/models/tokens-api-model/tokens_2021-03-01.json) and all the details are available via our [GitHub Announcement](https://github.com/amzn/selling-partner-api-docs/issues/563).

Developers whose SP-API applications use Direct-to-Consumer Fulfillment, Tax, Shipping, or Reports use cases must use the new Tokens API for select operations and report types.

### Catalog Items API
**Version: 2020-112-01**
**new version**

A new version of the [Catalog Items API](https://github.com/amzn/selling-partner-api-models/blob/main/models/catalog-items-api-model/catalogItems_2020-12-01.json) is now available. This version features the `GET /items/{asin}` operation and allows brand owners to fetch ASIN details including brand owned content on the product detail page (such as product title, product images, features and benefits bullet points), sales rank information, and vendor specific information like replenishment category.

To learn more, see the Catalog Items API [Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/catalog-items-api/catalogItems_2020-12-01.md) and [ Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/catalog-items-api-use-case-guide/catalog-items-use-case-guide_2020-12-01.md). 


### Reports API
**Version: 2020-09-04**
**minor update**

#### B2B Product Opportunities Reports
Using demand signals like purchasing trends, new product requests and requests for quantity discounts from our growing Amazon Business customer base coupled with selling partners’ history Business-to-Business (B2B) Product Opportunities Reports create product selection recommendations.
 
We've added two new reportTypes: GET_B2B_PRODUCT_OPPORTUNITIES_RECOMMENDED_FOR_YOU and GET_B2B_PRODUCT_OPPORTUNITIES_NOT_YET_ON_AMAZON to the [Reports API](https://github.com/amzn/selling-partner-api-models/blob/main/models/reports-api-model/reports_2020-09-04.json) for the US, UK, Germany, France, Spain, Italy, Japan, and India marketplaces.

**GET_B2B_PRODUCT_OPPORTUNITIES_RECOMMENDED_FOR_YOU**

Using a combination of Amazon Business customer demand signals and the selling partner's current product listings, we recommend products that might be a good opportunity for their business on Amazon. Each report offers 1,000 recommendations. 

The report is refreshed weekly, and includes the following fields:
- **asin**: The Amazon Standard Identification Number of the item
- **itemName**: The title of the product.
- **brand**: The brand name of the product.
- **lowestPriceInTheLastWeek**: The lowest priced offer on the product in the last week. Excludes shipping price.
- **offerCount**: The total number of active offers on each product (including Amazon Retail).
- **hasAmazonOffer**: A value of ‘true’ means that an active Amazon offer exists on the product. A ‘false’ means there are no active Amazon offers for the product.
- **hasFBAOffer**: A value of ‘true’ means at least one Fulfillment by Amazon (FBA) offer exists on the product. A ‘false’ means there are no Fulfillment by Amazon (FBA) offers for the product.
- **pageViews**: A general measure of how many times the product has been viewed in the past 30 days displayed as ‘High’, ‘Medium’, or ‘Low’. A ‘High’ means that the product is in the top 40% of the product’s Category. A ‘Medium’ means the product is in the next 40%. A ‘Low’ means that the product is in the bottom 20% of its Category.
- **b2bSalesRank**: The sales rank of the product, at the Category level, based only on Amazon Business customer purchases.
- **reviewCount**: The total number of customer reviews on each product.

For details, see the [Report type String Array Values](https://github.com/amzn/selling-partner-api-docs/blob/main/references/reports-api/reportType_string_array_values.md).

**GET_B2B_PRODUCT_OPPORTUNITIES_NOT_YET_ON_AMAZON**

Using a combination of Amazon Business customer demand signals including search data, requests for quotes, and customer submitted product lists we’ve compiled a list of products that are in demand, but are not yet on Amazon. Each report offers 1,000 recommendations. 

The report is refreshed weekly, and includes the following fields:
- **itemName**: The title of each product.
- **brand**: The brand name of the product.
- **category**: The primary product category.
- **initialB2bBuyerIndustry**: The industry of the first customer who requested the product.
- **partNumber**: The Manufacturer Part Number(MPN) of the product.
- **ean**: The European Article Number(EAN) of the product.
- **upc**: The Universal Product Code(UPC) of the product.
- **modelNumber**: The Model Number of the product.
- **isbn**: The International Standard Book Number, or ISBN, of each product.
- **initialB2bBuyerRequestedDate**: The date we learned this product may not be on Amazon as the result of a customer request.

For details, see the [Report type String Array Values](https://github.com/amzn/selling-partner-api-docs/blob/main/references/reports-api/reportType_string_array_values.md).

#### Account Health Seller Performance Report

We've added a new reportType: GET_V2_SELLER_PERFORMANCE_REPORT to the [Reports API](https://github.com/amzn/selling-partner-api-models/blob/main/models/reports-api-model/reports_2020-09-04.json) for all marketplaces.

The previous Seller Performance Report (_GET_V1_SELLER_PERFORMANCE_REPORT_ available via Amazon MWS) only displayed Product Authenticity, Product Safety, and Product Condition. 

The new reportType in SP-API provides details about all the current performance metrics and policies on the Seller Central Account Health page. 

For details, see the [Report type String Array Values](https://github.com/amzn/selling-partner-api-docs/blob/main/references/reports-api/reportType_string_array_values.md).

