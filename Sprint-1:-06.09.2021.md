# Identifying user cases and potential solutions

## Assumptions
1. NPSP is installed and enabled to give access to the the Address object. 
2. PMM module is in the org. 

## Problem 1 - Geocoding of addresses on contacts 

### User Story 1: As a user, I want to see the geolocation data of contacts. 

### What we did

* Looked into lightning data partners -- too expensive 
* [Galigeo](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3000000B4Nj6EAF) - allows for localization but only worked one-by-one 
* [Map location services](https://help.salesforce.com/articleView?id=sf.customize_maps.htm&type=5) - Limitations: Not available in Developer or Scratch Orgs, Static Image - click on it will open a new Google Maps browser window, Limits for Map Views

## Problem 2 - Assigning a contact to a program metric

### User Story 1
> As an end user, I need to report on how many constituents received services and live in certain zip codes. 
    
> Solution: Report grouped by Zipcode
        If the zipcodes doesn't exist on contact, there's not much we can do.
    
Story Complication: I need report on the number of constituents that received services at the county level.
    
>Solution: NPSP has an Address custom object that gets Geocoded OOTB. That object is only connected to the Account. However, in a household account model, this Address record is related to the Contact. The NPSP Address object returns a good amount of data from the API in the API response field. You can report off of the Address record and reference the "County Name" record 

### User Story 2:
    As a end user, often times a service is delivered in a specific place and I need track the number of deliveries given at that place.
    
Solution: Service places are logged as Organization accounts in NPSP, create a lookup to the Organization account on the service delivery record. 

### User story 3: As an end user, I need to track and report on the current address of a contact at time of service delivery to have accurate point-in time data. 
    
Solution: Create an address field on the Service Delivery object and assign the contact's household accounts current address at the time of the Service Delivery creation. 

### What we tried: 
* We didn't end up attempting to implement any of these solutions this time around. 

## Problem 3 - Assigning contact to a geography not accessible in OOTB functionality.

### User story 4: As an end user, I need to track and report on the constituents living within certain Metropolitan Statistical Areas. 
    
Solution: Create reference objects in org and map constituent records to those objects for consistent and automated reporting. 

### What we did:  

* Apex for checking a point against a polygon definition
> Test apex for scalability
> Would be valuable to identify the Minimums and Maximum Longitudes and Latitudes for each polygon to filter queries by. 

* Created object for keeping track of geography and polygon data in-system
> Concerns 
>> Polygon definition strings are too long for the text field their imported in to (490k characters)
>> Works for geographies that are simpler (squares/rectangles). Census Blocks are a good example. 
>> Concerns around size and scalability of loading Census Blocks. There are 11M in America, that nets out to roughly 22GB of storage. 

## Problem 4 - Visualizing the geographic reporting

### What we tried 
* Weren't able to make progress on this 
* Interested in: 1) visualize polygon through custom lightning component with the goal of making a geography with an ambiguous understanding clearer to end user staff 2) pull data into Tableau workbook to see how easily the data itself maps. 
    
## Next Steps    
* Would be valuable to identify the Minimums and Maximum Longitudes and Latitudes for each polygon to filter queries by. 
* Include test data as scratch org dependencies. 
* Attempt to implement the NPSP Address Verification in scratch org to access some of API response data and create report. 
* Proposal for idea-exchange around NPSP address functionality
> * Decouple, or create a separate package with the Address object and Address verification functionality.
> * Standardize data coming back from the various address verification services.