**User Story Title:** Database basic sorting

**Priority:** Priority 2

**Level of Effort (LOE) Estimate:** 14/18 hours


**As** {a software engineer}, **I want to** {analyse key terms in the data retrieved (film type, title, synopsis) for every film of the database}, **so that** {I can start separating the films into 3 rough categories: 1. Films inspired on true events (correct historical context but a fictional story), 2. Films based on a true story (both context and characters are true), and 3. others}.


**Acceptance Criteria (AC) / Exit Criteria (EC):**

**Given** {certain key words}, **when** {compared to the selected fields for each film of database}, **then** {we get 3 rough categories of films}.

**Tasks:**

Part1: Creating Base dictionaries: Keywords & Historical Periods & Categories differentiators (LOE: 6/8h)
> * [[HMI-041]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-041%5D---Create-a-dictionary-with-every-historical-period-and-their-associated-keywords) - Create a dictionary with every historical period, and their keywords
> * [[HMI-042]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-042%5D---IMDb-keywords-to-use-to-compare-with-historical-dictionary) - IMDb keywords to use to compare with historical dictionary (film type, title, synopsis)
> * [[HMI-043]](https://github.com/camillesanchez/history-movie-index2/wiki/%5BHMI-043%5D---Search-for-key-terms-to-differentiate-the-3-categories-of-film---create-list--dict-of-terms) - Search for key terms to differentiate the 3 categories of film + create list/ dict of terms

Part2: Code the sorting (LOE: 8/10h)
> * [HMI-044] - Code to sort the films based on [HMI-043]
> * [HMI-045] - Add films to database
> * [HMI-046] - Check database for films sorting
