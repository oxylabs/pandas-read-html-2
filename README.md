# How to Read HTML Tables With Pandas

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

<a href="https://github.com/topics/pandas"><img src="https://img.shields.io/static/v1?label=&amp;message=pandas&amp;color=brightgreen" style="max-width: 100%;"></a> <a href="https://github.com/topics/web-scraping"><img src="https://img.shields.io/static/v1?label=&amp;message=Web%20Scraping&amp;color=important" style="max-width: 100%;"></a>

- [What is pandas read_html?](#what-is-pandas-read_html)
- [​Install Pandas](#install-pandas)
- [Web scraping with Pandas](#web-scraping-with-pandas)
  - [Importing Pandas​](#importing-pandas)
  - [Reading Tables from Webpage](#reading-tables-from-webpage)
  - [Preview Results](#preview-results)
  - [Parsing Dates](#parsing-dates)
  - [Locating Specific Table​s](#locating-specific-tables)
  - [Scraping a Specific Column](#scraping-a-specific-column)
  - [Skipping a Row](#skipping-a-row)
- [Saving Data to CSV](#saving-data-to-csv)

- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

Pandas library is made for handling data with columns and rows. Often, you would need to scrape HTML tables from web pages.

This guide demonstrates how to read HTML tables with pandas with a few simple steps.

## What is pandas read_html?

`pandas.read_html()` is a one-call table scraper. Give it a URL, a file path or a string of HTML and it returns a list of DataFrames — one per `<table>` element it finds — with the header row and the column types already worked out.

It is the shortest path from a page of tabular data to something you can filter, join and export. There is no selector to write and no parsing loop: `match` narrows the search to tables containing a given string, `flavor` chooses the parser underneath (`lxml`, `html5lib` or `bs4`), and `skiprows` and `droplevel` clean up the awkward headers that real pages produce.

The limits are worth knowing before you start. `read_html` only sees `<table>` markup in the HTML it was given, so a grid drawn with `<div>`s or filled in by JavaScript yields nothing. For those pages, fetch the rendered HTML first — [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877) returns it as a string that goes straight into `read_html`.

## ​Install Pandas

To install pandas, we recommend that you use Anaconda. Alternatively, you can install pandas without Anaconda using PIP. You can also install Jupyter Notebook with PIP as follows:

```shell
pip install pandas
pip install notebook
```

## Web scraping with Pandas

### Importing Pandas​

```python
import pandas as pd
```

​

### Reading Tables from Webpage

Use the `read_html` function to parse tables from a webpage. This function returns a `list` of `DataFrames`

```python
url = 'https://en.wikipedia.org/wiki/List_of_wealthiest_Americans_by_net_worth'
dfs = pd.read_html(url)
df = dfs[0]
```

You can use a different parser, such as BeautifulSopup by setting `flavor='bs4'` 

```python
dfs = pd.read_html(url, flavor='bs4')
```

### Preview Results

```python
df.head()
```

![Dataframe](images/df_preview.png)

### Parsing Dates

In this example, the date contains other info that needs to be cleaned up:

```python
df['Date of birth(age)'] = df['Date of birth(age)'].str.replace(r'\(.*\)', '', regex=True)
```

Next, convert this `obj`  datatype to a `datetime64` datatype as follows:

```python
df['Date of birth(age)'] = pd.to_datetime(df['Date of birth(age)'])
```

### Locating Specific Table​s

You can use the `match` parameter to find only the tables that contain the desired text. 

```python
url = 'https://en.wikipedia.org/wiki/The_World%27s_Billionaires'
dfs = pd.read_html(url, flavor='bs4', match='Source\(s\) of wealth')
```

### Scraping a Specific Column

`read_html` will return the entire table in a data frame. To get a specific column, use pandas filtering as follows:

```python
df[['Name']]
```

![scraping one column](images/one_column.png)

### Skipping a Row

See the following example:

```python
url = 'https://en.wikipedia.org/wiki/Billionaire'
dfs = pd.read_html(url, flavor='bs4',match='known billionaires')
```

![skipping rows](images/skip_rows.png)

Usually, if you want to skip rows, you can use the `skiprows` parameter:

```python
dfs = pd.read_html(url, skiprows=1)
```

In this case, we will have to remove one header row as follows:

```python
df.droplevel(0,axis=1)
```

## Saving Data to CSV

Use the `to_csv` method of the data frame object:

```python
df.to_csv('file_name.csv',index=False)
```

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Reading every table on a page | `pd.read_html(url)` and picking a DataFrame out of the returned list |
| Choosing a parser | `flavor='bs4'` when the default parser trips on the markup |
| Finding one table among many | `match='Source(s) of wealth'` to select by its text |
| Cleaning a column | A regular expression on the raw strings, then `pd.to_datetime` |
| Selecting columns and rows | `df[['Name']]` and `skiprows` for pages with stacked headers |
| Exporting the result | `df.to_csv('file_name.csv', index=False)` |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does `read_html` return an empty list?

Because there is no `<table>` element in the HTML it was given. Either the page draws its grid with other elements, or the table is inserted by JavaScript after the first response. Print the HTML you fetched and look for `<table>` before debugging anything else.

### What does the `flavor` argument change?

Which parser reads the markup: `lxml` is fastest, `html5lib` is the most forgiving with broken HTML, and `bs4` sits between them. If a table comes back malformed, trying a different flavor is usually the quickest fix.

### How do I pick one specific table?

Pass `match` with a string or regular expression that appears in that table and nothing else. It is more stable than indexing by position, which changes whenever the page gains a table.

### Do I need an extra library installed?

Yes — `read_html` needs at least one HTML parser available. `pip install lxml` covers the default; `html5lib` and `beautifulsoup4` back the other two flavors.

### Can I read tables from a page that needs a proxy or rendering?

Fetch the page yourself and hand the HTML string to `read_html`. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877) cover the first case and [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877) the second, returning fully rendered HTML.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877)
- [Reading HTML tables with pandas](https://oxylabs.io/blog/pandas-read-html-tables?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877) — the full write-up
- [pandas-read-html-tables](https://github.com/oxylabs/pandas-read-html-tables) — the first volume of this tutorial
- [beautiful-soup-parsing-tutorial](https://github.com/oxylabs/beautiful-soup-parsing-tutorial) — parsing pages that have no `<table>` to read
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-2&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
