## Functional requirements

API will provide the following:
- Return all tracked products
- Return historic prices for specific product. Default: 4 weeks
- Ability to track new product
- An endpoint for starting the scraping process for tracked products
- Return data to the client in structured format (JSON)


## Endpoints

### GET /products

Fetch all tracked products.

### GET /products/{id}

Fetch prices for specific product.

### PUT /products/{id}

Disable/Enable scraping for product.

Request payload:
```json
{
	"is_tracked": false
}
```


### POST /products

Track prices for the new product.

### POST /scrape

Start the scrapping process for all products saved in the DB.


### Database entities

#### product

Stores tracked products

| Name       | Type        | Description                                 | Example               |
| ---------- | ----------- | ------------------------------------------- | --------------------- |
| ID         | bigint (PK) | Auto incremented PK                         | 1 |
| name       | varchar     | Name of the product (search term)                         | samsung viewfinity s9 |
| created_at | timestamp   | When the product was created                | 2023-01-01 22:00:00   |
| is_tracked | bool        | Defines if product should be tracked or not | true                  |


#### product_price

Stores product prices for each scraping session

| Name       | Type          | Description                        | Example                       |
| ---------- | ------------- | ---------------------------------- | ----------------------------- |
| ID         | bigint (PK)   | Auto incremented PK                | 1                             |
| name       | varchar (255) | Name of the product (variant)      | samsung viewfinity s9 (black) | 
| product_id | FK            | Relation to the product            | 1                             |
| price      | int           | Product price at a time (in cents) | 11000                         |
| fetched_at | timestamp     | When the scraping happened         | 2023-01-01 22:30:00           |

