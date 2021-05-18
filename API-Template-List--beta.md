Return to the [API Overview](API-Overview---beta)

Every DMP generated within the DMPTool is based on a template. You can retrieve the names, descriptions, organizational affiliation and the identifier of all published templates through this API endpoint. 

The most common use case scenario for this would be in integrations that will be creating DMPs via the API. For example you could provide the user with a select list of available templates and then pass their selection along to the [create DMP API endpoint](API-Create-DMP---beta).

This feature requires _standard_ access (see the [API Authentication section](API-Authentication---beta) for more details). Once you have acquired your access token, you can send the following request to the DMPTool API:
```shell
curl -v http://localhost:3000/api/v2/templates \
  -H "Accept: application/json" \
  -H "Authorization: Bearer MY_ACCESS_TOKEN"
```

If the request was successful you will receive an `HTTP 200 ok` and the following JSON response:
```json
{
 "application": "dmptool-dev",
 "api_version": 2,
 "source": "GET /api/v2/templates",
 "time": "2021-04-16T11:44:09-07:00",
 "caller": "your_email OR your_application_name",
 "code": 200,
 "message": "OK",
 "page": 1,
 "per_page": 20,
 "total_items": 38,
 "next": "/api/v2/templates?page=2&per_page=20",
 "items": [
   {  
     "dmp_template": {
       "title": "Example Template",
       "description": "A brief description of what this template should be used for",
       "version": 3,
       "created": "2018-02-13T07:18:08Z",
       "modified": "2020-07-07T20:22:21Z",
       "affiliation": {
         "name": "Example Funding Organization",
         "abbreviation": "EFO",
         "affiliation_id": { "type": "ror", "identifier": "https://ror.org/abcd123xyz" }
       },
       "template_id": { "type": "other", "identifier": "123" }
     }
   }
 ]
}
```

Note that the above example only shows a single template record. An actual response would contain the a number of template records as specified by the `per_page` attribute. Please refer to the [section on API pagination](API-Pagination---beta) for more information.

For examples of error response that you may receive, please see the [section on API Errors](API-Errors---beta)