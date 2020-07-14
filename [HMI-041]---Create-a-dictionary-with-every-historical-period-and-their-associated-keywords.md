## Scraping Historical Periods to create Dictionary

1. From Wikipedia: [History by Periods](https://en.wikipedia.org/wiki/History_by_period)

        Pros: Data is very precise. Wikipedia website will always be active and updated

        Cons: Data is not formatted the same way, so difficult to work with

2. Another website like [Totally Timelines](https://www.totallytimelines.com/historical-time-periods/)

        Pros: Data is good

        Cons: Not a popular website, so not necessarily updated often

--> Started with website 1. but because of differences in formatting between periods, used website 2. instead, and **finalized the creation of the historical dictionary** (Once project is finalized, I might revisit the code for website 1.)

## Current History Dictionary

{1: {'period_name': 'Prehistory', 'dates': ['6 million years ago', '3600 BCE'], 'sub-periods': {1: {'sub-period_name': 'Stone Age', 'period_location': 'All regions', 'dates': ['3.4 million years ago', '2000 BCE']}, 2: {'sub-period_name': 'Ancient Mesopotamia', 'period_location': 'Area from Persian Gulf to Mediterranean Sea', 'dates': ['4000 BCE', '2600 BCE']}}}, 2: {'period_name': 'Ancient History', 'dates': ['3600 BCE', '500 CE'], 'sub-periods': {1: {'sub-period_name': 'Bronze Age', 'period_location': 'All', 'dates': ['3600 BCE', '600 BCE']}, 2: {'sub-period_name': 'Old Kingdom', 'period_location': 'Egypt', 'dates': ['3500 BCE', '2050 BCE']}, 3: {'sub-period_name': 'Indus Valley Civilisation', 'period_location': 'India', 'dates': ['2600 BCE', '1800 BCE']}, 4: {'sub-period_name': 'Middle Kingdom', 'period_location': 'Egypt', 'dates': ['2000 BCE', '1650 BCE']}, 5: {'sub-period_name': 'Shang Dynasty', 'period_location': 'China', 'dates': ['1700 BCE', '1200 BCE']}, 6: {'sub-period_name': 'New Kingdom', 'period_location': 'Egypt', 'dates': ['1550 BCE', '1069 BCE']}, 7: {'sub-period_name': 'Vedic Period', 'period_location': 'India', 'dates': ['1500 BCE', '500 BCE']}, 8: {'sub-period_name': 'Zhou Dynasty', 'period_location': 'China', 'dates': ['1200 BCE', '500 BCE']}, 9: {'sub-period_name': 'Iron Age', 'period_location': 'All regions', 'dates': ['1200 BCE', '400 BCE']}, 10: {'sub-period_name': 'Ancient Greece', 'period_location': 'Greece', 'dates': ['800 BCE', '400 BCE']}, 11: {'sub-period_name': 'Jomon Period', 'period_location': 'Japan', 'dates': ['800 BCE', '400 BCE']}, 12: {'sub-period_name': 'Mahajanpadas', 'period_location': 'India', 'dates': ['600 BCE', '300 BCE']}, 13: {'sub-period_name': 'Ancient Rome', 'period_location': 'Italy', 'dates': ['509 BCE', '476 CE']}, 14: {'sub-period_name': 'Mayan Civilisation', 'period_location': 'Mexico', 'dates': ['500 BCE', '900 CE']}, 15: {'sub-period_name': 'Yayoi Period', 'period_location': 'Japan', 'dates': ['400 BCE', '300 CE']}, 16: {'sub-period_name': 'Moche Civilisation', 'period_location': 'Peru', 'dates': ['100 CE', '700 CE']}, 17: {'sub-period_name': 'Coptic Period', 'period_location': 'Egypt', 'dates': ['300 CE', '900 CE']}}}, 3: {'period_name': 'Dark Ages', 'dates': ['500 CE', '1000 CE'], 'sub-periods': {1: {'sub-period_name': 'Kofun Period', 'period_location': 'Japan', 'dates': ['300 CE', '600 CE']}, 2: {'sub-period_name': 'Gupta Empire', 'period_location': 'North India', 'dates': ['300 CE', '500 CE']}, 3: {'sub-period_name': 'Anglo Saxon Period', 'period_location': 'England', 'dates': ['410 CE', '1066 CE']}}}, 4: {'period_name': 'Middle Ages', 'dates': ['1000 CE', '1500 CE'], 'sub-periods': {1: {'sub-period_name': 'Srivijaya Period', 'period_location': 'Indonesia', 'dates': ['600 CE', '1300 CE']}, 2: {'sub-period_name': 'Chenla Kingdom', 'period_location': 'Cambodia', 'dates': ['630 CE', '802 CE']}, 3: {'sub-period_name': 'Kingdom of the Sunda', 'period_location': 'Indonesia', 'dates': ['669 CE', '1579 CE']}, 4: {'sub-period_name': 'Golden Age of Islam', 'period_location': 'Middle East/Northern Africa', 'dates': ['700 CE', '1300 CE']}, 5: {'sub-period_name': 'Nara Period', 'period_location': 'Japan', 'dates': ['709 CE', '795 CE']}, 6: {'sub-period_name': 'Pala Empire', 'period_location': 'India/Pakistan', 'dates': ['750 CE', '1159 CE']}, 7: {'sub-period_name': 'Kingdom of Mataram', 'period_location': 'Indonesia', 'dates': ['752 CE', '1045 CE']}, 8: {'sub-period_name': 'Viking Age', 'period_location': 'Scandinavia', 'dates': ['793 CE', '1066 CE']}, 9: {'sub-period_name': 'Khmer Empire', 'period_location': 'Cambodia', 'dates': ['802 CE', '1432 CE']}, 10: {'sub-period_name': 'Chimu Culture', 'period_location': 'Peru', 'dates': ['900 CE', '1470 CE']}, 11: {'sub-period_name': 'Medieval Period', 'period_location': 'Europe', 'dates': ['1000 CE', '1450 CE']}, 12: {'sub-period_name': 'Kediri Empire', 'period_location': 'Indonesia', 'dates': ['1045 CE', '1221 CE']}, 13: {'sub-period_name': 'Ottoman Empire', 'period_location': 'Turkey', 'dates': ['1299 CE', '1923 CE']}, 14: {'sub-period_name': 'Renaissance', 'period_location': 'Europe', 'dates': ['1350 CE', '1600 CE']}, 15: {'sub-period_name': 'Age of Discovery', 'period_location': 'All regions', 'dates': ['1400 CE', '1650 CE']}, 16: {'sub-period_name': 'Sengoku Period', 'period_location': 'Japan', 'dates': ['1428 CE', '1521 CE']}, 17: {'sub-period_name': 'Aztec Empire', 'period_location': 'Mexico', 'dates': ['1438 CE', '1533 CE']}, 18: {'sub-period_name': 'Inca Empire', 'period_location': 'Peru, colombia', 'dates': ['1478 CE', '1605 CE']}, 19: {'sub-period_name': 'Tudor Period', 'period_location': 'England', 'dates': ['1485 CE', '1603 CE']}}}, 5: {'period_name': 'Modern History', 'dates': ['1500 CE', '2020 CE'], 'sub-periods': {1: {'sub-period_name': 'Reformation', 'period_location': 'Europe', 'dates': ['1517 CE', '1648 CE']}, 2: {'sub-period_name': 'Mughal Empire', 'period_location': 'India', 'dates': ['1526 CE', '1857 CE']}, 3: {'sub-period_name': 'Elizabethan Age', 'period_location': 'England', 'dates': ['1558 CE', '1603 CE']}, 4: {'sub-period_name': 'Stuart Period', 'period_location': 'England/Ireland/Wales/Scotland', 'dates': ['1603 CE', '1714 CE']}, 5: {'sub-period_name': 'Tokugawa Shogunate', 'period_location': 'Japan', 'dates': ['1603 CE', '1868 CE']}, 6: {'sub-period_name': 'Age of Enlightenment', 'period_location': 'Europe', 'dates': ['1650 CE', '1800 CE']}, 7: {'sub-period_name': 'Industrial Revolution', 'period_location': 'Western Europe and America', 'dates': ['1700 CE', '1900 CE']}, 8: {'sub-period_name': 'Georgian Period', 'period_location': 'United Kingdom', 'dates': ['1714 CE', '1830 CE']}, 9: {'sub-period_name': 'Victorian Age', 'period_location': 'United Kingdom', 'dates': ['1837 CE', '1901 CE']}, 10: {'sub-period_name': 'Edwardian Period', 'period_location': 'United Kingdom', 'dates': ['1901 CE', '1910 CE']}, 11: {'sub-period_name': 'World War One', 'period_location': 'All regions', 'dates': ['1914 CE', '1918 CE']}, 12: {'sub-period_name': 'Inter War Years', 'period_location': 'All regions', 'dates': ['1919 CE', '1939 CE']}, 13: {'sub-period_name': 'World War Two', 'period_location': 'All regions', 'dates': ['1939 CE', '1945 CE']}, 14: {'sub-period_name': 'Atomic Age', 'period_location': 'All regions', 'dates': ['1945 CE', '2020 CE']}, 15: {'sub-period_name': 'Cold War Period', 'period_location': 'All regions', 'dates': ['1947 CE', '1991 CE']}, 16: {'sub-period_name': 'Space Age', 'period_location': 'All regions', 'dates': ['1957 CE', '2020 CE']}, 17: {'sub-period_name': 'Age of Information', 'period_location': 'All regions', 'dates': ['1975 CE', '2020 CE']}}}}


### BeautifulSoup

--> Python package for parsing HTML and XML documents, creating parse trees helpful to extract data easily

[BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

* install BeautifulSoup

        pip install beautifulsoup4

* to make the soup

        soup = BeautifulSoup(|item|, "html.parser")

or

        with open(|document filename|) as fp:
            soup = BeautifulSoup(fp, , "html.parser")

* to get/print the full HTML document |document or item|

        print(soup.prettify())

* to get/print the full |title| tag - ie: <title>The Dormouse's story</title> 

        print(soup.title)

* to get/print the name of the |title| tag - ie: title

        print(soup.title.name) 

* to get/print the string within the |title| tag - ie: The Dormouse's story

        print(soup.title.string)

* to get/print the name of the parent tag of the |title| tag - ie: head

        print(soup.title.parent.name)

* to get/print the first complete |p| tag - ie: < p class="title" >< b >The Dormouse's story< /b >< /p >

        print(soup.p)

* to get/print the |p| tag's attribute |class|'s value - ie: ['title']

        print(soup.p['class'])

* to get/print the dictionary of all the attributes (key and their values) of the |p| tag - ie: {'id': 'boldest'}

        print(soup.p.attrs)

* to find/print all the |a| tags - ie: [< a class="sister" href="http://example.com/elsie" id="link1"> Elsie< /a>, < a class="sister" href ="http://example.com/lacie" id="link2">Lacie< / a >, < a class="sister" href="http://example.com/tillie" id="link3">Tillie< / a> ]

        print(soup.find_all('a'))

* to find/print a specific tag with |id| - ie: < a class="sister" href= " http://example.com/tillie " id="link3">Tillie< / a >

        print(soup.find(id="link3"))

* Common task to extract all urls in page:

        for link in soup.find_all('a'):
            print(link.get('href'))

result: 

    http://example.com/elsie

    http://example.com/lacie

    http://example.com/tillie

* Common task to extract all the text in a page:

        print(soup.get_text())

result: 

    The Dormouse's story

    The Dormouse's story

    Once upon a time there were three little sisters; and their names were
    Elsie,
    Lacie and
    Tillie;
    and they lived at the bottom of a well.
    
    ...
## Creating a dictionary from it
