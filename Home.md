Welcome to the open-referral-app wiki!

What problem are we solving?

A working [Open Referral](https://openreferral.org/) compatible system for Bloomington and the surrounding community. [This 2018 Year in Review document has a nice overview of where the Open Referral standard is at. ](https://drive.google.com/file/d/1xZf6wbphqG2pOzkPQjUtYrgRmNEKfQq3/view) 

Open Referral is an emerging standard for collecting and sharing social services in a community.  

The City of Bloomington has started collecting resources for our community in the following Airtable base:

https://airtable.com/shrSjfZ5Pa1QbKkyF

The format of this base follows the Open Referral Data Specification:

[http://docs.openreferral.org/en/latest/](http://docs.openreferral.org/en/latest/)

For this challenge, the goal is a web-based interface to make this information easily accessible and searchable. 

This could be achieved through deploying an existing open-source solution:
https://github.com/sarapis/orservices
https://github.com/cityofasheville/open-referral-gql-api
Others?

However, it is also acceptable to implement a solution from scratch or using a web-application framework. 

The City of Bloomington has a Vue-based design system available that could be leveraged for your implementation:
https://github.com/City-of-Bloomington/design-system


TAXONOMY USED - Human Services and Human Situations
https://about.auntbertha.com/openeligibility/


It is also acceptable to export the Airtable data into a local database for the web application. However, this would also require an administration interface for adding and updating information by authorized organizations. This approach would have the benefit of allowing other organizations in our community that collect this information to make updates to the database. These organizations include:
United Way
Monroe County Library
211
Non Profit Alliance
IU
etc

