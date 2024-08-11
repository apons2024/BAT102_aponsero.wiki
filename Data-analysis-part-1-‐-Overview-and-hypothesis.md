# Project 0. Evolution of databases names and impact on database availability


## Research Aim: 
Understand the evolution of database names and the impact of the database name on the database availability.

## Research questions: 

1.	What is the evolution over time of the number of databases with a pun as a name? 

**Hypothesis** : The number of databases with a memorable name (pun) increases over time.

**Methods** :  Number of databases published every year with a pun name vs a normal name.

**Potential visualizations**: Area plot

2.	How many databases with a very high number of citations (more than 100 citations), medium number of citations (100-25) or few citations (less than 25) have a pun as a name?

**Hypothesis** : Databases with a memorable names are more popular (more citations) than databases with a normal name

**Methods** : Distribution of the databases number of citations according to their type of name

**Potential visualizations**: Histogram or boxplot

3. What is the proportion of available/unavailable databases with pun as name?

**Hypothesis** : Databases with a memorable name are more susceptible to be available than databases with a normal name

**Methods** : Number of databases available and non available for each type of database name

**Potential visualizations**: piechart or barchart

## Dataset description:

2343 entries (1 entry per databases in DB_JL dataset). 
Databases never available online were excluded from the dataset.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- is_a_pun : TRUE if the database name is a pun, FALSE if not
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- first_publication : Date of the first article publication of the database
- total_citations : Total number of citations of the article(s) describing the database
