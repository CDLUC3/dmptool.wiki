[API Overview](API-Overview---beta)

The Access rules are the same as those described above for fetching the list of plans.

Note that the `dmproadmap_privacy` flag is included to inform the API client of whether or not an authorized request must be made to the associated `dmproadmap_links` -> `download` link. 

```shell
curl -v http://localhost:3000/api/v2/plans/123 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

```json
{
  "dmp": {
    "extensions": [
      {
        "uri": "https://github.com/DMPRoadmap/api-json-schema",
        "name": "dmproadmap"
      }
    ],
    "title": "Testing Tetieroa",
    "description": "<p>This is a test plan for the Tetieroa FAIR Island project. We are verifying that Research Outputs, Contributors, Funding and Grant maDMP features are working.</p>\r\n<p>UPDATED!</p>",
    "language": "eng",
    "created": "2021-01-19T22:43:24Z",
    "modified": "2021-04-15T20:40:26Z",
    "ethical_issues_exist": "no",
    "ethical_issues_description": "",
    "ethical_issues_report": "",
    "dmp_id": {
      "type": "doi",
      "identifier": "https://doi.org/10.48321/D1JS30"
    },
    "contact": {
      "name": "Brian Riles",
      "mbox": "brian.riley@ucop.edu",
      "affiliation": {
        "name": "University of California, Office of the President (UCOP)",
        "abbreviation": "UCOP",
        "affiliation_id": {
          "type": "ror",
          "identifier": "https://ror.org/00pjdza24"
        }
      },
      "contact_id": {
        "type": "orcid",
        "identifier": "https://orcid.org/0000-0001-9870-5882"
      }
    },
    "contributor": [
      {
        "name": "Brian Riley",
        "mbox": "brian.riley@ucop.edu",
        "role": [
          "http://credit.niso.org/contributor-roles/investigation"
        ],
        "affiliation": {
          "name": "University of California, Office of the President (UCOP)",
          "abbreviation": "UCOP",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/00pjdza24"
          }
        },
        "contributor_id": {
          "type": "orcid",
          "identifier": "https://orcid.org/0000-0001-9870-5882"
        }
      }
    ],
    "project": [
      {
        "title": "Testing Tetieroa",
        "description": "<p>This is a test plan for the Tetieroa FAIR Island project. We are verifying that Research Outputs, Contributors, Funding and Grant maDMP features are working.</p>\r\n<p>UPDATED!</p>",
        "start": "2021-02-19T00:00:00Z",
        "end": "2021-12-10T00:00:00Z",
        "funding": [
          {
            "name": "National Institutes of Health (NIH)",
            "funder_id": {
              "type": "fundref",
              "identifier": "https://doi.org/10.13039/100000002"
            },
            "funding_status": "planned",
            "dmproadmap_funding_opportunity_id": {
              "type": "other",
              "identifier": "12345"
            },
            "dmproadmap_funded_affiliations": [
              {
                "name": "Tetiaroa Society",
                "abbreviation": "TS"
              }
            ]
          }
        ]
      }
    ],
    "dataset": [
      {
        "type": "dataset",
        "title": "My first test dataset",
        "description": "<p>This is going to be great!!!</p>",
        "personal_data": "unknown",
        "sensitive_data": "yes",
        "issued": "2022-05-13T00:00:00Z",
        "preservation_statement": "<strong>Question:</strong> Which data are of long-term value and should be retained, shared, and/or preserved?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> What is the long-term preservation plan for the dataset?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> In which repository or archive will the data be held?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
        "security_and_privacy": [
          {
            "title": "Ethics & privacy",
            "description": [
              "<strong>Question:</strong> Will your project involve sensitive data? Examples include: <span style=\"font-weight: 400;\">traditional knowledge, archeological artifacts, endangered species, medical data, and human subject research.</span><br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you manage access and security?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you handle sensitive data. Make explicit mention of consent, confidentiality, anonymization and other ethical considerations, where appropriate.<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> Are any restrictions on data sharing required &ndash; for example to safeguard research participants or to gain appropriate intellectual property protection?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> Describe restrictions on data sharing required due to privacy or IP protection.&nbsp;<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>"
            ]
          },
          {
            "title": "Storage & security",
            "description": [
              "<strong>Question:</strong> Describe the planned quality assurance and back-up procedures, including security/storage and any use of encryption.<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you manage access and security?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>"
            ]
          }
        ],
        "data_quality_assurance": "<strong>Question:</strong> What data outputs will your research generate?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> How will the data be collected or created?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> What standards and methodologies will be utilized for data collection and management?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
        "dataset_id": {
          "type": "other",
          "identifier": "1"
        },
        "distribution": [
          {
            "title": "Anticipated distribution for My first test dataset",
            "byte_size": 60129542144,
            "data_access": "open",
            "host": {
              "title": "DRYAD",
              "description": "Dryad is an international repository of data underlying peer-reviewed scientific and medical literature, particularly data for which no specialized repository exists. The content is considered to be integral to the published research. All material in Dryad is associated with a scholarly publication",
              "url": "https://datadryad.org/stash",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/r3d100000044"
              }
            }
          },
          {
            "title": "Anticipated distribution for My first test dataset",
            "byte_size": 60129542144,
            "data_access": "open",
            "host": {
              "title": "Northern California Earthquake Data Center",
              "description": "The Northern California Earthquake Data Center (NCEDC) is a permanent archive and distribution center primarily for multiple types of digital data relating to earthquakes in central and northern California. The NCEDC is located at the Berkeley Seismological Laboratory, and has been accessible to users via the Internet since mid-1992. The NCEDC was formed as a joint project of the Berkeley Seismological Laboratory (BSL) and the U.S. Geological Survey (USGS) at Menlo Park in 1991, and current USGS funding is provided under a cooperative agreement for seismic network operations.",
              "url": "http://ncedc.org/",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/r3d100011679"
              }
            }
          }
        ],
        "metadata": [],
        "technical_resource": []
      },
      {
        "type": "software",
        "title": "A cool script",
        "description": "<p>script to process the data</p>",
        "personal_data": "unknown",
        "sensitive_data": "unknown",
        "issued": "2021-10-08T00:00:00Z",
        "preservation_statement": "<strong>Question:</strong> Which data are of long-term value and should be retained, shared, and/or preserved?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> What is the long-term preservation plan for the dataset?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> In which repository or archive will the data be held?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
        "security_and_privacy": [
          {
            "title": "Ethics & privacy",
            "description": [
              "<strong>Question:</strong> Will your project involve sensitive data? Examples include: <span style=\"font-weight: 400;\">traditional knowledge, archeological artifacts, endangered species, medical data, and human subject research.</span><br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you manage access and security?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you handle sensitive data. Make explicit mention of consent, confidentiality, anonymization and other ethical considerations, where appropriate.<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> Are any restrictions on data sharing required &ndash; for example to safeguard research participants or to gain appropriate intellectual property protection?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> Describe restrictions on data sharing required due to privacy or IP protection.&nbsp;<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>"
            ]
          },
          {
            "title": "Storage & security",
            "description": [
              "<strong>Question:</strong> Describe the planned quality assurance and back-up procedures, including security/storage and any use of encryption.<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
              "<strong>Question:</strong> How will you manage access and security?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>"
            ]
          }
        ],
        "data_quality_assurance": "<strong>Question:</strong> What data outputs will your research generate?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> How will the data be collected or created?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p><br><strong>Question:</strong> What standards and methodologies will be utilized for data collection and management?<br><strong>Answer:</strong> <p>rbhrbrb</p>\r\n<p>eebetbet</p>",
        "dataset_id": {
          "type": "other",
          "identifier": "2"
        },
        "distribution": [
          {
            "title": "Anticipated distribution for A cool script",
            "data_access": "open",
            "host": {
              "title": "Zenodo",
              "description": "ZENODO builds and operates a simple and innovative service that enables researchers, scientists, EU projects and institutions to share and showcase multidisciplinary research results (data and publications) that are not part of the existing institutional or subject-based repositories of the research communities.\nZENODO enables researchers, scientists, EU projects and institutions to:\neasily share the long tail of small research results in a wide variety of formats including text, spreadsheets, audio, video, and images across all fields of science.\ndisplay their research results and get credited by making the research results citable and integrate them into existing reporting lines to funding agencies like the European Commission.\neasily access and reuse shared research results.",
              "url": "https://zenodo.org/",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/r3d100010468"
              }
            },
            "license": [
              {
                "license_ref": "http://spdx.org/licenses/Artistic-1.0.json",
                "start_date": "2021-10-08T00:00:00Z"
              }
            ]
          },
          {
            "title": "Anticipated distribution for A cool script",
            "data_access": "open",
            "host": {
              "title": "Academic Seismic Portal at UTIG",
              "description": "The Academic Seismic Portal (ASP) at UTIG serves up seismic and other data acquired on marine geology and geophysics cruises. Web access provides the public a unique opportunity to look beneath the world's ocean floor.",
              "url": "http://www-udc.ig.utexas.edu/sdc/",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/r3d100010631"
              }
            },
            "license": [
              {
                "license_ref": "http://spdx.org/licenses/Artistic-1.0.json",
                "start_date": "2021-10-08T00:00:00Z"
              }
            ]
          }
        ],
        "metadata": [],
        "technical_resource": []
      }
    ],
    "dmproadmap_template": {
      "id": 1196,
      "title": "Tetiaroa Field Station (NOT FINALIZED)"
    },
    "dmproadmap_related_identifiers": [],
    "dmproadmap_privacy": "private",
    "dmproadmap_links": {
      "download": "http://dmptool.org/plans/60088/export.pdf?export%5Bform%5D=true"
    }
  }
}
```