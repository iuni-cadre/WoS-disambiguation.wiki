Welcome to the WoS-disambiguation wiki!

# Data
- /gpfs/sciencegenome/WoSjson2019/WoSedges/citeEdges.csv.gz

# Bemchmark Data
- /gpfs/sciencegenome/WoS-disambiguation/disambiguationBenchmarkLabels.csv
It contains mappings among Vincent's ground truth, MAG, and Semantic Scholar's paper, author ids. For corresponding versions of MAG and WoS, please use 
/gpfs/sciencegenome/WoSjson2019/ and /gpfs/sciencegenome/mag-2020-09-01/
-  /N/project/rcsc/shared_space/testYan30/

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| WoSid                	| WoS Paper ID|
| MAGids                | MAGid for recorresponding WoS paper, might have multiple matches|
| authorids       	| MAG authorIDs for recorresponding CORD-19 paper, delaminated list|
| authorOrders       	| MAG author orders for recorresponding authors (matched with authorids, affiliationids), delaminated list|
| affiliationids       	| MAG affiliationIDs for recorresponding CORD-19 paper, one for each author, delaminated list|
| affiliationNames     	| MAG affiliationNames for recorresponding CORD-19 paper, one for each author, delaminated list|
| GRIDids       	| GRIDids for recorresponding MAG affiliation, delaminated list|
| SSdois         	| doi from Semantic Scholar, might have multiple matches|
| SSauthorNameList     	| Semantic Scholar author names, delaminated list|
| SSauthorIDList        | Semantic Scholar author ids, ordered, , delaminated list|
| SSrefList        	| Semantic Scholar references |
| ID_researcher       	| Ground truth author id from Vincent's data ,delaminated list |        
| Author_name       	| Author names from Vincent's data, delaminated list |  
| Author_order       	| Author orders from Vincent's data, (matched with ID_researcher, Author_name,  might have missing authors for each paper), delaminated list |  



# Database
- data/wos-citation.db
   - table name: data
      - columns: citing (WoS UID), cited (WoS UID)
- [data/wos-author-name-disambiguation-data.db](https://github.com/iuni-cadre/WoS-disambiguation/wiki/SQL-database-for-author-name-disambiguation)

# Web of Science Schema
https://github.com/iuni-cadre/DataPipelineAndProvenanceForCADRE/blob/master/wosParseYan/WOS_TabDelimitedFields.csv