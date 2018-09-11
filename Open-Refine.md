## Find Alternative ISBNs
### Load spreadsheet data

Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Fetch data from WorldCat

For each ISBN in the spreadsheet, we need to:

* make a call to WorldCat Search API;
* find all the records with this ISBN present, irrespective of FRBR grouping (i.e., don’t de-duplicate); and
* get the results back in Dublin Core format (this format will be easier than MARC to deal with in OpenRefine).

To do this, add a column that fetches data based on the ISBN column in the dataset. On the column in the “sheet,” that is the ISBN. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column ISBNFetch and input the following:

`"http://www.worldcat.org/webservices/catalog/search/sru?wskey={myAPIKey}&query=srw.bn=" + value + "&recordSchema=info%3Asrw%2Fschema%2F1%2Fdc&frbrGrouping=off"`

Then click “OK.” Wait while OpenRefine makes the API calls and adds a new column with the API responses for each request.

### Parse the data returned to get ISBNs

* look in each record in the result set for all the ISBN values, and
* create a list of unique ISBNs that are related to the one I passed in my query.

In OpenRefine, this means adding a column based on my “ISBNFetch” column data. Use the dropdown on the “ISBNFetch” column to “Edit Column -> Add column based on this column” and use the following expression:

`join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<dc:identifier>")[2].partition("</dc:identifier>")[0])), ",")`

## Get matching OCLC Numbers

### Load spreadsheet data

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

## Get Current OCLC Numbers

### Load spreadsheet data
Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Get an Access Token

1. Go to the OCLC API Explorer page for OAuth, ClientCredentialGrant GetToken.
2. Choose “Use my credentials.”
3. Enter your WSKey, secret, principal ID, and principal ID namespace (IDNS). 
(You can find out more about how to get a principal ID and principal IDNS by reading the User Level Authentication and Authorization page.)
4. For the prompted URL, fill in the following:
  * authenticatingInstitutionID: your library’s registry ID
  * contextInstitutionID: your library’s registry ID
  * scopes: WorldCatMetadataAPI (the ID(s) for the service you want to access)
5. Click the “Send the Request” button. 
6. Look at the JSON response, and find the value labeled “access_token.” This will look something like: tk_ruQqgWU2PZsBdkMTq2Po73PCvYxWybJgzlIR.

### Make Request to WorldCat Metadata API

Add a column that fetches data based on the OCLC Number column in the dataset. On the column in the “sheet,” that is the OCLCNumber. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column OCLCNumberFetch and input the following:

`“https://worldcat.org/bib/checkcontrolnumbers?oclcNumbers=” + value`

Put your Access Token in the “Authorization” header field.
Put the value "application/json" in the "Accept" header field.

This will return a response that looks like the following:
```
{
  "entry": [
    {
      "requestedOclcNumber": "2416076",
      "currentOclcNumber": "24991049",
      "httpStatusCode": "HTTP 200 OK",
      "id": "http://worldcat.org/oclc/24991049",
      "institution": "OCPSB"
    }
  ],
  "startIndex": 1,
  "totalResults": 1,
  "itemsPerPage": 1
}
```

### Parse the Data Returned

Add a new column named "Current OCLC Number". The contents of this column will be based on parsing the data in the fetched response. The following snippet parses the data.

`value.parseJson().entry[0].currentOclcNumber`

## Checking if Holdings are Set

### Load spreadsheet data
Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In this case, use the sample CSV data in the repository. OpenRefine will offer a preview of the data.

If you like what you see, use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Get an Access Token
1. Go to the OCLC API Explorer page for OAuth, ClientCredentialGrant GetToken.
2. Choose “Use my credentials.”
3. Enter your WSKey, secret, principal ID, and principal ID namespace (IDNS). 
(You can find out more about how to get a principal ID and principal IDNS by reading the User Level Authentication and Authorization page.)
4. For the prompted URL, fill in the following:
  * authenticatingInstitutionID: your library’s registry ID
  * contextInstitutionID: your library’s registry ID
  * scopes: WorldCatMetadataAPI (the ID(s) for the service you want to access)
5. Click the “Send the Request” button. 
6. Look at the JSON response, and find the value labeled “access_token.” This will look something like: tk_ruQqgWU2PZsBdkMTq2Po73PCvYxWybJgzlIR.

### Fetch Data from WorldCat
“Add a column by fetching URLs” and use the following snippet to create the requests:

`“https://worldcat.org/ih/checkholdings?oclcNumber=”+ value`

The response will look like
```
{
  "requestedOclcNumber": "2416076",
  "currentOclcNumber": "24991049",
  "isHoldingSet": false,
  "id": "http://worldcat.org/oclc/24991049",
  "institution": "OCPSB"
}
```

### Parse the Data Returned
Based on the response data column, add a new column, named "Holding set?" with the following snippet to parse the data.

`value.parseJson().entry[0].isHoldingSet`

## Setting/Unsetting Holdings

## Other Resources

https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language