## Proposed Operations:
Refer to the FHIR specification for a discussion of [FHIR operations](http://build.fhir.org/operations.html)


1. Appointment Availability Search Operation
   - [Appointment$find](http://build.fhir.org/ig/argonautproject/scheduling/operations.html)
    - Asks the key questions - When to Book?
      - Dynamic
      - Complex because of dependencies

1. Appointment booking Operation  (August Sprint ?)
1. Patient facing Search for Appointment (GET interaction)
1. Define handling of other outcomes
   1. End user cancels or cancel/reschedules
   1. End user amends or changes appointments

Future Scope:
1. "Discovery Operation"
    - Asks the key questions - What Service(/specialty/provider) to Book?
        - This information is Static and is easy to prefetch
        - Functions as a filter for Scalability since availability calls are “expensive”
        -  Consumer Facing apps need this information
        - in the future the Provider Directory (i.e., “common catalog”) can supply much of this key services information 
        - In our initial scope, only those specialties/services based on the "simple inputs" - available times, location, specialty- will be available. Instead of a separate FHIR operation will document the need for an off-line exchange to coordinate the services/per provider (e.g. a spreadsheet)

1. Additional input requirements Operation
   - Appointment$input returns Questionnaire




 

