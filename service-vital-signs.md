
The service vital signs is a collection of metrics that represent the health state of one service, each service implements its on set of vital signs, some generic vital signs are implemented by the abstract class Service.

##  Each vital sign should support a minimum set of attributes:
*  *VitalSignName* (String), the name of the vital sign
*  *VitalSignMeasure* (decimal), the numeric value of the vital sign
*  *VitalSignMeaning* (String), the description of the vital sign
*  *VitalSignSurviveUpperLimit* (decimal), the maximum value for the vital sign the service is considered alive
*  *VitalSignSurviveLowerLimit* (decimal), the minimum value for the vital sign the service is considered alive
*  *VitalSignAcceptanceUpperLimit* (decimal), the maximum value for the vital sign the service is considered in acceptable state
*  *VitalSignAcceptanceLowerLimit* (decimal), the minimum value for the vital sign the service is considered in acceptable state
*  *VitalSignTargetUpperLimit* (decimal), the minimum value for the vital sign the service is considered in target state
*  *VitalSignTargetLowerLimit* (decimal), the minimum value for the vital sign the service is considered in target state

##  Some rules:
*  The service instance will keep history of the timeline vital signs 
*  The service instance will keep the startup time
*  The service should be able to learn from failures and create new vital signs, this is achieved through [tissue learning capability](https://github.com/fernandohackbart/Biosphere/wiki/tissue-learning-capability)

##  Some examples of vital signs:
*  Dependency failures
*  Dependency timeouts
*  Request queue size
*  Response time