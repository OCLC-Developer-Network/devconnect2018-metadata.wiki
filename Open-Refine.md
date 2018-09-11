## Find Alternative ISBNs
### Steps
1. Load data from spreadsheet format into OpenRefine.
2. Fetch related data from WorldCat.
3. Parse the data returned from WorldCat for each query into a comma separated list of related ISBNs.

### Loading my spreadsheet data

Once you’ve installed OpenRefine and have it running, start a new project by getting data. TSV, CSV, *SV, Excel (.xls and .xlsx), JSON, XML, RDF as XML, and Google Data documents are all supported. In my case, I used an Excel file on my local computer that I navigated to and selected. OpenRefine will offer a preview of the data.

If you like what you see, you can use the “Create Project” button to pull the data into OpenRefine to work with. Once the data is in OpenRefine, it should look a bit like a spreadsheet.

### Step 2: Fetching data from WorldCat

For each ISBN in my spreadsheet, I want to:

* make a call to WorldCat Search API;
* find all the records with this ISBN present, irrespective of FRBR grouping (i.e., don’t de-duplicate); and
* get the results back in Dublin Core format (this format will be easier than MARC to deal with in OpenRefine).

To do this, I need to add a column that fetches data based on the ISBN column in my dataset. On the column in my “sheet,” that is the ISBN. Use the dropdown to “Edit Column -> Add Column by Fetching URLs.”

Name the column ISBNFetch and input the following:

"http://www.worldcat.org/webservices/catalog/search/sru?wskey={myAPIKey}&query=srw.bn=" 
+ value + "&recordSchema=info%3Asrw%2Fschema%2F1%2Fdc&frbrGrouping=off"

Then click “OK.” You’ll need to wait while OpenRefine makes the API calls and adds a new column with the API responses for each request.

Step 3: Parsing the data returned to get ISBNs

Now that I’ve got the data back, I need to parse it and put it in a useful format in a column. This requires me to

* look in each record in the result set for all the ISBN values, and
* create a list of unique ISBNs that are related to the one I passed in my query.

In OpenRefine, this means adding a column based on my “ISBNFetch” column data. Use the dropdown on the “ISBNFetch” column to “Edit Column -> Add column based on this column” and use the following expression:

join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<dc:identifier>")[2].partition("</dc:identifier>")[0])), ",")

This code might look kind of scary, but it actually isn’t that complicated if you break it apart. So, let’s break this code down so it isn’t so scary. The inner most portion takes each <oclcdcs> element and extracts out the dc:identifier elements within.

forEach(value.split("<oclcdcs>"), v, v.partition("<dc:identifier>")[2].partition("</dc:identifier>")[0])

The next layer takes the result and removes all duplicates.

uniques(…)

The last bit joins together all the values into a comma separated list.

join(…, “,”)

https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language


## Get matching OCLC Numbers

### Load spreadsheet data

### Fetch Data from WorldCat

### Parse the Data returned

I can also extract the OCLC numbers using similar steps. Once again, I’m going to the “ISBNFetch” column and “Edit Column -> Add column based on this column.” I’m using a slightly different expression this time.

join(uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms:recordIdentifier>")[0])), ",")

Now I have a list of all the possible OCLC numbers for records that might match the ISBN. I can even return a count of these using the following expression:

forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms: recordIdentifier>")[0])

The key difference with this expression is that it takes each <oclcdcs> element and extracts out the oclcterms:recordIdentifier elements within.

I’m not interested in the actual number, but only how many matches exist, I can return a count with this expression:

uniques(forEach(value.split("<oclcdcs>"), v, v.partition("<oclcterms:recordIdentifier>")[2].partition("</oclcterms:recordIdentifier>")[0])).length()

## Get Current OCLC Numbers


### Load spreadsheet data

### Get an Access Token

How do you obtain a valid Access Token if you don’t know how to write code? The easiest way is by using OCLC’s API Explorer.

    Go to the DevNet page for OAuth, ClientCredentialGrant GetToken.
    Choose “Use my credentials.”
    Enter your WSKey, secret, principal ID, and principal ID namespace (IDNS).
    (You can find out more about how to get a principal ID and principal IDNS by reading the User Level Authentication and Authorization page.)
    For the prompted URL, fill in the following:
        authenticatingInstitutionID: your library’s registry ID
        contextInstitutionID: your library’s registry ID
        scopes: WorldCatMetadataAPI (the ID(s) for the service you want to access)
    Click the “Send the Request” button.
    Look at the JSON response, and find the value labeled “access_token.” This will look something like: tk_ruQqgWU2PZsBdkMTq2Po73PCvYxWybJgzlIR.

Now you’ve got a valid Access Token that is good for 20 minutes. You can use this token in OpenRefine by putting it in the “Authorization” field of your “Fetch by URL” operation.

### Make Request to WorldCat Metadata API

Now that you have an Access Token, you need to make a request to the WorldCat Metadata API in order to get the current OCLC numbers.

“https://worldcat.org/bib/checkcontrolnumbers?oclcNumbers=” + value

This is done by adding a column to Fetch by URL.

This will return a response that looks like the following:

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

### Parse the Data Returned

Now we want to add a new column named "Current OCLC Number". The contents of this column will be based on parsing the data in the fetched response. The following snippet parses the data.

value.parseJson().entry[0].currentOclcNumber

## Checking if Holdings are Set

### Get an Access Token

### Fetch Data from WorldCat

### Parse the Data Returned

“Add a column by fetching URLs” and use the following snippet to create the requests:

“https://worldcat.org/ih/checkholdings?oclcNumber=”+ value

Add a new column, named "Holding set?", based on parsing the data in the fetched response.

{
  "requestedOclcNumber": "2416076",
  "currentOclcNumber": "24991049",
  "isHoldingSet": false,
  "id": "http://worldcat.org/oclc/24991049",
  "institution": "OCPSB"
}

The following snippet parses the data.

value.parseJson().entry[0].isHoldingSet

This single API request actually returns both

    the current OCLC number in the field currentOclcNumber, and
    whether or not the library has holdings set in the field isHoldingSet.

Based on the data we can create a spreadsheet of current OCLC Numbers and whether or not holdings are set.

## Setting/Unsetting Holdings