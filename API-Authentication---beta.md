## Authentication

Return to the [API Overview](API-Overview---beta)

The DMPTool uses Oauth2 for authentication and supports both the `client_credentials` and `authorization_code` grant types. In OAuth workflows, you pass your API credentials to the DMPTool to acquire an access token. The access token is then used to interact with the API.

### Standard Access

To acquire an access token for _standard_ access you must send a request as follows:

<img src="https://github.com/CDLUC3/dmptool/blob/main/docs/screenshots/oauth_creds.png" alt="screenshot of OAuth client credentials workflow" width="700"/>

To retrieve an access token in the _standard_ scenario you must specify `grant_type=client_credentials` and provide your `client_id` and `client_secret`. For example:
```shell
curl -v http://localhost:3000/oauth/token \
  -X POST \
  -H "Accept: application/json"
  -d "grant_type=client_credentials&client_id=12345&client_secret=ABCDEFG"
```

### Protected Access

To acquire an access token for a specific user (_protected_ access) the user must first authorize the request. Once the user has authorized the request, you can then retrieve an access token that will allow you to access their data:

<img src="https://github.com/CDLUC3/dmptool/blob/main/docs/screenshots/oauth.png" alt="screenshot of OAuth user authorization workflow" width="700"/>

To retrieve an authorization code in the _protected_ scenario you must specify `grant_type=authorization_code` and provide your `client_id`, `redirect_uri` and `scope(s)` you want access to. For example:
``` shell
curl -v http://localhost:3000/oauth/authorize?client_id=12345&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Foauth2%2Fcallback&response_type=code&scope=read_dmps
```
Note that the `redirect_uri` MUST match one of the redirect URIs you have defined on the 'Developer Tools' section of your DMPTool user profile. This value should also be properly escaped (see above).

---

Assuming the request was valid, the following sequence of events occurs:

1st, the user will be sent to the sign in page (if they are already signed in on a different browser tab/window then this step is skipped).

2nd, the user will be presented with a page detailing the list of data you have requested access to (based on the `scope(s)` you specified in the request (e.g. "read and download your DMPs"). The page allows the user to either approve or deny the request.

3rd, after the user has made their decision a call is made to the `redirect_uri` you specified in the request. If the user approved your access, then an authorization code is returned. For example `https://localhost:3001/oauth2/callback?code=MY_AUTHORIZATION_CODE`

Note that access tokens acquired via this method are short-lived (expire in 2 hours by default).

### Authorization Code

The `authorization_code` grant type allows a client to request authorization from a User to access data on their behalf. The client, via some mechanism in their system (e.g. a button in the UI), sends this API a request for an authorization code. 

Notes: 
- For this process to work the ApiClient must have a callback URL defined within their own system. An authorization code gets sent to this callback URL after the User has signed in and authorized the request.
- Specific 'scopes' must be provided along with the request. The ApiClient must have permission to use these scopes and the client should specify ALL scopes they intend to use. The user will be presented with the list of scopes to help them identify exactly what the ApiClient will be given access to

Example request for user authorization: 
`http://localhost:3000/oauth/authorize?client_id=12345&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Foauth2%2Fcallback&response_type=code&scope=read_dmps`

Assuming the request was valid, the following sequence of events occurs:

First, the user will be sent to a Doorkeeper specific version of the sign in page (if they are already signed in on a different browser tab/window then this screen is skipped).

Second, the user will be presented with a page outlining the specific scopes the ApiClient would like to access and two buttons, one that allows them to authorize the request and the other that lets them deny the request.

Third, once the user has made their decision a call is made to the specified `redirect_uri` with the authorization code. For example `https://localhost:3001/oauth2/callback?code=MY_AUTHORIZATION_CODE`

If your `redirect_uri` received an access token, you can then use it to fetch an access token. For example:
```shell
curl -v http://localhost:3000/oauth/token \
  -X POST \
  -H "Accept: application/json"
  -d "grant_type=authorization_code&client_id=12345&client_secret=ABCDEFG&code=MY_AUTHORIZATION_CODE&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Foauth2%2Fcallback"
```

Note that you must pass the `redirect_uri` again in this 2nd call and it must match the one used when retrieving the authorization code.

The access tokens received in this scenario are long lived and can be stored within your system if you intend to interact with the DMPTool API for an extended period of time. This prevents the user from having to sign in/authorize access every time you need to make an API request.
