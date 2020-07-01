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

       # search for a person name
       people = ia.search_person('Mel Gibson')
       for person in people:
           print(person.personID, person['name'])

## Searching:

For a movie, people and companies:

        movies = ia.search_movie('matrix')
        movies[0]

        <Movie id:0133093[http] title:_The Matrix (1999)_>

        people = ia.search_person('angelina')
        people[0]
        
        <Person id:0001401[http] name:_Jolie, Angelina_>

        companies = ia.search_company('rko')
        companies[0]
        <Company id:0226417[http] name:_RKO_>

The results are lists of Movie, Person, and Company. They behave like dictionaries.

         movies[0]['title']
         'The Matrix'

         people[0]['name']
         'Angelina Jolie'

         companies[0]['name']
         'RKO'

Movie, person, and company objects have id attributes, which when fetched through the IMDB web server-store the IMDb id of the object.

         movies[0].movieID
         '0133093'

         people[0].personID
         '0001401'

         companies[0].companyID
         '0226417'

## Retrieving:

If you know the IMDB ID of a movie, a person or a company, use respectively the methods: get_movie, get_person, get_company.

         movie = ia.get_movie('0094226')
         movie
         <Movie id:0094226[http] title:_The Untouchables (1987)_>

         person = ia.get_person('0000206')
         person['name']
         'Keanu Reeves'
         person['birth date']
         '1964-9-2'

         company = ia.get_company('0017902')
         company['name']
         'Pixar Animation Studios'

## Keywords

You can search for keywords:

         keywords = ia.search_keyword('dystopia')
         keywords
         ['dystopia', 'dystopian-future', ..., 'dystopic-future']

and movies that match keywords:

         movies = ia.get_keyword('dystopia')
         len(movies)
         50
         movies[0]
         <Movie id:1677720[http] title:_Ready Player One (2018)_>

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

         ia.get_person_infoset()
         ['awards', 'biography', ..., 'other works', 'publicity']

         ia.get_company_infoset()
         ['main']

For each object, only the important information will be retrieved by **default_info**

         from imdb.Person import Person
         Person.default_info
         ('main', 'filmography', 'biography')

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

## Parsing data

attributes:

* **currentRole** - name of the character the actor played

         movie = ia.get_movie('0075860')
         movie
         <Movie id:0075860[http] title:_Close Encounters of the Third Kind (1977)_>
         actor = movie['cast'][6]
         actor
         <Person id:0447230[http] name:_Kemmerling, Warren J._>
         actor['name']
         'Warren J. Kemmerling'
         actor.currentRole
         'Wild Bill'

*  **notes** - AKA name for the actor or an “uncredited” notice
         actor.notes
         '(as Warren Kemmerling)'

* in - check if an actor in a specific movie

         movie
         <Movie id:0075860[http] title:_Close Encounters of the Third Kind (1977)_>
         actor
         <Person id:0447230[http] name:_Kemmerling, Warren J._>
         actor in movie
         True
         crew_member
         <Person id:0330589[http] name:_Gordon, Sam_>
         crew_member in movie
         True
         person
         <Person id:0000210[http] name:_Roberts, Julia (I)_>
         person in movie
         False
