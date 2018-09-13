## Install jython and make it part of your path. 

1. Download Jython 2.7x and install using 'standard' option (setuptools and pip will be installed)
  
  * on a Mac Jython is typically installed into your home directory
  
```
/Users/{username}
```

2. Add the jython2.7x\bin folder to your path
  
  * On a Mac open your .bash_profile file (stored in your home directory) and add
  
```
export PATH=/{path_to_jython}/jython2.7.0/bin:$PATH
```

3. Check to make sure it is working by opening the Terminal and entering

```
jython -m pip list
```

You should see a list of python modules which are currently installed

## Get Requests python module installed
1. Run the following in the command line
sudo jython pip install requests

## Get an Access Token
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

## Make a Request to WorldCat Metadata API To Set Holdings
1. Add a column that is based on the OCLC Number column in the dataset. 
2. On the column in the “sheet,” that is the OCLCNumber. Use the dropdown to “Edit Column -> Add column based on this column”. 
3. Name the column “Set Holding Request”. 
4. Set the Language Jython and use the following expression:

```
import sys
sys.path.append('/{path_to_jython}/jython2.7.0/Lib/site-packages')
import requests

request_url = 'https://worldcat.org/ih/data?oclcNumber=' + value

headers={'Authorization': “Bearer tk_123456789”, 'Accept': 'application/json'}

try:
    r = requests.post(request_url, headers=headers)
    r.raise_for_status()
    return “Holding successfully set”
except requests.exceptions.HTTPError as err:
    return “Holding not set. ” + err.response.status_code
```

## Making the API Call to Unset Holdings
1. Add a column that is based on the OCLC Number column in the dataset. 
2. On the column in the “sheet,” that is the OCLCNumber. Use the dropdown to “Edit Column -> Add column based on this column”. 
3. Name the column “Remove Holding Request”. 
4. Set the Language Jython and use the following expression:

```
import sys
sys.path.append('/{path_to_jython}/jython2.7.0/Lib/site-packages')
import requests

request_url = 'https://worldcat.org/ih/data?oclcNumber=' + value

headers={'Authorization': “Bearer tk_123456789”, 'Accept': 'application/json'}

try:
    r = requests.delete(request_url, headers=headers)
    r.raise_for_status()
    return “Holding successfully removed.”
except requests.exceptions.HTTPError as err:
    return “Holding not removed. ” + err.response.status_code
```
