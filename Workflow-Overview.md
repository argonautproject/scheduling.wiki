S## Workflow Overview 

The [Argonaut Scheduling Project](#.html) is a vendor agnostic specification providing FHIR RESTful APIs and guidance for access to and booking of appointments for patients by both patient and practitioner end users. This specification is based on the [FHIR STU3 Scheduling and Appointment resources](administration-module.html#sched)  In FHIR, booking an appointment typically includes two main actors: the EHR FHIR Server and a Client Appointment App. 

#### Argonaut Scheduling Actors

![argo-scheduling-actors](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide1.png)

The Argonaut Scheduling Implementation Guide defines a series of interactions which cover the basic appointment creation workflow which includes discovery of available appointments, booking the appointment, booking confirmation and updates to booked appointment. It also covers Patient and Provider access to their appointments. Below is an simple overview that summarizes the [basic workflow steps](appointment.html#basic-workflow) needed to schedule an appointment.

#### Patient Login ("Patient Portal" Option)

The [Registering or Fetching Patient](#registering-or-fetching-patient-open-scheduling-option) step list below can optionally be performed here as part of the patient login.


    Future Scope: Additional patient input and more advanced conflict checking which has been deferred to future 
    scope. The Registering or Fetching Patient step list below could 
    optionally be performed here as well.  


#### Appointment Availability Discovery and Search

![argo-workflow1](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide2.png)

#### Appointment Hold

![argo-workflow2](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide3.png)

#### Registering or Fetching Patient ("Open Scheduling Option")

As noted above this step can be performed here or in earlier steps prior the availability step as part of patient login or more advanced conflict checking which we has been deferred to future scope 

![argo-workflow3](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide3a.png)

#### Booking

![argo-workflow3](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide3b.png)

#### Patient Cancellation

![argo-workflow3](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/WorkFlowDiagrams/Slide-cancel.png)



#### [Appointment State Diagram](State-Diagram)


(other steps to diagram: Search for booked appointments, cancel, reschedule, update or amend appointments)
 
