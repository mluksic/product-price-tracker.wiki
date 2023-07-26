## Introduction

The Amazon Product Price Scraper App is a mobile application designed to periodically scrape specific product prices from Amazon's website and provide real-time price information to its users. The app utilizes a web scraper to extract product prices and stores the data in a backend database. Users can then access this price data through an API when requesting prices for particular products.

## Requirements and Objectives

The primary goal of the app is to provide users with up-to-date price information for specific products available on Amazon and other e-comm sites. Key objectives include:

- Periodically scraping product prices from Amazon to ensure the data is up-to-date.
- Storing scraped price data in a secure and scalable backend database.
- Designing an API to handle user requests and deliver accurate price information.
- Creating an intuitive and user-friendly client app interface to access the API.

## Architecture Overview

The app will consist of the following components:

### 3.1. Web Scraper
- Extracting product prices from the website periodically.
- Utilising web scraping techniques to navigate product pages and extract price data.
- Storing the scraped data in the backend database.

Technologies: [Go](https://go.dev/), [Colly](https://github.com/gocolly/colly)

### 3.2. Backend Database
- Stores the scraped product price data.
- Provides data persistence and enables historical price tracking.

Technologies: [PostgreSQL](https://www.postgresql.org/)

### 3.3. API Server
- Receives user requests for specific product prices.
- Retrieves the corresponding price data from the backend database.
- Returns the price information to the user in a structured format (e.g., JSON).

Technologies: [net/http](https://pkg.go.dev/net/http), [go-chi?](https://github.com/go-chi/chi/), [fiber?](https://github.com/gofiber/fiber)

### 3.4. Client App
- Provides a user interface for users to interact with the app.
- Allows users to request price information for specific products.
- Displays real-time prices to users.

Technologies: [text/template](https://pkg.go.dev/text/template)

## Data Flow

1. The web scraper periodically navigates to specific product pages on various stores eg. Amazon and extracts price data.
2. The scraped price data is stored in the backend database, associating each entry with a unique product identifier.
3. Users open the client app and make requests for specific product prices through the API.
4. The API server receives the user request, queries the backend database for the corresponding price data, and retrieves the relevant information.
5. The API server returns the price data to the user-facing app, which displays the real-time prices to the users.

## Future Improvements

To improve the app and expand its capabilities, the following enhancements can be considered:

- Price tracking and historical data visualization for products over time.
- Price change notifications for users when the price of a product drops below a specified threshold.
- Integration with other e-commerce platforms beyond Amazon.