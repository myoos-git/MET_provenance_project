# Notebook



**[Open the example notebook →](notebook/notebooks/index.html?path=met_provenance_data.ipynb)**


<iframe src="notebook/notebooks/index.html?path=met_provenance_data.ipynb" width="100%" height="600" style="border: 1px solid #ccc;"></iframe>

*This is the my notebook for this project*

My notebook for this project is extensive in regular expressions that caveate the challenges of extracting webscraped data vs utilizing the API data. My original proposal for the project assumed that provenance would be a catagory within the MET's API however, I soon realized I needed to webscrape the data from the individual pages within the African art collection within my timeframe of investigation. I collected 210 pages of data with 9 pages that had glitched and showed no data despite their page having provenance data present.

In order to clean to data into proper format for query, the data was formatted into a dictionary then provenance was extracted and utilizig the split function divided by semicolons to create individual provenance records. Then the records went through a variety of if statements that presented in true and false if formatted with complete or incomplete data. Incomplete meant it lacked the format of organization/person of ownership, place, and date. Dates were formatted highly irregularly and also required regular expressions to present the available information in a readable format. The inconsistency presented an interesting investigation in itself of 'fuzzy reasons' for uncertainty with dates. 

Next: [Maps of Africa→](Maps_of_Africa.md)
