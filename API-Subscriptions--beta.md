
The DMPTool subscription function only applies to _protected_ access scenarios (see the [Authentication section](API-Authentication--beta) for a description of the different access methods).

When you create a DMP on behalf of a user, the DMPTool will record you as a subscriber to changes on that DMP. When the DMP is modified we will send an HTTP post/put/patch request to the callback URI you have specified on the "Developer Tools" tab of your user profile page. The request body will contain the same output you would receive when calling the [Fetch DMP API endpoint](API-Fetch-DMP---beta).

The subscription workflow only begins under the following circumstances:
- The DMP is "published" and is assigned a DMP ID (e.g. http://doi.org/10.1234/AB12CD.34). This is only applicable if you created the initial DMP via the API.
- Changes have been made to a "published" DMP (one that has been assigned a DMP ID). This is only applicable if you created the initial DMP or have downloaded a version of the DMPs PDF via the API.
