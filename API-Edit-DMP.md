[API Overview](API-Overview)

## Adding Related Identifiers (publications, datasets, etc.) to a DMP

You can attach related identifiers to a user's DMP using the protected access (aka grant_type=authorization_code) see the [authentication section](API-Authentication) for details.

Example request:
```shell
curl -v http://localhost:3000/api/v2/related_identifiers \
  -H "Accept: application/json" \
  -H "Authorization: Bearer USERS_ACCESS_TOKEN"
```

The request body should follow the following format (Note that ALL fields are required):
- `dmp_id` the identifier for the DMP you want to attach the related identifiers to. This can be either the API v2 endpoint to fetch the DMP or the DMP ID if available (e.g. `https://dmptool.org/api/v2/plans/123` or `https://doi.org/10.123/654yxe.532`). Note that if you have previously fetched the DMP's JSON, the preferred `dmp_id` would have been part of the JSON response.
- `dmproadmap_related_identifier` an array of related identifiers you want to attach to the DMP
  - `descriptor` should be one of the relationTypes for relatedIdentifiers defined in the [DataCite metadata schema](https://schema.datacite.org/meta/kernel-4.4/doc/DataCite-MetadataKernel_v4.4.pdf). We require these values to use camel-case to follow the patterns outlined elsewhere in the [RDA common metadata standard for DMPs v1.x](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/tree/master/examples/JSON/JSON-schema), so please convert the DataCite values (e.g. `IsSupplementTo` becomes `is_supplement_to`.
  - `type` should be one of the relatedIdentifierType from the [DataCite metadata schema](https://schema.datacite.org/meta/kernel-4.4/doc/DataCite-MetadataKernel_v4.4.pdf)
  - `identifier` is the the value of the identifier

For example:
```json
{
  "dmp": {
    "dmp_id": { "type": "url", "identifier": "https://dmptool.org/api/v2/plans/123" },
    "dmproadmap_related_identifiers": [
      { "descriptor": "is_referenced_by", "type": "doi", "identifier": "https://doi.org/10.987/999zzz" },
      { "descriptor": "is_supplement_to", "type": "doi", "identifier": "https://doi.org/10.123/123abc.45de" },
      { "descriptor": "is_cited_by", "type": "url", "identifier": "https://example.com/path/to/document" }, 
    ]
  }
}
```

If the request is successful you will receive an HTTP 201 status code along with the full JSON metadata for the DMP. See an example of the JSON on the [Fetch DMP page](https://github.com/CDLUC3/dmptool/wiki/API-Fetch-DMP)

If you do not receive a 201 status then please refer to the [API Errors page](https://github.com/CDLUC3/dmptool/wiki/API-errors) and the specific error messages contained within the response body.