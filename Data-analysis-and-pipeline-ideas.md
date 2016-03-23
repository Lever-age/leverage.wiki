Ultimately, the brittle R scripts that we used for our initial analysis should be replaced with a robust data pipeline. This work should also encompass improvements to the classification of donors and will likely require a restructuring of the database. 

### Classification approach

The panel suggested a more representative taxonomy of donor categories than the current two-category split of "transactional" vs. "ideological" donors. 

(More ideas coming soon)

### Analysis refinements

* Factor in the candidate's donations to their own candidacies (candidate name will come up as the Entity)
* Break down finances into the primary and election cycles (primary = cycles 1-3, election = cycles 4-6, annual report = 7). Determine the cycle by comparing the transaction date to the [[Annual Data Draft report|https://github.com/CityOfPhiladelphia/campaign-finance-data-cleanup/blob/master/Campaign%20Finance%20Data%20Dictionary_Annual%20Data_Draft.pdf]]. Ignore the cycle column, as there are known data entry problems.

### Database schema

The current DB schema has redundancies and weaknesses. I propose the following schema:

(I'll write this later)

