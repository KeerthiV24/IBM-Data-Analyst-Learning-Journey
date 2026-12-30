# Day 32 – Python Project for Data Science | Course Completion

**Programme:** IBM Data Analyst Professional Certificate  
**Course:** Course 05 – Python Project for Data Science  
**Module 01:** Data Collection and Web Scraping  
**Module 02:** Stock Data Analysis and Visualization  
**Assessment Score:** 90%  
**Status:** Completed ✅

## 1. Course Overview

Completed Course 05 of the IBM Data Analyst Professional Certificate through a hands-on project involving real-world financial data.

Worked with Tesla and GameStop datasets to extract stock information, collect revenue data through web scraping, clean datasets, and visualize stock price and revenue trends.

## 2. Libraries and Tools Used

| Library / Tool | Purpose |
|---|---|
| Python | Data extraction and analysis |
| Pandas | Data manipulation and analysis |
| yfinance | Downloading historical stock data |
| Requests | Retrieving webpage content |
| BeautifulSoup | Parsing HTML and extracting data |
| Matplotlib | Creating data visualizations |

## 3. Stock Data Extraction Using yfinance

**Definition:** Stock data extraction is the process of collecting financial information such as opening price, closing price, highest price, lowest price, and trading volume.

Used the `yfinance` library to retrieve historical stock information.

**Tesla stock data:**

```python
import yfinance as yf

tesla = yf.Ticker("TSLA")
tesla_data = tesla.history(period="max")

tesla_data = tesla_data.reset_index()
tesla_data.head()
```

**GameStop stock data:**

```python
gme = yf.Ticker("GME")
gme_data = gme.history(period="max")

gme_data = gme_data.reset_index()
gme_data.head()
```

### Important Stock Data Columns

- **Open:** Stock price at the beginning of the trading period.
- **High:** Highest stock price during the period.
- **Low:** Lowest stock price during the period.
- **Close:** Stock price at the end of the trading period.
- **Volume:** Number of shares traded.
- **Dividends:** Dividend payments.
- **Stock Splits:** Information about stock splits.

## 4. Web Scraping – Revenue Data Extraction

**Definition:** Web scraping is the automated process of extracting information from websites using programming.

Used the Requests library to download webpage content and BeautifulSoup to parse HTML.

```python
import requests
from bs4 import BeautifulSoup

url = "https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm"

html_data = requests.get(url).text

soup = BeautifulSoup(html_data, "html.parser")
```

### Important HTML Elements

| HTML Tag | Purpose |
|---|---|
| `<table>` | Defines an HTML table |
| `<tbody>` | Contains the table body |
| `<tr>` | Defines a table row |
| `<td>` | Defines a table data cell |
| `<th>` | Defines a table header |

### Extracting Revenue Data

```python
tesla_revenue = pd.DataFrame(columns=["Date", "Revenue"])

for row in soup.find_all("tbody")[1].find_all("tr"):
    col = row.find_all("td")
    date = col[0].text
    revenue = col[1].text
```

Used the same extraction approach to collect GameStop revenue data from the provided IBM webpage.

## 5. Data Cleaning Using Pandas

**Definition:** Data cleaning is the process of identifying and correcting missing, incorrect, or inconsistent data.

Performed the following cleaning operations:

**Remove dollar symbols and commas:**

```python
tesla_revenue["Revenue"] = tesla_revenue["Revenue"].str.replace(
    r",|\$", "", regex=True
)
```

**Remove missing values:**

```python
tesla_revenue = tesla_revenue.dropna()
```

**Remove empty strings:**

```python
tesla_revenue = tesla_revenue[
    tesla_revenue["Revenue"] != ""
]
```

**Display the last five rows:**

```python
tesla_revenue.tail()
```

Applied similar cleaning operations to the GameStop revenue dataset.

### Important Functions

| Function | Purpose |
|---|---|
| `dropna()` | Removes rows containing missing values |
| `str.replace()` | Replaces characters or text patterns |
| `reset_index()` | Resets the DataFrame index |
| `head()` | Displays the first five rows |
| `tail()` | Displays the last five rows |
| `find_all()` | Finds matching HTML elements |
| `pd.concat()` | Combines DataFrames |

## 6. Data Visualization

**Definition:** Data visualization is the graphical representation of data using charts and graphs to identify patterns, trends, and relationships.

Used the predefined IBM `make_graph()` function to visualize stock prices and revenue.

**Tesla visualization:**

```python
make_graph(
    tesla_data,
    tesla_revenue,
    "Tesla Stock Price and Revenue"
)
```

**GameStop visualization:**

```python
make_graph(
    gme_data,
    gme_revenue,
    "GameStop"
)
```

The visualizations helped compare historical stock prices and revenue trends.

## 7. Practical Project Workflow

1. Import Python libraries.
2. Extract Tesla and GameStop historical stock data using yfinance.
3. Download webpage content using Requests.
4. Parse HTML using BeautifulSoup.
5. Extract revenue information into Pandas DataFrames.
6. Clean revenue data by removing unwanted characters and missing values.
7. Visualize stock prices and revenue using the IBM graphing function.
8. Review the graphs to understand historical trends.

## 8. Important Concepts Learned

- Stock data extraction
- Historical financial data
- Web scraping and HTML parsing
- HTTP GET requests
- Pandas DataFrames
- Data cleaning and preprocessing
- Missing values and empty strings
- Data visualization
- Stock price and revenue analysis

## 9. Key Learning Outcomes

By completing this course, I gained practical experience in:

- Collecting financial data using Python.
- Extracting historical stock information using yfinance.
- Retrieving webpage content using Requests.
- Extracting HTML table data using BeautifulSoup.
- Cleaning and manipulating datasets using Pandas.
- Visualizing stock price and revenue trends.
- Applying Python skills to a real-world data analysis project.

## 10. Course Completion

Successfully completed Course 05 – Python Project for Data Science, including both modules and the practical stock analysis project.

**Course Assessment Score:** 90%  
**Day 32 Status:** Completed ✅  
**Course 05 Status:** Completed 🎉

## Project Assessment Score

Successfully completed Course 05 with a 90% assessment score.

<img width="1200" height="800" alt="Screenshot (275)" src="https://github.com/user-attachments/assets/4b232b72-9fcb-483d-be8d-1e97ad7bdad8" />

---

**Next Step:** Continue with Course 06 of the IBM Data Analyst Professional Certificate.
