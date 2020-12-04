## Setting up and running the cron job
**TODO: Document setting up the cron job (or link to another guide)**

## Cron Settings
**TODO: Fill in the settings relevant to cron**
* **CRON_BQ_IN_LIMIT** - Limit for the number of courses processed in one loop of BigQuery. The default currently is 20 and this has been determined to be too low. You should set this to something much higher like 1000. This will likely be removed in a future version.

## Cron Logic

Cron has a few operations depending on the data updated:
* Currently for terms: (**TODO: Document term update logic**) 
* Currently for assignments, submissions and users (grades). Every run it deletes everything from the table and repopulates entirely from UDW.
* For Resources (BigQuery) there is update logic to save time and costs. The update logic works like this:

### Resources update logic (`update_with_bq_access` in [cron.py](https://github.com/tl-its-umich-edu/my-learning-analytics/blob/master/dashboard/cron.py))

* If there are any `course.data_last_updated` columns with `null` value then update based on the earliest `date_start` date of all of this set of courses. If all courses have this set go to next step.
  * [There was a bug identified](https://github.com/tl-its-umich-edu/my-learning-analytics/issues/1138) where if any courses in this set are in the future, nothing is updated, at least one course has to be in the past. 
  * There was another bug where if it was a really old course it would do a full scan instead of just a semester scan. 
* Update based on the earliest `course.data_last_update`. These should currently all be the same and indicated based on the last cron run.

### `date_start` is determined by this logic:
* Check the `course.date_start` field in database, if set use that. 
  * This may be populated manually in MyLA or if this is set on the course settings in Canvas. If not set go to next step.
* Check the term. If term is not null and term has a `date_start` that date. If not go to next step.
* Else use today as the start date for the course