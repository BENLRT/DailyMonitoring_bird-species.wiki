# Issues encountered

## API update frequency
- Impact: Daily extraction may miss late submissions
- Solution: Schedule daily extractions and store historical data for completeness
- Implication: Store daily extractions (for the day before the current day) in BigQuery. Initially, I used the "recent" API call to retrieve observations from the past 30 days, and then a separate script to collect data from the previous day, which is now the current daily extraction script.

## Species name mismatch  
- Impact: Some species could not be matched between eBird and IUCN  
- Solution: Created a matching matrix to reconcile differences
- Implication : Manual work is required to fill the matching matrix. Until the matrix is fully completed, some IUCN statuses will appear as "missing data".  

