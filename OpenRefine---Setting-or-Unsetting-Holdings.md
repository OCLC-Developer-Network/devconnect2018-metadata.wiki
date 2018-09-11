## Getting the Python authentication library installed

1. Install Jython and make sure it is part of your path
2. Clone the repository for the OCLC Python authentication library
git clone https://github.com/OCLC-Developer-Network/oclc-auth-python.git
3. Install the library
sudo jython setup.py install
4. Install requests
sudo jython pip install requests

This should add the authentication library and the requests python library to the jython site-packages folder and make them available to use.

## Get an Access Token

```
import sys
sys.path.append('/path_to/jython2.7.0/Lib/site-packages')

import requests
from authliboclc import wskey, user

key = '{clientID}'
secret = '{secret}'
principal_id = '{principalID}'
principal_idns = '{principalIDNS}'
authenticating_institution_id = '128807'

request_url = 'https://worldcat.org/bib/data/' + value

my_wskey = wskey.Wskey(
    key=key,
    secret=secret,
    options=None)

my_user = user.User(
    authenticating_institution_id=authenticating_institution_id,
    principal_id=principal_id,
    principal_idns=principal_idns
)

authorization_header = my_wskey.get_hmac_signature(
    method='GET',
    request_url=request_url,
    options={
        'user': my_user,
        'auth_params': None}
)
```

## Making the API Call

```
headers={'Authorization': authorization_header, 'Accept': 'application/json'}
try:
r = get(request_url, headers=headers)
r.raise_for_status()
print(r.text)
except requests.exceptions.HTTPError as err:
    print err
    sys.exit(1)
```

## Parsing the response
There are two options for parsing the response. 
* output response as a column of data and then manipulate that data
* parse the response using Jython code

### Output the response as a column of data
```
data = r.json()`
print(data['entry'])`
```

### Parse the response using Jython

```
some python code

```