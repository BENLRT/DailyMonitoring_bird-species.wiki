This project aims to create a daily dashboard showing which bird species have been observed, where they were seen, how many were recorded, and their conservation status.

This Wiki provides detailed documentation about the project, including the technical architecture, implementation choices, and challenges encountered during development.

To achieve this, we collect daily data from the eBird and IUCN databases and store it in BigQuery tables.

Based on these tables, the data is transformed and analyzed to generate a daily report using DBT.

During the join testing phase, I observed that some species are either named differently or do not exist in the IUCN API. To address this issue, I created a matching matrix to reconcile the different datasets.

Below is the main schema of the data lifecycle for this project:


<img width="981" height="311" alt="bird_obs" src="https://github.com/user-attachments/assets/2add94e4-319a-482f-9ec7-bd001265c303" />
