Services are the motivation of the tissue to exists, the services can be of many different nature. 

The services in the tissue are designed to follow autonomic computing philosophy by implementing [service autonomic behavior](https://github.com/fernandohackbart/Biosphere/wiki/service-autonomic-behavior).

The service should be able to be entirely described in the DNA, the service description is divided in two main parts:
*  [service definition](https://github.com/fernandohackbart/Biosphere/wiki/service-definition)
*  [service instance](https://github.com/fernandohackbart/Biosphere/wiki/service-instance)

Some rules:

*  The services should exchangeable among cells, the entire content (including implementation code) should be able to be transferred. 
*  The services should the able to be loaded, started, stopped and unloaded within the cell life-cycle
* The cell should be able to support many instances of the same service definition.

One service may not be running on every cell of the tissue, when one request for a certain service arrives at any cells of the tissue the [service discovery](https://github.com/fernandohackbart/Biosphere/wiki/service-discovery) mechanism takes place to resolve where the service is running and where the client should be redirected to get access to the service.