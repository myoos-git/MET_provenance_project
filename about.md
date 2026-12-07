# Objects Investigated


### Seated Couple- Dogon artist


![Dogon Seated Couple](seated_couple.jpg)
*A highlighted object within the collection which notably has a creation date ranging from 18th- early 19th century*


![Dogon Seated Couple Provenance Record Example](Seated_couple_provenance_record.png)
*Note this record has no date for the first provenance record with makes the record 'incomplete'*

The Metropolitian Museum of Art is considered an encylopedic museum, however, the provenance within the African art collections is notably lacking with large gaps between the creation date and the first date listed in the provenance. 

### 

![Provenance Gaps Min and Max](Provenance_gaps.png)

Object id in API data and object number are different [312427](https://www.metmuseum.org/art/collection/search/312427) , [312428](https://www.metmuseum.org/art/collection/search/312428) , [312380](https://www.metmuseum.org/art/collection/search/312380). The first two objects with complete provenance data are a set and will follow the same provenance path. 


```python
print(df.describe().round(2).to_markdown())
```

(`to_markdown()` needs the `tabulate` package: `conda install tabulate`.)


---

Next: [Code Examples →](embedding-code.md)
