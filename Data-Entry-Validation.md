<p>Organization: Global Dialogue on Seafood Traceability</p>
<p>Name: Andy Kennedy and Thomas Burke</p>
<p>Email: akennedy@ift.org, tburke@ift.org</p>

## Challenge Statement: 
Individuals responsible for entering standard data elements for fishing trip metrics in traceability systems may make entry mistakes leading to inaccurate data in catch documentation that hinders system interoperability. There is a need for developing tools that support validating data entries against standard data options. 
### Background Information:
One challenge to creating interoperable traceability systems is making sure that the data itself is uniform and understandable by all of the systems that interact with it.  For developers in the seafood industry it is critical to have a unified validation procedure for Universal Key Data Elements.  See resource list below for a KDE list including cross reference to GS1 Global Standard naming conventions and lookup lists.  Global Fishing Watch is a great resource for vessel ID lookup and trip information for validating catch area reported versus actual.

1. Validation that ensures that the entries that the captain puts into an application are viable. An example would be if the captain was entering the flag of the fishing vessel (the country). This validation would prevent entering “Fance” instead of “France”. 
2. Validation that gives assurance that the data reported is consistent with an authoritative source. An example checking that the vessel’s identifier, fish species, FAO catch area, gear type, country of origin, date format, weight units of measure and landing port are all valid and consistent with reference lists.
3. Validation for Mass Balance: the amount of fish sold is equivalent to the amount of fish caught.

### Possible Solution(s): 

* A simple API that other applications can use to validate form input or provide drop down lists.
* An AI application that can take free text, handwriting (image), languages other than English, audio input and convert them into validated, normalized text.

### Resources: 
 
* KDE Cross Reference to EPCIS and Links (GDST WG2 Pilot EPCIS – KDE Xref.xlsx, stored in Trackathon Resource Dropbox https://www.dropbox.com/sh/phykeh2btihzv4u/AADetM1wrz8j2NjphvBT23X-a?dl=0 )
* Global Fishing Watch–  https://globalfishingwatch.org/datasets-and-code/) 
* EU – https://circabc.europa.eu/faces/jsp/extension/wai/navigation/container.jsp 
* SIMP – https://www.cbp.gov/document/guidance/nmfs-simp-message-set
