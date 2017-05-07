The service instance describes one instance of one service within one cell.
The service instance contains the current parameters and vital signs available for that service, also holds the vital signs history for the service.


Some rules:
*  The DNA should support one method getServiceInstance(String serviceInstanceName) that will return all the attributes of the specified service instance.
*  The DNA should support one method getServiceInstanceVitalSigns(String serviceInstanceName) that will return the vital signs for the specified service  instance.
