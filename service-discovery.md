The service discovery allows the tissue to control the computing resources allocated for a certain service, any cell should be able to serve or redirect a service client. The services can be enabled or disabled. When creating a service instance the tissue will check the least used cell to help distributing the load over the tissue. Also when redirecting remotelly the tissue whould prefer least loaded cells.

![BiosphereServiceDiscovery](https://github.com/fernandohackbart/Biosphere/blob/master/documentation/BiosphereServiceDiscovery.png)

## Some rules

* The cell receiving the service request will instantiate a service instance if no service instance is found in the tissue
* The cell will lookup for service instances in the tissue and the response from remote cells will include the load of the cell, the cell looking up for the service will choose the least loaded cell.