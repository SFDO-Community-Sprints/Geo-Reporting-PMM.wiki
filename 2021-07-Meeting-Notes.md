* How do we store polygons in Salesforce?
* Jon S. identified the Minimums and Maximum Longitudes and Latitudes for each polygon to filter queries by. This is a batch job that works only on create.
* Jon S. will write documentation on Apex Code.
* Justin will create test data sets for the following use cases and define the number of records and size of records.
* - Census Block: Colorado Census Blocks
* - Custom: Seattle Neighborhood Councils: https://www.researchgate.net/figure/Map-of-Seattle-Districts-and-Rainier-Valley-Neighborhood-Source-City-of-Seattle_fig1_258380257
* - Custom: https://www.dnr.wa.gov/about/dnr-regions-and-districts
* - Custom: City of Jackson (https://jacksontn.gov/government/departments/city_council) - Jack - Tech 
* - County: Single state and entire 
* Justin will work to add these in as test data.
* Tina: Will post in Power of Us hub asking for organizations that need to report on PMM data for unusual geographic entities (city council, administrative districts, etc.)

Next Time: 
* Discuss what is the best way to store the Geographic Definitions and the polygon information? How do we scale this / do we need to scale?
* Decouple, or create a separate package with the Address object and Address verification functionality.
* Standardize data coming back from the various address verification services.
* Attempt to implement the NPSP Address Verification in scratch org to access some of API response data and create report.
* Proposal for idea-exchange around NPSP address functionality
