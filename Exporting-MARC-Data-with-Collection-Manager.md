## Creating a Query Collection

### Find all the items that are in the "MAIN" branch and the shelving Location of "24 Hour Reserves"

1. Setup the [query collection](https://help.oclc.org/Metadata_Services/WorldShare_Collection_Manager/Choose_your_Collection_Manager_workflow/Query_collections/Create_a_query_collection/020Create_a_query_collection)
- li:OCPSB AND b8:24 hours
- make sure you're exporting LHRs not Bibs
- make sure you use MARC UTF-8 format
- Check how many records you're getting to see if it makes sense
2. Download the records
* Collection Manager -> My Files -> Downloads
* Secure Copy / SFTP
3. Use [custom script](https://github.com/OCLC-Developer-Network/devconnect2018-metadata/blob/master/extract_lhr_data.js) and/or MarcEdit to get a spreadsheet of data: accession number, OCLC Number, Branch, Shelving Location

### Find all the bibliographic records for ebooks held by Sandbox Institution

1. Setup the query collection]
- mt:bks AND x4:digital AND li:OCPSB
- make sure you're exporting Bibs
- use the MARCXML format
- Check how many records you're getting to see if it makes sense
2. Download the records
* Collection Manager -> My Files -> Downloads
* Secure Copy / SFTP
3. Use [custom script](https://github.com/OCLC-Developer-Network/devconnect2018-metadata/blob/master/extract_bib_data.js) and/or MarcEdit to get a spreadsheet of data: oclc number, title, isbns
