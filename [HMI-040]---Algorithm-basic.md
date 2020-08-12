**User Story Title:** Database basic sorting

**Priority:** Priority 2

**Level of Effort (LOE) Estimate:** 5/6 hours


**As** {a software engineer}, **I want to** {analyse key terms in the data retrieved (film type, title, synopsis) for every film of the database}, **so that** {I can start separating the films into 3 rough categories: 1. Films inspired on true events (correct historical context but a fictional story), 2. Films based on a true story (both context and characters are true), and 3. others}.


**Acceptance Criteria (AC) / Exit Criteria (EC):**

**Given** {certain key words}, **when** {compared to the selected fields for each film of database}, **then** {we get 3 rough categories of films}.

**Tasks:**

> * [[HMI-041]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-041%5D---Create-a-dictionary-with-every-historical-period-and-their-associated-keywords) - Create a dictionary with every historical period, and their keywords
> * [HMI-042] - Use SQLAlchemy database to sort to select film from a subperiod in database:

    select f.*
    from film f
        join plot p on p.film_id = f.id
        join keyword_plot kp on p.id = kp.plot_id
        join keyword k on kp.keyword_id = k.id
        join keyword_subperiod ks on k.id = ks.keyword_id
        join subperiod s on ks.subperiod_id = s.id
    where s.id = (id number)

> * [HMI-043] - Check the database for films sorting and keyword accurateness

### Note: keywords need to be reviewed so that the sorting is more accurate.