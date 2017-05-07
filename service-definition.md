The service definition is the representation of the attributes of the service to be used while instantiating or running the service.

Some possible attributes of one cell definition:
*  Name
*  Implementing class
*  Parameter with default values
*  [service vital signs](https://github.com/fernandohackbart/Biosphere/wiki/service-vital-signs)
*  [service healing](https://github.com/fernandohackbart/Biosphere/wiki/service-healing)
*  [service adaptation](https://github.com/fernandohackbart/Biosphere/wiki/service-adaptation)

Some rules:
*  The service should support one method getDNA() that returns the service definition (attributes)
*  The DNA should support one method getServiceDefinition(String serviceDefinitioName)