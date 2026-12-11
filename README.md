# Web Scraping With Selenium

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

## Table of Contents

  - [Setting up Selenium](#setting-up-selenium)
    - [Selenium Package](#selenium-package)
    - [Selenium Drivers](#selenium-drivers)
  - [Getting Started with Selenium](#getting-started-with-selenium)
  - [Data Extraction with Selenium - Locating Elements](#data-extraction-with-selenium---locating-elements)
    - [XPath](#xpath)
    - [WebElement](#webelement)
  - [Waiting for Elements to Appear](#waiting-for-elements-to-appear)
    - [Implicit Waits](#implicit-waits)
    - [Explicit Waits](#explicit-waits)
  - [Selenium vs Puppeteer](#selenium-vs-puppeteer)
  - [Selenium vs Scraping Tools](#selenium-vs-scraping-tools)
  - [What is Selenium used for in web scraping?](#what-is-selenium-used-for-in-web-scraping)
  - [Practical use cases](#practical-use-cases)
  - [Why choose Oxylabs?](#why-choose-oxylabs)
  - [FAQ](#faq)
  - [Learn more](#learn-more)
  - [Contacts](#contacts)

Web scraping involves two broad categories of web pages—pages that need rendering and pages that do not need rendering. Web scraping the pages that need rendering is often called web scraping dynamic web pages. This is where Selenium shines.

[Selenium](https://www.selenium.dev/) is one of the oldest and perhaps the most widely known tool. Selenium development began as early as 2004. This began as a tool for functional testing and the potential of web scraping was soon realized.

The biggest reason for Selenium’s is that it supports writing scripts in multiple programming languages, including Python. It means that you can write Python code to mimic human behavior. The Python script will open the browser, visits web pages, enter text, click buttons, and copy text. This can be combined with other features in Python to save data in simple CSV or complex databases.

In this guide on how to web scrape with Selenium, we will be using Python 3. The code should work with any version of Python above 3.6.

## What is Selenium used for in web scraping?

Selenium drives a real browser. It was built to test web applications, which is exactly why it suits
scraping pages a plain HTTP request cannot reach: the browser executes the page's JavaScript, so
what you parse is what a visitor would see.

The cost is weight. A browser per worker is orders of magnitude more memory and time than a `GET`,
and you now maintain a driver and a browser version alongside your code. This guide covers the setup,
locating elements, waiting for them to appear — the part most scrapers get wrong — and where Selenium
stops being the right tool.

## Setting up Selenium

Setting up Selenium involves setting up two components—the selenium package for Python and the driver for the browser that you want to use.

### Selenium Package

Firstly, to download the Selenium package, execute the pip command in your terminal:

```shell Tab A
pip install selenium 
```

### Selenium Drivers

Depending on your Operating System and browser of choice, the source of downloads would differ. In this example, we are going to work with Chrome. Verify the version of Chrome installed by clicking the 3 dots on the top right of the Chrome, then point to About and select About Chrome.  Take a note of the version number. You will need to know your version to get the appropriate driver.

You can find the links to download the drivers for Firefox, Chrome, and Edge [here](https://pypi.org/project/selenium/#drivers).

Once you download the executable appropriate for your operating system, extract it and place it in a folder. The next step would be to take a note of the folder path. You can add this path to your PATH environment variable or optionally, this folder path can also be provided in the code.

## Getting Started with Selenium

To see Selenium in action, type in these lines in your favorite code editor and run it as a Python script. You can also run these statements from the Python console.

```python
from selenium.webdriver import Chrome
driver = Chrome(executable_path='C:/WebDrivers/chromedriver.exe')
driver.get("http://books.toscrape.com")
```

This will launch Chrome and load the web page.  There will be notice below the address bar:

```shell
Chrome is being controlled by automated test software.
```

To close this browser, simply run this line:

```python
driver.quit()
```

## Data Extraction with Selenium - Locating Elements

The first step of extracting the data is to locate the elements. Selenium offers a variety of find_element methods to help locate elements on a page:

- `find_element_by_id` - Finds element by the `id` attribute
- `find_element_by_name`  - Finds element by element `name` attribute
- `find_element_by_xpath` - Finds element by XPath (Recommended)
- `find_element_by_css_selector`  - Find element by using a CSS selector( Recommended)
- `find_element_by_link_text` - Find `<a>` elements by matching its text
- `find_element_by_partial_link_text`  - Find `<a>` elements by matching its text *partially*
- `find_element_by_tag_name` - Finds element by the tag name
- `find_element_by_class_name` - Finds element by the `class` attribute

All these method return one instance of `WebElement`.

As an example, let’s try and locate the H1 tag on oxylabs.io homepage with Selenium:

```python
<html>
    <head>
        ... something
    </head>
    <body>
        <h1 class="someclass" id="greatID"> Partner Up With Proxy Experts</h1>
    </body>
</html>

h1 = driver.find_element_by_name('h1')
h1 = driver.find_element_by_class_name('someclass')
h1 = driver.find_element_by_xpath('//h1')
h1 = driver.find_element_by_id('greatID')
```

![Web Scraping With Selenium: DIY or Buy?](https://oxylabs.io/blog/images/2020/07/oxylabs-selenium-1024x560.png)

You can also use the find_elements (plural form) to return a list of elements. E.g.:

```python
all_links = driver.find_elements_by_tag_name('a')
```

This way, you’ll get all anchors in the page.

However, these will be cases when you need to define more complex selectors. This can be done using CSS selectors or XPath Selectors.

### XPath

XPath is a syntax language that helps find a specific object in [DOM](https://www.w3schools.com/js/js_htmldom.asp). XPath syntax finds the elements from the root element either through an absolute path or by using a relative path. e.g.:

- **/** : Select child element. `/html/body/div/p[1]` will find the first `p` which is in a div tag, which in turn is a child of `body` element. This means that if a `<span><div><p>something</p></div></span>` will not be selected.
- **//**: Select all descendant element from the current element. `//p` will find all `p` elements, whether they are in a `div` or not.
- **[@attributename='value']**: It looks for a specific attribute with a specific value. This can also be used as `[@attributename]` to search for the presence of this attribute, irrespective of the value.
- XPath functions such as `contains()` can be used for a partial match

For example, on the web page <http://books.toscrape.com>, if we want to locate the link to the Humor on the navigation pane, this can be done using the `contains` function. Note that the `text()` contains white space. That's why `text()="Humor"` will not work. This will need to `contains` functions.

```python
# Page source 
# <a href="catalogue/category/books/humor_30/index.html">
#                               Humor
# </a>
driver.find_element_by_xpath(f'//a[contains(text(),"Humor")]')
```

### WebElement

`WebElement` in Selenium represents an HTML element. Here are the most commonly used actions:

- `element.text` (accessing text element)
- `element.click()` (clicking on the element)
- `element.get_attribute(‘class’)` (accessing attribute)
- `element.send_keys(‘mypassword’)` (sending text to an input)

## Waiting for Elements to Appear

When working with dynamic websites, some components take time to appear or become clickable. This means that there is a need of waiting in a controlled manner. Python's inbuilt `time.sleep()` is not a good option as the elements may take shorter or longer to appear.

### Implicit Waits

An implicit wait tells WebDriver to poll the DOM for a certain amount of time when trying to find an element if not immediately available.

```driver.implicitly_wait(10) # seconds```

This is usually good enough, but often more control is required.

### Explicit Waits

Using explicit wait, finer control can be achieved. This allows for locating various events such as the presence of elements, change of the url,  element to become clickable, and so on. Here is one example:

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

try:
books = WebDriverWait(driver, 10).until(
                EC.presence_of_all_elements_located((By.CSS_SELECTOR, '.product_pod'))
            )
finally:
    driver.quit()
```

This will allow the a wait up to 10 seconds for this to return a web element. If the element is not found even after 10 seconds, an exception will be thrown . To dig deeper into this topic, go ahead and check out the official [Selenium documentation](https://selenium-python.readthedocs.io/waits.html).

In the file books_selenium.py, you can see a complete example where selenium is used to get data from multiple categories of books. This file also has code to export the data to a CSV file. 

## Selenium vs Puppeteer

The biggest reason for Selenium’s popularity and complexity is that it supports writing tests in multiple programming languages. This includes C#, Groovy, Java, Perl, PHP, Python, Ruby, Scala, and even JavaScript. It supports multiple browsers, including Chrome, Firefox, Edge, Internet Explorer, Opera, and Safari.

However, for web scraping tasks, Selenium is perhaps more complex than it needs to be. Remember that Selenium’s real purpose is functional testing. For effective functional testing, it mimics what a human would do in a browser. Selenium thus needs three different components:

- A driver for each browser
- Installation of each browser
- The package/library depending on the programming language used

In the case of Puppeteer, though, the node package puppeteer includes Chromium. It means no browser or driver is needed. It makes it simpler. It also supports Chrome if that is what you need.

On the other hand, multiple browser support is missing. Firefox support is limited. Google announced [Puppeteer for Firefox](https://www.npmjs.com/package/puppeteer-firefox), but it was soon deprecated. As of writing this, [Firefox support is experimental](https://github.com/puppeteer/puppeteer#q-which-firefox-version-does-puppeteer-use). So, to sum up, if you need a lightweight and fast headless browser for web scraping, Puppeteer would be the best choice. You can check our [Puppeteer tutorial](https://oxylabs.io/blog/puppeteer-tutorial?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&groupid=877) for more information.

## Selenium vs Scraping Tools

Selenium is great if you want to learn web scraping. We recommend using it together with BeautifulSoup as well as focus on learning HTTP protocols, methods on how the server and browser exchange data, and how cookies and [headers](https://oxylabs.io/blog/http-headers-explained?utm_source=github&utm_medium=referral&utm_content=web-scraping-with-selenium&groupid=877) work.

## Practical use cases

| Use case | What Selenium gives you |
| --- | --- |
| Client-rendered pages | The page after its JavaScript has run |
| Pages behind a login | A real session, carried across requests |
| Multi-step flows | Clicks, form fills and navigation in order |
| Infinite scroll | Scroll events the page actually responds to |
| Visual checks | Screenshots of the rendered result |
| High-volume collection | Not this — the browser cost dominates |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is Selenium good for web scraping?

For pages that need a browser, yes. For static HTML it is slow and heavy where `requests` plus a
parser would do the same job in a fraction of the time.

### Implicit or explicit waits?

Explicit, nearly always. An implicit wait applies everywhere and hides the real timing problem; an
explicit wait says which element you are waiting for and why.

### Selenium or Puppeteer?

Puppeteer is leaner and Chrome-focused; Selenium covers more browsers and languages. The guide
compares them directly.

### Why does my script fail only sometimes?

Timing. The element was not in the DOM yet. That is the problem explicit waits exist to solve.

### Can I run Selenium headless?

Yes, and you usually should on a server — it is faster and needs no display.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=Web-Scraping-With-Selenium&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
