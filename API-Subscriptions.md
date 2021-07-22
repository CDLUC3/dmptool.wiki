[API Overview](API-Overview)

**Anticipated release for this feature - Summer 2021**

The DMPTool subscription function only applies to DMPs that you have created via the API or those you have edited through _protected_ access scenarios (see the [Authentication section](API-Authentication) for a description of the different access methods).

When you create a DMP on behalf of a user or download a user's PDF, the DMPTool will record you as a subscriber to changes made to that DMP. When the DMP is modified we will send an HTTP post/put/patch request to the callback URI you have specified on the "Developer Tools" tab of your user profile page. The request body will contain the same output you would receive when calling the [Fetch DMP API endpoint](API-Fetch-DMP).

The subscription workflow only begins under the following circumstances:
- If you created the DMP via this API - When the DMP is "published" (assigned a DMP ID (e.g. http://doi.org/10.1234/AB12CD.34)).
- If you created DMP or downloaded the PDF - When changes have been made to the DMP (only after it has been assigned a DMP ID)
