# Day 31 – Data Collection, Web Scraping and Stock Data

**Programme:** IBM Data Analyst Professional Certificate  
**Course:** Python Project for Data Science  
**Module:** Module 01 – Data Collection and Web Scraping  
**Status:** Completed ✅

## Overview

Started Course 05 of the IBM Data Analyst Professional Certificate. This module focused on collecting data from websites, extracting tabular information, understanding stock market data and retrieving historical stock prices using Python libraries.

## Topics Covered

### 1. Introduction to Web Scraping
- Understood web scraping, also known as web harvesting or web data extraction.
- Learned how web scraping converts unstructured website content into structured data.
- Explored its applications in data collection, research, real-time applications and machine learning.

### 2. Python Libraries for Web Scraping

**BeautifulSoup**
- Used to parse HTML and XML documents.
- Creates a navigable parse tree.
- Helps extract specific information from web pages.

```python
from bs4 import BeautifulSoup
import requests

url = "https://www.example.com"
page = requests.get(url)
soup = BeautifulSoup(page.content, "html.parser")
```

**Scrapy**
- An open-source Python framework for web crawling and data extraction.
- Uses spiders to crawl websites and collect information.

**Selenium**
- Used to automate web browsers.
- Helps interact with websites through programmatic browser control.

### 3. Extracting Web Tables Using Pandas

Learned how to use `pandas.read_html()` to extract HTML tables directly from web pages.

```python
import pandas as pd

url = "https://en.wikipedia.org/wiki/List_of_largest_banks"
tables = pd.read_html(url)

df = tables[0]
print(df)
```

Key learnings:
- Extracting tables from web pages.
- Understanding that `read_html()` returns a list of DataFrames.
- Selecting the required table using its index.
- Identifying limitations such as unwanted hyperlinks and additional data that may require cleaning.

### 4. Introduction to Stock Shares
- Understood that a stock share represents partial ownership in a company.
- Learned the difference between stocks and individual shares.
- Explored how stock prices change based on market conditions and expectations.
- Understood how stock tickers display price information.

### 5. Retrieving Stock Data Using yfinance

Learned about the `yfinance` Python library and how it retrieves historical market data from Yahoo Finance.

```python
import yfinance as yf

msft = yf.Ticker("MSFT")
msft_data = msft.history(period="max")

msft_data.head()
```

Key learnings:
- Importing the `yfinance` library.
- Creating a stock Ticker object.
- Retrieving historical stock price data.
- Viewing downloaded data using Pandas DataFrames.
- Understanding different historical data periods such as `1d`, `1mo`, `1y`, `5y` and `max`.

## Tools and Libraries Learned

- Python
- BeautifulSoup
- Requests
- Scrapy
- Selenium
- Pandas
- yfinance
- Yahoo Finance

## Key Takeaways

- Understood the importance of data collection in data science.
- Learned different approaches to web scraping using Python.
- Explored HTML table extraction using Pandas.
- Gained an understanding of stock market data.
- Learned how to retrieve historical stock data using the yfinance library.

## Learning Outcome

Completed Module 01 of Python Project for Data Science and gained knowledge of web scraping, data extraction, HTML table processing and stock data retrieval using Python.

**Day 31 Status:** Completed ✅  
**Course 05 Status:** In Progress 🔄
