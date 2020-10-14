We are often asked if DMPs within the DMPTool are machine-actionable, and we can now confidently say yes! Over the past year we have added several new features to achieve this milestone. Below is a complete description of the machine-actionable features of the DMPTool. 

### What is a networked or machine-actionable DMP?
Networked DMPs are a vehicle for reporting on the intentions and outcomes of a research project that enable information exchange across relevant parties and systems. They contain an inventory of key information about a project and its outputs (not just data), with a change history that stakeholders can query for updated information about the project over its lifetime. 

### Identifiers within the DMPTool
The DMPTool currently supports the following unique identifiers within a DMP:
* RORs for research organizations
* Funder Registry IDs for funders
* ORCiDs for DMP creators and collaborators 
* IDs for DMPs
* RRID (in development)

### Identifiers for DMPs
Anyone can receive a unique ID for their DMP via the DMPTool. For a user to generate an ID they are required to complete at least 50% of the questions within the DMP template and enter their ORCID. There is a tab in the Create Plan module called “Finalize/Publish” within this tab users can set the visibility of the DMP and “Register” their plan by generating an ID. The ID will then display within the tool and link to a landing page for the identifier. 

Receiving an ID for a DMP allows information within a DMP to be fed across stakeholders, linking metadata, repositories and institutions, and allowing for notifications and verification, reporting in real-time. A key goal of this new system is to reduce the burden on researchers by generating automated updates to a plan and facilitating seamless integration with systems and groups that support research.

As the NSF detailed in their [May 2019 Dear Colleague Letter on Effective Practices for Data](https://www.nsf.gov/pubs/2019/nsf19069/nsf19069.jsp), it is recommended that researchers utilize PIDs for their data outputs and generate DMPs that allow for automated information exchange (machine-actionable DMPs, “maDMPs”). Expanding on the NSF Dear College Letter, the recent report by ARL, AAU, APLU and CDL, [Implementing Effective Data Practices: Stakeholder Recommendations for Collaborative Research Support](https://www.arl.org/wp-content/uploads/2020/09/2020.09.25-implementing-effective-data-practices.pdf), provided key recommendations for effective data practices to support a more open research ecosystem and focused on using PIDs and maDMPs. 

### What is the DMPHub?
[The DMPHub](https://dmphub.cdlib.org/) was built to generate persistent identifiers (PIDs) for DMPs created via the DMPTool and to record updates to the DMP that occur over time. For example, as a project progresses the record would include related datasets and/or journal articles connected to a DMP. 

Although the system can be thought of as a giant API, pulling and pushing data from various sources, we have also built a landing page for these records in order to demonstrate the types of connections made possible by tracking a research project over time from the point of DMP creation. 

This project is funded by an [EAGER grant from the NSF](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1745675&HistoricalAwards=false). To read more about this work and track future developments please see our [DMPTool blog series](https://blog.dmptool.org/category/madmps/). For those that would like a more technical view into this work, please check out our [DMPHub GitHub](https://github.com/CDLUC3/dmphub).

### Integrating networked DMPs with external systems 

We welcome integrations utilizing networked DMPs. The DMPTool API complies with the [RDA Common Standard Metadata schema v1.0](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/master/examples/JSON/JSON-schema/1.0/maDMP-schema-1.0.json). This schema is a recommendation for the transfer of DMP metadata between systems. Documentation on the API is available [here](https://github.com/CDLUC3/dmptool/wiki/api-v1-documentation). If you have an integration project please [email us](https://dmptool.org/contact-us). We are actively looking for pilot partners and would love to hear from you.

### Learn more

* [Machine-actionable data management plans (maDMPs)](https://riojournal.com/article/13086/ )- a 2017 paper on user requirements published in RIOjournal 
* [DMPTool Blog Series on Networked DMPs](https://blog.dmptool.org/tag/machine-actionable-dmps/)
* [Ten principles for machine-actionable data management plans](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006750) - a 2019 paper published in PLOS Computational Biology
* [RDA DMP Common Standard for machine-actionable Data Management Plans](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard) - an application profile to express information in a machine-actionable way 
* [ActiveDMPs](ActiveDMPs.org) - a community website profiling latest requirements of maDMPs
* [FAIR Island Project ](http://fairisland.org/)- 
* [Implementing Effective Data Practices: Stakeholder Recommendations for Collaborative Research Support](https://www.arl.org/wp-content/uploads/2020/09/2020.09.25-implementing-effective-data-practices.pdf)