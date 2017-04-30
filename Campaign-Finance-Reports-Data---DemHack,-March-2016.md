Documentation provided by [Bryan McHale](mailto:bryan.mchale@phila.gov) of the Philadelphia Board of Ethics for DemHack, March 18-20, 2016.

## GOALS
Developers can assist in making Campaign Finance Data more accessible to the public through:
1. **Data visualizations**    
Analyzing the data to create visualizations that allow members of the public to immediately consume the meaning of this data. Potential visualizations include:

    a. A dashboard to present total contributions and/or expenditures to candidate committees during a particular time period.

    b. Timelines of contributions of expenditures to candidate committees or political committees.

    c. Heat maps of numbers of contributions or contribution amounts for a particular election in a particular geographic area.

2. **Removing duplicates**    
Creating a technical solution to remove duplicate transactions (i.e. prior versions of campaign finance reports), which pose a challenge to creating visualizations.

## DATA VISUALIZATIONS
See [GitHub documentation](https://github.com/CityOfPhiladelphia/campaign-finance-data-cleanup) for further information about this dataset.

## REMOVING DUPLICATES
The inclusion of duplicate transactions (generally due to amendments) would significantly distort any analysis of this data. With over 250,000 rows of data in a single YTD file, manually identifying and removing these duplicate amendments is an onerous and unrealistic process. We seek a tech solution to automatically identify and remove duplicates from the dataset.

The steps below outline a possible manual process for removing duplicates due to amendments. The most important field for identifying duplicates is the SubDate (column V). Following the sorting steps below will align most of the recent reports with their respective prior amendments.

1. Sort by Filename
2. Then by DocType
3. Then by EntityName
4. Then by Date
5. Then by SubDate
6. After the sorting steps above, you will see transactions grouped with their amendments. Ignore Columns C (Cycle), U (Amended) and T (Description). Generally, if everything in the remaining columns for a group of transactions is identical except for the SubDate (when the report was submitted) then this indicates that those rows are duplicates and, by keeping only the transaction with the most recent submission date and removing the others, you have dealt with the duplicates.

_Example_: In the table below, the duplicate rows are marked:

| FilerName  | Year | EntityName | Date | Amount | Amended | SubDate | Dupe? |
| ------------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Friends of X  | 2011 | Committee to Elect Jane Doe | 2/23/2011 | 1000 | N | 5/4/2011 | Y |
| Friends of X  | 2011 | Committee to Elect Jane Doe | 2/23/2011 | 1000 | Y | 5/6/2011 | N |
| Candidate Y | 2011 | Contributor Z | 3/9/3011 | 175 | N | 4/3/2011 | Y |
| Candidate Y | 2011 | Contributor Z | 3/9/3011 | 175 | N | 4/4/2011 | Y |
| Candidate Y | 2011 | Contributor Z | 3/9/3011 | 175 | Y | 4/6/2011 | N |
| Candidate Y | 2011 | Friends of John Public | 3/12/2011 | 100 | Y | 4/6/2011 | N |
| Candidate Y | 2011 | Hackers Union | 3/15/2011 | 500 | Y | 4/6/2011 | N |

A technical solution for removing duplicates would yield the following result:

| FilerName  | Year | EntityName | Date | Amount | Amended | SubDate | Dupe? |
| ------------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Friends of X  | 2011 | Committee to Elect Jane Doe | 2/23/2011 | 1000 | Y | 5/6/2011 | N |
| Candidate Y | 2011 | Contributor Z | 3/9/3011 | 175 | Y | 4/6/2011 | N |
| Candidate Y | 2011 | Friends of John Public | 3/12/2011 | 100 | Y | 4/6/2011 | N |
| Candidate Y | 2011 | Hackers Union | 3/15/2011 | 500 | Y | 4/6/2011 | N |