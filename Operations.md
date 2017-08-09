## Proposed Operations:
Refer to the FHIR specification for a discussion of [FHIR operations](http://build.fhir.org/operations.html)


### Appointment Availability Search Operation
   - [Appointment$find](http://build.fhir.org/ig/argonautproject/scheduling/operations.html)
    - Asks the key questions - When to Book?
      - Dynamic
      - Complex because of dependencies

### Appointment booking Operation  (August)

#### (Optional?) Hold 

##### Client: - send hold request operation
- Input parameters
  1. the id of selected proposed Appointment
- Output parameter
  1. Appt with updated status / boolean?
  
##### Server - checks if still OK to hold
 - If OK
   1. change overall status to 'pending'
- if not OK
  1. change overall status to "cancelled"  (no overall "declined" status - cancel implies a state transition from booked)

##### End User: complete information  ( e.g. demographics, insurance, indications)

#### Book

##### Client: - send booking request operation
- Input parameters:
  1. the id of selected proposed Appointment
  1. Patient information If not already present depending on scenario:
    - for existing patient use Patient Id
    - for new patient resource
- Output parameter:
  - updated Appointment
  
##### Server - checks if still OK to book
- If OK
  1. updates all the participant status from 'tentative' to 'accepted'
  1. registers new patient if needed and Add `.participant.actor` = patient and `.participant.status` = 'accepted'
  1. change overall status to "booked"
- if not OK
  1. change overall status to "cancelled"  (no overall "declined" status - cancel implies a state transition from booked)
  1. returns the updated Appointment resource.

### Patient facing Search for Appointment

A patient data access search for all there appointments:

required to support the:
- patient
- status
- date (+ modifiers supported in us core)
- practitioner ( discuss )
search parameters

Syntax: 

`GET [base]\Appointment?patient=[id]{&status=[status]&date=[date]}`

For example, fetch all appointments (all statuses):

`GET [base]\Appointment?patient=[id]`

fetch all booked appointments:

`GET [base]\Appointment?patient=[id]&status=booked`

fetch all completed appointments since January:

`GET [base]\Appointment?patient=[id]&status=fulfilled&date=ge2017-01-01`


### Define handling of other outcomes
   1. End user cancels or cancel/reschedules
   1. End user amends or changes appointments

### Future Scope:
1. "Discovery Operation"
    - Asks the key questions - What Service(/specialty/provider) to Book?
        - This information is Static and is easy to prefetch
        - Functions as a filter for Scalability since availability calls are “expensive”
        -  Consumer Facing apps need this information
        - in the future the Provider Directory (i.e., “common catalog”) can supply much of this key services information 
        - In our initial scope, only those specialties/services based on the "simple inputs" - available times, location, specialty- will be available. Instead of a separate FHIR operation will document the need for an off-line exchange to coordinate the services/per provider (e.g. a spreadsheet)

1. Additional input requirements Operation
   - Appointment$input returns Questionnaire




 

