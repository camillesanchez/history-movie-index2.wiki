## Scraping Historical Periods to create Dictionary using BeautifulSoup (method below):

1. From Wikipedia: [History by Periods](https://en.wikipedia.org/wiki/History_by_period)

        Pros: Data is very precise. Wikipedia website will always be active and updated

        Cons: Data is not formatted the same way, so difficult to work with

2. Another website like [Totally Timelines](https://www.totallytimelines.com/historical-time-periods/)

        Pros: Data is good

        Cons: Not a popular website, so not necessarily updated often

--> Started with website 1. but because of differences in formatting between periods, used website 2. instead, and **finalized the creation of the historical dictionary** (Once project is finalized, I might revisit the code for website 1.)

## Add keywords for each sub-period:

Created a generic dictionary with all the keywords, which I then incorporated in the historical Dictionary. These keywords can be modified, updated by the administrator.

        history_terminology = {
            "Stone Age": {"prehistoric", "Stone Age"},
            ...
            "Space Age": {"Space Age", "Space Race", "Space Exploration", "Sputnik 1", "Space Technology", "Apollo program", "Apollo 11", 
                         "Space Shuttle Challenger", "Space Shuttle Challenger disaster", "Challenger", "Challenger disaster", "Space 
                         Shuttle", "NASA", "International Space station", "ISS", "Ansari X Prize", "Space Ship One", "SpaceX", "private 
                         spaceflight"}, 
            "Age of Information": {"Age of Information", "Information Age", "Computer Age", "Digital Age", "New Media Age", "United 
                         Nations Public Administration Network", "innovations", "computers", "data"}
            }

## Current History Dictionary

# Dictionary will be inserted here


***

### BeautifulSoup Method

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
