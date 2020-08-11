**User Story Title:** SQLAlchemy Database

**Priority:** Priority 3

**Level of Effort (LOE) Estimate:** 6/8 hours


**As** {a software engineer}, **I want to** {create an SQLAlchemy database that will store all the IMDB movies - with only the necessary information for our project - all the periods and subperiods, and all their associated historical keywords}, **so that** {we can use our algorithm to find the appropriate films for a user search}.


**Acceptance Criteria (AC) / Exit Criteria (EC):**

**Given** {the complete database and a functioning algorithm}, **when** {the user selects certain criteria for a movie search}, **then** {we will be able to select the exact films from the database}.

**Tasks:**

Part1: Create _Film_ Table in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-051] - Import IMDB datasets, Select useful dataset & Retrieve the necessary movie info (IMDB ID, Movie Titles & Genre)
> * [HMI-052] - Create the structure for the SQLAlchemy database & Create the _Film_ Table with [HMI-051] data
> * [HMI-053] - Using IMDbPy, retrieve Synopsis & Plots & Add them to _Film_ Table

Part2: Create _Period_ & _SubPeriod_ Tables in SQLAlchemy Database (LOE: 2/3h)
> * [[HMI-054]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-054%5D---Research-time-periods-&-Create-a-dictionary-or-JSON-to-store-all-historical-periods,-subperiods,-dates,-locations-and-associated-keywords) - Research timeperiods & Create a dictionary or JSON to store all historical periods, subperiods, dates, locations and associated keywords
> * [[HMI-055]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-055%5D----Creation-of-_Period_-&-_SubPeriod_-Tables) - Create _Period_ & _SubPeriod_ Tables with [HMI-054] data on the periods (do not include keywords), and Link _Period_ Table to _SubPeriod_ Table in a 1-to-many relationship.

Part2: Create _Keyword_ Table in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-056] - Create _Keyword_ Table with [HMI-054] keywords
> * [HMI-057] - Link both _SubPeriod_ Table and _Keyword_ Table in a many-to-many relationship (creating a _subperiod_keyword_ association table)

![database structure](https://github.com/camillesanchez/history-movie-index2/blob/my_working_branch/Docs%20for%20Wiki/photos/Database_structure.jpg)