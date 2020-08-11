**User Story Title:** SQLAlchemy Database

**Priority:** Priority 3

**Level of Effort (LOE) Estimate:** 8/10 hours


**As** {a software engineer}, **I want to** {create an SQLAlchemy database that will store all the periods and subperiods and their historical keywords}, **so that** {we can use it to get the keywords from the subperiod (and period) chosen by the user}.


**Acceptance Criteria (AC) / Exit Criteria (EC):**

**Given** {this functioning portion of the database}, **when** {the user selects the subperiod he wants to find a movie for}, **then** {we will be able to use this query to select the films from the database}.

**Tasks:**

Part1: Create _Film_, _Genre_, _Plot_ and _Synopsis Tables in SQLAlchemy Database (LOE: 4/5h)
> * [[HMI-051]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-051%5D---IMDb-keywords-to-use-to-compare-with-historical-dictionary) - IMDb mo to use to compare with historical dictionary (film type, title, synopsis)
> * [HMI-052] - Import data: 1. using IMDb dataset (title.basics.tsv) (IMDB ID, Movie Titles (primary and original), Genres, Release date, runtime, year), and 2. using the IMDbPY modules (plots, synopsis, directors, writers, cast, image_url and IMDb_url)
> * [HMI-053] - Create the structure for the SQLAlchemy database (Image below)
> * [HMI-054] - Create the  _Film_, _Genre_, _Plot_ and _Synopsis Table with [HMI-051] data (Film-Genre: many-to-many relationship/ Film-Synopsis & Film-Plots: 1 to many relationships)

Part2: Create _Period_ & _SubPeriod_ Tables in SQLAlchemy Database (LOE: 2/3h)
> * [[HMI-055]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-055%5D---Research-time-periods-&-Create-a-dictionary-or-JSON-to-store-all-historical-periods,-subperiods,-dates,-locations-and-associated-keywords) - Research timeperiods & Create a dictionary or JSON to store all historical periods, subperiods, dates, locations and associated keywords
> * [[HMI-055]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-055%5D----Creation-of-_Period_-&-_SubPeriod_-Tables) - Create _Period_ & _SubPeriod_ Tables with [HMI-054] data on the periods (do not include keywords), and Link _Period_ Table to _SubPeriod_ Table in a 1-to-many relationship.

Part2: Create _Keyword_ Table in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-056] - Create _Keyword_ Table with [HMI-054] keywords
> * [HMI-057] - Link both _SubPeriod_ Table and _Keyword_ Table in a many-to-many relationship

* Link to create [a bidirectional one-to-many relationship between classes](https://www.kite.com/python/examples/4729/sqlalchemy-add-a-bidirectional-one-to-many-relationship-between-classes)
* Link to create [a bidirectional many-to-many relationship between classes](https://www.kite.com/python/examples/4838/sqlalchemy-add-a-bidirectional-many-to-many-relationship-between-classes)

### Notes: 
### 1. IMDb's title.basics.tsv file has 7,001,595 films so we will be working with an extract of the database.
### 2. Keywords will have to be reviewed to be more precise.

</br>
</br>

![database structure](https://github.com/camillesanchez/history-movie-index2/blob/my_working_branch/Docs%20for%20Wiki/photos/Database_structure.jpg)