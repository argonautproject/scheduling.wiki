### Scenario 3 ("Pre-Fetch" Option)

#### Share Business Rules


#### Option A: Poll for open slots

##### Share Business Rules

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide08.png)

##### Poll for open slots

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide09.png)

##### Appointment Availability Discovery and Search

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide10.png)

##### Holding a New Appointment

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide11.png)

##### Registering the Patient (Optional)

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide12.png)

##### Booking the Appointment (Optional)

![Share Business Rules](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagramsNew/Slide13.png)

|Step|Title|Description|
|---|---|---|
|A|Share Business Rules|EHR/Hospital shares with client application the business rules and logic for creating an appointment for a particular service.  For example, which assets are needed.   This is typically an "out of band" transaction. A FHIR based Transaction is out of scope for this this IG.|
|B|Fetch open slots for service(s)| With this option there is no need to get an "initial load".  The query results replaces the previous one to keep the list of open slots current.  The query would have to `_include` the relevant actors and and schedules so the client application could apply its business rules to create appointments to transact with the FHIR Scheduler/EHR.|
|C|End user search for available appointments| This is this same as for all other scenarios. The End User provides basic input data like preferred dates, location, basic demographic data and possibley insurance information|
|D|Client App Returns available appointments| Based on the shared business rules the client application is able to create and return available appointments to the end user
|E|End user selects from available appointments||
|F|Holds Appointment|Client Application PUT/POST the created Appointment to the FHIR Server|
|G|Returns BookingConfirmation or Rejection|FHIR Scheduler, (EHR) returns confirmation or rejection of tentative appointment using the OperationOutcome to indicate the reason for rejection.|
|H|booking on hold until completed by End User|
|I|End user enters  patient information| *Optional step* Provide needed additional information. For example, to register the patient.|
|J|Fetch or Register Patient|*Optional step* The client application sends patient registration information to the FHIR Server|
|K|Returns Patient Id|*Optional step*  The FHIR Server returns the Patient ID|
|L|Book Appointment|Client Application PUTs the updated Appointment to the FHIR Server.|
|M|Returns BookingConfirmation or Rejection| The FHIR Server returns confirmation or rejection of booked appointment using the OperationOutcome to indicate the reason for rejection.|