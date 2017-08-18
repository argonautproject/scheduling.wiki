## Proposed Operations:
Refer to the FHIR specification for a discussion of [FHIR operations](http://build.fhir.org/operations.html)


### Appointment Availability Search Operation
   - [Appointment$find](http://build.fhir.org/ig/argonautproject/scheduling/operations.html)
    - Asks the key questions - When to Book?
      - Dynamic
      - Complex because of dependencies

### Appointment Booking

#### Optional Hold Operation

[Draft $hold operation](http://build.fhir.org/ig/argonautproject/scheduling/OperationDefinition-Appointment-hold.html)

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

Other Options: client does a REStful update using `PUT` or `PATCH`? 
##### End User: complete information  ( e.g. demographics, insurance, indications)

#### Booking Operation

##### Client: - send booking request operation

[Draft $book operation](http://build.fhir.org/ig/argonautproject/scheduling/OperationDefinition-Appointment-book.html)

- Input parameters:
  1. the id of selected proposed Appointment
  1. the id(s) of Patient(s)
  1. Comments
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

Other Options: client does a RESTful update using `PUT` or `PATCH`? 


### Patient Registration/lookup

##### Client: - request patient id
- Where this step occurs in the workflow varies depending on the scenario and business use case (see [Workflow Overview](Workflow-Overview))
  - Options:
    - Open scheduling - right before booking
    - Patient portal - patient login or before appointment availability operation as part of a future input gathering step (see below)
- for existing patients may need to fetch Patient ID using RESTful `GET` to the FHIR Server
  - i.e., [US-Core Patient Search](http://hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html#search)
- for new patients need to fetch Patient ID using RESTful `POST`  (or use the [Conditional create](http://build.fhir.org/http.html#ccreate)) to the FHIR Server
  - see [create](http://build.fhir.org/http.html#create)

##### Server - look up patient or check if OK to register new patient
  - Business rules: (in Scope?)
Registering a new patient within the system.  This operation creates a new patient resource.  The server determines if the proposed patient registration information satisfies the business requirements and if the the patient is already registered within the system.
The payload is a [US-Core profile](http://hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html) on the Patient resource that includes demographics and patient preferences.
The FHIRServer returns an  HTTP Status codes along with the resource Id and optionally an OperationOutcome with errors, warnings or information as a result of the transaction.

    In addition to the Common HTTP Status codes returned on FHIR-related errors:
    - `201`: If the patient is newly registered  as a results of this operation 
    - `422`: If the registration request has been rejected based on the system business rules and SHOULD be accompanied by an [OperationOutcome](http://build.fhir.org/operationoutcome.html) containing the reason why and further instructions for successfully registering the patient.
    - `???`: The patient was previously registered (duplicate).

    (or use the [Conditional create](http://build.fhir.org/http.html#ccreate))


### Patient facing Search for Appointment

[Draft Search requirements for appointment profile](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-appt-output.html#search)

A patient data access search for all their appointments:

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
#### End user cancels or cancel/reschedules

- Assumptions that rescheduling is a two step process of cancelling and booking.

##### Client: - send cancel request operation  (vs a RESTful update using `PUT`)

- input parameter:
    1. Appointment Id
    1. Patient Id
    1. Comments
-  output parameters:
    - Bundle updated Appointment resource and OperationOutcome

##### Server - checks if still OK to book
- not sure what server options are ?           

#### End user amends or changes appointment details
- Need to establish what if anything the consumer can update
  - e.g., comments?, patient data?
- See [Flow for renegotiation](http://build.fhir.org/appointment.html#negotiate-flow)


### Future Scope:
1. "Discovery Operation"
    - Asks the key questions - What Service(/specialty/provider) to Book?
        - This information is Static and is easy to prefetch
        - Functions as a filter for Scalability since availability calls are “expensive”
        -  Consumer Facing apps need this information
        - in the future the Provider Directory (i.e., “common catalog”) can supply much of this key services information 
        - In our initial scope, only those specialties/services based on the "simple inputs" - available times, location, specialty- will be available. Instead of a separate FHIR operation will document the need for an off-line exchange to coordinate the services/per provider (e.g. a spreadsheet)

1. Additional input requirements Operation
   - As stated above, in our initial scope, only those specialties/services based on the "simple inputs" - available times, location, specialty- will be available. Additional patient input and more advanced conflict checking which has been deferred to future scope.  Information like Insurance coverage, more patient demographic information, Chief Complaint/Indication and other details to help with identifying the available appointments.   
   - for example an *Appointment$input operation* could precede the Appointment Availability Operation to discover what inputs are needed for the service.  This operation would return a questionnaire to be filled out by the End User and submitted with the Appointment Availability Operation.  Alternatively the Operation#find operation could return an OperationOutcome informing the client that information is needed and a questionnaire to complete for resumpiton of the Appointment Availability Operation.



 

