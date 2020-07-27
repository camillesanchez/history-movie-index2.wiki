1. Using BeautifulSoup, retrieve historical time periods at this [link](https://www.totallytimelines.com/historical-time-periods/)
2. Create historical_dictionary from data from the website and from the historical_terminology dictionary (JSON file).

        From "history_terminology.json":

        historical_terminology = history_terminology = {
            "Stone Age": [
                "Stone Age",
                "prehistoric",
                ...
           ],
           ...,
           "Age of Information": [
               "Age of Information",
               "Computer Age",
               "New Media Age",
               ...
           ]
        }

3. Create a json file from it, called: "historical_periods.json"

        In "history_terminology.json":
        {
            "1": {
                "period_name": "Prehistory",
                "dates": [
                    "6 million years ago",
                    "3600 BCE"
                ],
                "sub-periods": {
                    "1": {
                        "sub-period_name": "Stone Age",
                        "period_location": "All regions",
                        "dates": [
                            "3.4 million years ago",
                            "2000 BCE"
                        ],
                        "keywords": [
                            "Stone Age",
                            "prehistoric",
                            ...
                        ]
                    },
                    "2": { 
                    ...
                    }
                 },
            },
            ...,
            "80": {...
            }
        }


