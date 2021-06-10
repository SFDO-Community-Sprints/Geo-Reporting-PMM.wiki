FIELD LABELSORTED ASCENDING	SORTFIELD NAME	SORTDATA TYPE	SORTCONTROLLING FIELD	SORTINDEXED	Actions
Created By	CreatedById	Lookup(User)		False	
Geographic Defination Name	Name	Text(80)		True	
Geographic ID	Geographic_ID__c	Text(50) (External ID) (Unique Case Insensitive)		True	
Internal Point	Internal_Point__c	Geolocation		False	
Land Area	Land_Area__c	Number(14, 0)		False	
Last Modified By	LastModifiedById	Lookup(User)		False	
Owner	OwnerId	Lookup(User,Group)		True	
Parent Geography	Parent_Geography_Definition__c	Lookup(Geography Definition)		True	
Polygon	Polygon__c	Long Text Area(131072)		False	
Secondary Name	Secondary_Name__c	Text(50)		False	
Type	Type__c	Picklist		False	
Water Area	Water_Area__c	Number(14, 0)	