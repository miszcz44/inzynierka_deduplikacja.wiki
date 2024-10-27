# Infrastructure:
1. Rewrite notebook classes for each worfklow step into seperate .py files with class and its methods.

2. Integrate workflow steps with database:
- For data pre-processing - read the raw data from raw_data table, send the processed data to the table with workflow.
- For every other step - read the most recent version of data in the workflow (usually from previous step, but it needs to be highlighted) and save it as the next version of that processed data in the workflow (SCD Type 2 to be developped - adding new row with the current flag as True while keeping the current flag for previous steps as False.
Sth like this: 
Create Columns: Have step_id, created_at, and is_current (boolean) columns, along with metadata for each record.
Manage Steps: When starting a new step, mark the previous record for that workflow as is_current = False and insert the new step as is_current = True.
Retrieving Latest Data: Use is_current = True to always pull the latest data state for each workflow.
- So basically db integration for each step


# WORKFLOW STEPS:

1. Pre-processing - not much more to add for now.

2. Block building:
- Develop and add dynamic sliding window (instead of fixed-size only) option for Sorted Neighbourhood indexing method.

3. Field and record comparison:
The method - for each column we should be able to select different matching algorithm, for example for column_A and column_B we take Tri-Grams, for column_C, column_D we take Jaro-Winkler method and for column_E, column_F we could take Soundex. 
- Develop Q-gram comparison algorithm (Tri-grams probably would be the most optimal)
- Develop Jaro-Winkler matching algorithm.
- Develop Soundex matching algorithm.

4. Classification:
- Develop threshold based classification.
- Develop cost-based classification (threshold based but different costs/weights for each attribute).
- Manual selection for records classified with 'probable match' label.

5. Evaluation:
- Develop page with shown stats of the dedup process (number of rows matched/reduced, duplicate number/percantage)
- Develop page with comparison of data before and after dedup.
- Develop page with matching quality/complexity (optional?)