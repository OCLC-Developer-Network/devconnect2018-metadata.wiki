## Get Current OCLC Numbers

### Load data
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

`"https://worldcat.org/bib/checkcontrolnumbers?oclcNumbers=" + value`

Put the word "Bearer" and your Access Token in the “Authorization” header field. Example:

`Bearer tk_ruQqgWU2PZsBdkMTq2Po73PCvYxWybJgzlIR`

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

### Load data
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
Add a column that fetches data based on the OCLC Number column in the dataset. On the column in the “sheet,” that is the OCLCNumber. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.” and use the following snippet to create the requests:

`"https://worldcat.org/ih/checkholdings?oclcNumber="+ value`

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

`value.parseJson().isHoldingSet`
