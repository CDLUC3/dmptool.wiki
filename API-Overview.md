The DMPTool API provides two types of access: _standard_ and _protected_. These two modes provide us with the flexibility to accommodate several different use cases:
- Standard Access (aka OAuth Client Credential Grant):
  - A user wanting to access their own data
  - An organizational administrator wanting to access their user's data
- Protected Access (aka OAuth Authorization Code Grant):
  - An external system wanting to access data on behalf of a user

All access types require you to authenticate using your API keys and then using the supplied access token to communicate with the API. See below to learn more about acquiring your API keys.

The _protected_ access type involves acquiring a user's authorization via OAuth2 to acquire an access token which can then be stored and used to access that user's data.

# Table of Contents
1. [API Keys](#getting-an-api-key)
2. [Authentication](API-Authentication---beta)
3. [Fetching the list DMP templates](API-Template-List--beta)
4. [Fetching the list of DMPs](API-DMP-List--beta)
5. [Fetching or downloading a single DMP](API-Fetch-DMP--beta)
6. [Editing a DMP - est. Fall 2021](API-Edit-DMP--beta)
7. [Creating a DMP - est. Summer 2021](API-Create-DMP---beta)
8. [API Errors](API-errors---beta)
9. [Pagination](API-Pagination---beta)
10. [Notifications when DMPs change - est. Summer 2021](API-Subscriptions--beta)
11. [Further Reading](#further-reading)

## Getting an API key

API Keys can be acquired via the _Developer Tools_ tab on your user profile page. To set them up, [sign in to the DMPTool](https://dmptool.org) (or create an account), then click on your user name in the upper right hand of the menu bar. On the _Developer Tools_ tab, fill out the form based on the type of access you require: standard (just fill out the top section), protected (fill out both sections)

<img src="https://github.com/CDLUC3/dmptool/blob/main/docs/screenshots/developer_tools.png" alt="screenshot of developer tools tab" width="700"/>

Once you have filled out the form and saved your changes, the DMPTool will generate a `client_id` and `client_secret` for you to use when accessing the API.

<img src="https://github.com/CDLUC3/dmptool/blob/main/docs/screenshots/api_credentials.png" alt="screenshot of api credentials" width="700"/>

If you want to access _protected_ user data, then you must fill out the second section. 
- The `application` name helps us identify your system and will be displayed on the OAuth authorization screen the user sees when they are asked to authorize your system to access their data (e.g., if you use 'example.org' as the application name, the user would see "Example.org would like to read and download your DMPs")
- We require that you specify at least one redirect URI, which should point to an OAuth2 compliant endpoint within your system. The DMPTool will send an authorization code to this endpoint as part of the OAuth workflow (see the API Authentication section for full details). 
- If you would like to receive notifications when a DMP you subscribe to has changed (new version), then please enter a callback URI (and HTTP method) that we can send the updated DMP metadata to. See the [subscriptions section](API-Subscriptions--beta)

## Further Reading

If you'd like your system to gain access to _protected_ data and are new to OAuth. You may find the following articles useful:

- [General overview of how OAuth works](https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc)
- [Overview of the different OAuth grant types. DMPTool uses the Client Credentials and Authorization Code grant types](https://alexbilbie.com/guide-to-oauth-2-grants/)