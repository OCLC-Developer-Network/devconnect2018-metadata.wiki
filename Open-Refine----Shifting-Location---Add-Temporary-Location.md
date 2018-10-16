## Add Temporary Location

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

### Making the API Call to Read the Copy

Now that you have an Access Token, you need to make a request to the WMS Collection Management API in order read the copy. Use the dropdown on the “barcode” column to “Edit Column -> Add column based on this column”. Name the column “Read Copy”. Set the Language Jython and use the following expression:

```
import sys
sys.path.append('/{path_to_jython}/jython2.7.0/Lib/site-packages')
import requests

request_url = 'https://circ.sd00.worldcat.org/LHR?q=barcode: ' + value
headers={'Authorization': “Bearer tk_123456789”, 'Content-Type': 'application/atom+json', 'Accept': 'application/atom+json'}
try:
	r = requests.get(request_url, headers=headers)
	r.raise_for_status()
	response_body = r.json()
	return response_body.entry[0]
except requests.exceptions.HTTPError as err:
	return “Read failed. ” + err.response.status_code
```

Make sure to substitute your own access token for the tk_123456789.

### Make the API Request to Update Copy

Another task that you might want to perform on a set of copies is adding a temporary location. Use the dropdown on the “Read Copy” column to “Edit Column -> Add column based on this column”. Name the column “Add Temporary Location”. Set the Language Jython and use the following expression:

```
import sys
sys.path.append('/{path_to_jython}/jython2.7.0/Lib/site-packages')
import requests
import json

request_url = cells["CopyURL"].value

headers={'Authorization': “Bearer tk_123456789”, 'Content-Type': 'application/atom+json', 'Accept': 'application/atom+json'} 

copy = json.loads(value)
copy['content']['holding'][0]['temporaryLocation'].append(cells['tempLocation'].value)
updated_copy = json.dumps(copy)

try:
	r = requests.put(request_url, headers=headers, data=updated_copy)
	r.raise_for_status()
	return “Copy successfully updated”
except requests.exceptions.HTTPError as err:
	return “Copy not updated. ” + err.response.status_code
```