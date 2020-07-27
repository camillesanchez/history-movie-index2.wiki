For our project, there are 2 ways of retrieving the data from the IMDB database ([Documentation link](https://imdbpy.readthedocs.io/en/latest/)):

## Using the IMDbPY  methods:

* Pros: The methods are easy to use and already set up.
* Cons: Most methods asks for either the _Movie ID within the IMDB database_ or the _title of the movie_ to get the information of the movie. However, in our project, the goal is to find the movies matching a certain set of requirements. Thus, we do not have either the movie title or the movie ID at the beginning of the search. 

## Using the IMDb datasets which IMDbPY is able to import into a SQL database:

* Pros: The datasets are already created, just need to import them.
* Cons: The [datasets](https://www.imdb.com/interfaces/) only cover a portion of the data from the IMDB data. None of the datasets include the synopsis, plots, or keywords of the movies. These will have to be retrieved separately. Note: some of the datasets are not necessary for your project, just disregard them.

To import the database: either use [this documentation](https://imdbpy.readthedocs.io/en/latest/usage/s3.html) or once the datasets downloaded, use the method to read a csv adapted to a tsv file and then import into your SQLAlchemy database.

## Conclusion:

I will have to combine the 2 methods:

1. Import the datasets necessary for project & create SQLAlchemy database with data.
2. Add to database the synopsis, plots (& potentially movie keywords) to the SQLAlchemy database.

