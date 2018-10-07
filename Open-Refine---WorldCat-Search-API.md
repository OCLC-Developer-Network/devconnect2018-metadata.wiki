## Find Alternative ISBNs
### Load data

Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Fetch data from WorldCat

Add a column that fetches data based on the ISBN column in the dataset. On the column in the “sheet,” that is the ISBN. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column ISBNFetch and input the following:

`"http://www.worldcat.org/webservices/catalog/search/sru?wskey={myAPIKey}&query=srw.bn=" + value + "&recordSchema=info%3Asrw%2Fschema%2F1%2Fdc&frbrGrouping=off"`

Then click “OK.” Wait while OpenRefine makes the API calls and adds a new column with the API responses for each request.

### Parse the data returned to get ISBNs

* look in each record in the result set for all the ISBN values, and
* create a list of unique ISBNs that are related to the one I passed in my query.

In OpenRefine, this means adding a column based on my “ISBNFetch” column data. Use the dropdown on the “ISBNFetch” column to “Edit Column -> Add column based on this column” and use the following expression:

`join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<dc:identifier>")[2].partition("</dc:identifier>")[0])), ",")`

## Get matching OCLC Numbers

### Load data

Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Fetch Data from WorldCat

Add a column that fetches data based on the ISBN column in the dataset. On the column in the “sheet,” that is the ISBN. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column ISBNFetch and input the following:

`"http://www.worldcat.org/webservices/catalog/search/sru?wskey={myAPIKey}&query=srw.bn=" + value + "&recordSchema=info%3Asrw%2Fschema%2F1%2Fdc&frbrGrouping=off"`

### Parse the Data returned

On the column with the fetched data, “Edit Column -> Add column based on this column.” Name it "OCLC Numbers" Add the following expression get all the unique OCLC Numbers in the results

`join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms:recordIdentifier>")[0])), ",")`

On the column with the fetched data, “Edit Column -> Add column based on this column.” Name it "Count of OCLC Numbers". Add the following expression to count the number of OCLC Numbers

`uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms:recordIdentifier>")[0])).length()`

## Find If a given library holds and ISBN
### Load data

Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Fetch data from WorldCat

Add a column that fetches data based on the ISBN column in the dataset. On the column in the “sheet,” that is the ISBN. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column ISBNHoldingFetch and input the following:

`"http://www.worldcat.org/webservices/catalog/search/sru?wskey={myAPIKey}&query=srw.bn=" + value + +AND+srw.li=OCPSB"&recordSchema=info%3Asrw%2Fschema%2F1%2Fdc&frbrGrouping=off"`

Then click “OK.” Wait while OpenRefine makes the API calls and adds a new column with the API responses for each request. (This checks for holdings of the Sandbox Institution symbol OCPSB. Replace this with the OCLC Symbol of the library whose holding should be checked.)

### Parse the Data returned

On the column with the fetched data, “Edit Column -> Add column based on this column.” Name it "OCLC Number Holding Set" Add the following expression get all the unique OCLC Numbers in the results. This will be blank if no holdings are set on any record with the specified ISBN

`join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms:recordIdentifier>")[0])), ",")`

