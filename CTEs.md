The following are the basic Critical Tracking Events for Seafood Traceability:

### Format for CTEs: 
**Common Name for Event** `EPCIS Event Type - ACTION - bizstep - objects`

***
## Aquaculture Traceability Events

* Receive Feed `ObjectEvent - OBSERVE - receiving - QR URL or GTIN/Lot, GTIN/Serial containers of feed`
* Fertilize Eggs `ObjectEvent - ADD - commissioning - QR URL or GTIN/Lot for fish eggs`
* Raise Fish on Fish Farm `TransformationEvent - ADD - commissioning - inputs (fish eggs, feed) outputs (mature fish)`
* ID Harvest Container `ObjectEvent - ADD - commissioning - QR URL or GRAI for container`
* Harvest Fish into Container `AggregationEvent - ADD - packing - container (parent) fish (children)`
* Send container of fish to processor `ObjectEvent - OBSERVE - shipping - container`
* Unpack container of fish at processor `ObjectEvent - DELETE - unpacking - container`
* Process fish and label with GS1-128 Barcoded Case Label `TransformationEvent - ADD - commissioning - inputs (mature fish) outputs (processed fish GTIN+Lot) - Required KDEs listed under Instance Level Master Data (ILMD)`
* Create pallet label with GS1-128 Barcode `ObjectEvent - ADD - commissioning - Pallet SSCC`
* Pack cases onto pallets labeled with GS1-128 Pallet Tag `AggregationEvent - ADD - packing - Pallet (parent) Cases (children)`
* Ship Pallet to Customer `ObjectEvent - OBSERVE - shipping - Pallet SSCC`
