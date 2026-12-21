# Bernhardt-assignment2-ICEdetention
This analysis uses the following datasets from the Deportation Data Project: Detention stints, Arrests joined with detention stays, and EOIR cases. You can download the first two here: https://deportationdata.org/data/processed/ice.html and the third one here: https://deportationdata.org/data/processed/eoir.html. 

The first two datasets can be joined and used together via unique_identifiers to track people's interactions with ICE's detention system from start to finish, but the EOIR dataset cannot be linked to either. 

The following columns, among others, are relevant to analysis: 

In stints: 

• unique_identifier — an anonymized string for every person in the dataset which can be used to link them across multiple stints/rows

• book_in_date_time and book_out_date_time — the timestamp that each individual stint began and ended respectively

• stay_book_in_date_time and stay_book_out_date_time- timestamps for beginning and ending of a person's entire stay in detention.

• detention_facility

• case_category: the status of a person's immigration case. 

data in the last three bullet points stays the same across each row in a person's stay, while book_in/out_date_time is stint-specific. 

In arrests/stays: 

• apprehension_city_original and apprehension_state_filled_in

In EOIR cases: 

• bond_decision_first and court_first 

Note about using stints dataset:

The stints dataset includes multiple rows for each person, one for each “stint” in a detention center. Usually an individual will have multiple “stints” over the course of each “stay” in detention. Each person is assigned a unique_identifier that is consistent across all of these stints. 
When using this dataset, make sure to account for this. In this analysis, I do so by often using .groupby(“column”)[“unique_identifier”].nunique(), or by creating subsets of the data with .drop_duplicates where only one row is kept for each unique_identifier, when that’s appropriate.

In this analysis, the data is cleaned and prepped with the following steps:

• stints data is filtered, using the unique_identifiers in arrests/stays, to only those who were first arrested in New York State. 

• for stints, add columns for:

  - circuit court of appeals by mapping states
  
  - Voluntary departure (true/false)

  - case_ongoing (true/false): whether case_category column indicates a person's immigration case has never been ruled on by a judge.

• for cases, also create a circuit column by mapping "court_first" values. 

