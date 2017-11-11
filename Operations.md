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

### Patient Login/Registration

##### Client: - request patient id
- Where this step occurs in the workflow varies depending on the scenario and business use case (see [Workflow Overview](Workflow-Overview))
- Scenario-1 (Patient portal): 
Patient is known since logging in with *Smart on FHIR*/Oauth and there is no need to register the patient. The login occurs before the appointment availability operation. However, the server may allow for [updates](http://build.fhir.org/http.html#update) to the basic demographic and insurance information. 
   - The interactions to update demographic is outside the scope of this specification.x
   - To update the existing insurance information, The [Argonaut Coverage Profile](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-argo-coverage.html) is used by the  Client application to update the existing Coverage with the new information as shown:

      `PUT [base]/Coverage/[id]`

       Note that the server MAY reject certain updates to the coverage information (for example, type of coverage) and SHOULD return an OperationOutcome explaining the reason.[Issue #47](../issues/47)

- Scenario-2 (Open scheduling) - At time of booking, a new patient will need to be registered or an existing patient fetched.  The server SHOULD perform a conditional create for these interactions as is documented below.

  Server - Conditionally create a new patient in response to a RESTful `POST` operation.
  - This operation creates a new patient resource if the patient resource does not already exist in the system
  - If the the patient is already registered within the system. The existing patient resource is returned.
  - The payload is a [US-Core profile](http://hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html) on the Patient resource that includes demographics and patient preferences.
  - The server behavior is the same as described for [Conditional create](http://build.fhir.org/http.html#ccreate), **however, the client will not supply a FHIR search query using an HL7 defined extension header "If-None-Exist" in the `POST` transaction as described in the specification**.

  After fetching the Patient resource Id,  the Client application may create or update existing insurance coverage information using the [Argonaut Coverage Profile](http://hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html) as shown:

   `PUT [base]/Coverage/[id]`

    Note that the server MAY reject certain updates to the coverage information (for example, type of coverage) and SHOULD return an OperationOutcome explaining the reason.[Issue #47](../issues/47)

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

- Assumption is that rescheduling is a two step process of cancelling and booking.

##### Client: - send cancel request using a RESTful [`PATCH`](http://build.fhir.org/http.html#patch) transaction (see [examples](Patch-Examples))
-  optional input parameter:

    1. cancel reason code or string  *(discuss)[#32](../issues/34)

##### Server - checks if still OK to cancel
- not sure what server options are - discuss?  [#30](../issues/30)
  - fees etc?         

#### End user amends or changes appointment details
- Need to establish what if anything the consumer can update
- E.G, send updated comments using a RESTful [`PATCH`](http://build.fhir.org/http.html#patch) transaction (see [examples](Patch-Examples)
  - e.g., comments?, patient data? [#31](../issues/31)

- See [Flow for renegotiation](http://build.fhir.org/appointment.html#negotiate-flow) [#29](../issues/29)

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



 

