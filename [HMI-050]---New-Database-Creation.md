**User Story Title:** New Database Creation

**Priority:** Priority 3

**Level of Effort (LOE) Estimate:** 8/10 hours


**As** {a software engineer}, **I want to** {create a database that will categorize all the movies depending on the algorithm - thus if the algorithm is not precise enough we will be able to look through the "others" section to affine the selection}, **so that** {we can use the historical movies in the website}.


**Acceptance Criteria (AC) / Exit Criteria (EC):**

**Given** {the algorithm specificity}, **when** {the database is run through the algorithm}, **then** {we get a new database}.

**Tasks:**

Part1: Create _Film_ Table in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-051] - Import IMDB datasets, Select useful dataset & Retrieve the necessary movie info (IMDB ID, Movie Titles & Genre)
> * [HMI-052] - Create the structure for the SQLAlchemy database & Create the _Film_ Table with [HMI-051] data
> * [HMI-053] - Using IMDbPy, retrieve Synopsis & Plots & Add them to _Film_ Table

Part2: Create _Period_ & _SubPeriod_ Tables in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-054] - Research timeperiods & Create a dictionary or JSON to store all historical periods, subperiods, dates, locations and associated keywords
> * [HMI-055] - Create _Period_ & _SubPeriod_ Tables with [HMI-054] data on the periods (do not include keywords)
> * [HMI-056] - Link _Period_ & _SubPeriod_ Tables 

Part2: Create _Keyword_ Table in SQLAlchemy Database (LOE: 2/3h)
> * [HMI-057] - Create _Keyword_ Table with [HMI-054] keywords
> * [HMI-058] - Link both _Keyword_ Table and _SubPeriod_ Table