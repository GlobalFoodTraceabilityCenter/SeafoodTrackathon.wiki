The following are the basic Critical Tracking Events for Seafood Traceability:

### Format for CTEs: 
**Common Name for Event** `EPCIS Event Type - ACTION - bizstep - objects`

***
## Aquaculture Internal Traceability Events

* Receive Feed `ObjectEvent - OBSERVE - receiving - QR URL or GTIN/Lot, GTIN/Serial containers of feed`
* Fertilize Eggs `ObjectEvent - ADD - commissioning - QR URL or GTIN/Lot for fish eggs`
* Produce Fish `TransformationEvent - ADD - commissioning - inputs (fish eggs, feed) outputs (mature fish)`
* ID Container `ObjectEvent - ADD - commissioning - QR URL or GRAI for container`
* Put Fish in Container `AggregationEvent - ADD - packing - container (parent) fish (child)`
* Send container of fish to processor `ObjectEvent - OBSERVE - shipping - container`
* Unpack container of fish at processor `ObjectEvent - DELETE - unpacking - container`
