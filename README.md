# MET provenance gaps and actors of African Art Objects


by Megan Yoos


![African Art Installation in Michael C. Rockefeller Wing](MCR.jpg)
*Photo by Bridgit Beyer © The Metropolitan Museum of Art*

In 2021, the New York Times reported on the Metropolitian Museum of Art's repatriation of two [Benin Bronzes](https://www.nytimes.com/2021/06/09/arts/design/met-museum-benin-bronzes-nigeria.html) and the institutions hesitance to return similar objects. The MET has 74 instances of '[taken](https://www.metmuseum.org/art/collection/search?searchField=provenance&department=The+Michael+C.+Rockefeller+Wing&geolocation=Africa&q=taken)' in provenance records of African Art in the Michael C. Rockefeller wing. The first 5 results are all currently on display. Many of these taken objects are associated with [British occupation of Benin](https://www.britishmuseum.org/about-us/british-museum-story/contested-objects-collection/benin-bronzes) during the scramble for Africa in the late 19th century. Below I investigate the need for provenance research to be prioritized and expanded further to support the needs to address inconsistencies and relational growth with the communities in which the objects originate. 

![Benin Removed Label](Benin_Removed.JPG)
*Photo taken December 4th, 2026. Note label states removed not taken within the exhibit*


![Benin Court Art](Benin_Court_Art.jpg) 
*Photo taken December 4th, 2026 of Benin Court Art wall label addressing repatriation and relationship with Digital Benin Database*

The Michael C. Rockefeller wing features a large donated collection of Arts of Africa, Oceania, and the Americas. These categories are associated in the traditional art history education but are also notably one of two categories in which the wing represents the culture rather than the cultures themselves within the API. The MET's API also notably lacks [provenance](https://www.objectsofaffectioncollection.com/studies/the-museum-with-the-best-provenance-in-the-world-and-the-sentence-it-cannot-file) as a category to query. However, provenance is available to search on the collections website. 

Many records within the African art collection have little information, gaps between the first instance of provenance and the creation date, and nonspecific provenance dates. Multiple barriers to accessing the provenance information reflect the challenges of exploring the data in a large scale meaningful way. Due to this factor my project reflects a sample of the complete collection and could benefit from a larger sampling in the future. 


The [Collection Management Policy of MET](https://cdn.sanity.io/files/cctd4ker/production/000f5c7763ee42ddeb9f349d97282a8a528f4951.pdf) states in criteria 5 of deaccessioning that if "The Museum is ordered to return an object to its original and rightful owner by a court of law; the Museum determines that another entity is the rightful owner of the object; or the Museum determines that the return of the object is in the best interest of the Museum." The MET had a recent (2025) [siezure of artworks](https://www.nytimes.com/2025/03/18/arts/design/met-museum-provenance-research-lucian-simmons.html) by the Manhattan district attorney with 74 objects taken. While the MET is cooperative in investigations of art crime it is alarming that the institution was unaware of the objects suspicious origins. The MET introduced its first [head of provenance](https://www.nytimes.com/2024/03/22/arts/met-museum-first-provenance-research-head.html) position in 2024, just a year prior to the siezure of artworks. The team responsible for 1.5 million objects over 5,000 is currently inadequate to handle the task neccesary to process these provenance records.  


## Process Disclaimers

I had originally planned to utilize the MET's API which has 56 columns of information, however, notably lacks provenance as a category. To troubleshoot this issue, I applied webscraping individual pages in order to obtain provenance records from JSON embedded into HTML. Due to the lack of automation available for the webscraping, I had collected a sample of 210 records between the 19th and 20th centuries on the default 'relavance' sort through their web facing collection search. Further research could include a larger sample since 2,815 objects are within the time frame of creation and from Africa.

The MET API groups objects by Department and notably the African Art falls under the Michael C. Rockefeller Wing which includes Africa, Oceania, and the Americas. This is notably the only category named after a wing rather than the region and is also difficult to then locate items as a filter would need to include 56 countries within the continent. 


## Context and Methodology

This home page links to two other Markdown files in the repo. Click them to see linking in action:

- [Objects Investigated](about.md)
- [Actors of Provenance](Actors.md)
- [Notebook](embedding-code.md)
- [Maps of Africa](Maps_of_Africa.md)
- [Bibliography](sources.md)

Next: [Objects Investigated→](about.md)



