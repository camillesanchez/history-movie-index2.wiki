IMDbPY - "python package for retrieving and managing the data of the IMDb movie database about movies, people, and companies."

### About this API:

* written in Python 3
* can retrieve data from both the IMDb's web server or a local copy of the database
* simple and complete API
* released under the terms of the GPL 2 license ([full license](https://raw.githubusercontent.com/alberanid/imdbpy/master/LICENSE.txt), [simpler license explanation](https://dev.to/genichm/explain-gplv2-license-like-i-am-five-570g))

[Link to the detailed documentation](https://imdbpy.readthedocs.io/en/latest/usage/quickstart.html) on how to use the IMDbPY database

### Installation:

* latest version from GitHub repository:

        pip install git+https://github.com/alberanid/imdbpy

* latest release from PyPI:

        pip install imdbpy

* example on how to use the database:

       from imdb import IMDb

       # create an instance of the IMDb class
       ia = IMDb()

       # get a movie
       movie = ia.get_movie('0133093')

       # print the names of the directors of the movie
       print('Directors:')
       for director in movie['directors']:
           print(director['name'])

       # print the genres of the movie
       print('Genres:')
       for genre in movie['genres']:
           print(genre)

## Searching:

Using the search methods ( like search_movie('matrix'), search_person('angelina'), search_company('rko') ) will give you a list of all the potential matches. The concept is exactly like when you search in the search bar of IMDB.

You can also search for keywords using search_keyword() method, which will return you a list of all the similar keywords.

         keywords = ia.search_keyword('dystopia')
         keywords
         ['dystopia', 'dystopian-future', ..., 'dystopic-future']

You can also retrieve a list of movies that match a certain keyword using the method get_keyword():

         movies = ia.get_keyword('dystopia')
         len(movies)
         50
         movies[0]
         <Movie id:1677720[http] title:_Ready Player One (2018)_>

## Retrieving:

If you know the IMDB ID of a movie, a person or a company, use respectively the methods: get_movie(), get_person(), get_company().

         movie = ia.get_movie('0094226')
         movie
         <Movie id:0094226[http] title:_The Untouchables (1987)_>

## Keys for dictionaries

IMDbPY objects representing movies, people, companies work in a dictionary-like fashion, where the keys identify the information you want to retrieve. 

Problem: It's not clear what are the keys exactly.
 
* In general, they are the **label of a section used by IMDb webserver** to represent data. 
* If the information is grouped in subsections (cast members, certifications, distributor companies etc.), the **subsection label in the HTML page is used**. 
* Key is almost always in **lowercase**; underscores and dashes are replaced with spaces.
* **Some keys are defined by the class** instead of the HTML page.

## infoset / default_info/ current_info/ infoset2keys:

To be more precise when getting the information, use the info parameter with get_movie, get_person and get_company methods, such as **get_movie_infoset, get_person_infoset, get_company_infoset**.

         from imdb import IMDb
         ia = IMDb()
         ia.get_movie_infoset()
         ['airing', 'akas', ..., 'video clips', 'vote details']

**current_info** attribute allows us to know which information sets have already been retrieved.

         movie = ia.get_movie('0133093')
         movie.current_info
         ['main', 'plot', 'synopsis']

list of retrieved information sets and keys can be taken from **infoset2keys** 

         movie = ia.get_movie('0133093')
         movie.infoset2keys
         {'main': ['cast', 'genres', ..., 'top 250 rank'], 'plot': ['plot', 'synopsis']}
         movie = ia.get_movie('0094226', info=['taglines', 'plot'])
         movie.infoset2keys
         {'taglines': ['taglines'], 'plot': ['plot', 'synopsis']}
         movie.get('title')
         movie.get('taglines')[0]
         'The Chicago Dream is that big'

### to retrieve an object: either get_ or search_