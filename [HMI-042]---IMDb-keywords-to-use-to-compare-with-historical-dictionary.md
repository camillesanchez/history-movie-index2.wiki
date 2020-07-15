## IMDb Sections

Where to look for details about movie:
* Plot
* Plot Summary
* Film Synopsis
* (Plot Keywords)
* (Parents Guide)

1. Look for dates and/or location and/ or time period name
2. Look for keywords of historical dictionary

## IMDbPY database functions to use

* Search for the specific fields: 

In _SearchMovieAdvancedParser.py_ :

class DOMHTMLSearchMovieAdvancedParser(DOMParserBase): 

        from imdb import IMDb
        ia = IMDb()
        movies = ia.search_movie_advanced("Action", adult=True)
        print(movies)

* Search for keywords inputted by users of IMDb:

        keywords = ia.search_keyword('dystopia')
        print(keywords[0])

* Search for items:

In _cli.py_ :

       def search_item(args): 

## IMDbPY Documentation

* [Documentation & Data Dictionary: IMDb and Box Office Mojo](https://github.com/camillesanchez/history-movie-index2/blob/master/photos/wiki_pdf/Documentation_IMDb.pdf)
* [IMDbPY Documentation](https://buildmedia.readthedocs.org/media/pdf/imdbpy/stable/imdbpy.pdf)
* [IMDbPY Interfaces](https://www.imdb.com/interfaces/)
* [IMDbPY SQL database](https://imdbpy.sourceforge.io/docs/README.sqldb.txt)
