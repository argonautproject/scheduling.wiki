### Summary
#### Phase 1 (now) : Scenarios 1 and 2

In our initial scope, only those specialties/services based on the "simple inputs" - available times, location, specialty- will be available. This is the focus for our July Sprint.


##### Scenario 1a: **Existing Patient** schedules directly with their provider

This simple scenario serves as an effective means to scale up the complexity toward subsequent scenarios

Storyboard:

    Patient: Hal has been with his PCP for several years. Hal has some severe back pain
             and wants to see his PCP as soon as possible (today, or tomorrow at the latest).

##### Scenario 1b: **Existing Patient** schedules a service directly with their health care service

This scenario is the same as 1a except a Service or Specialty instead of a specific Provider is being scheduled.

Storyboard:

    Patient: Hal has been with his PCP for several years. Hal has some severe back pain and sees his PCP who 
             ordered an imaging study.  Hal will be scheduling the study within the health care service. 

Assumptions:
- Patient has relationship to health system
- Patient uses a patient portal app hosted by his provider.
- Login and trust
  - The app has been authorized by the health system
  - Uses *SMART on FHIR* authorization for apps that connect to EHR data.
    - http://docs.smarthealthit.org/authorization/ 

[Workflow Overview](Workflow-Overview)

[Interaction Diagram](Scenario-1-interaction-Diagram)

##### Scenario 2a. New Patient Schedules an Appointment with a Provider without being in health system

In Scenario 2a and 2b we have introduced the complexities of a new patient and a consumer facing 3rd party application to schedule the appointment.  This scenario 2b is the same as 2a except a Service or Specialty instead of a specific Provider is being scheduled. (Note: need to determine if in context of 'prefetching' this is scenario is needed as it  may overlap with 2b)

Storyboard:

    Patient: Bruce just moved to the area, has a rash.  He wants to set up an appointment with Dr X as soon as 
             possible (within a week or so).

##### Scenario 2b. Patient Discovers and Schedules a Service without being in a health system

In Scenario 2a and 2b we have introduced the complexities of a new patient and a consumer facing 3rd party application to schedule the appointment.  This scenario is the same as 2a except a Service or Specialty instead of a specific Provider is being scheduled.

Storyboard:

    Patient: Bruce just moved to the area, has a rash.  He wants to set up an appointment with a local 
            dermatologist as soon as possible (within a week or so).

Assumptions:
- New Patient
- Open scheduling model” where the patient doesn’t need to be registered with the EHR to search for an open Appointment.
- Login and trust
  - The app has been authorized by the health system
  - Uses *SMART on FHIR* authorization for apps that connect to EHR data.
    - http://docs.smarthealthit.org/authorization/
    - The authorized App does availability search without Server having to “know” the patient.
    - A “patient level authorization” step is required at some point in the workflow in order to create a new account and complete the appointment. ( the technical details for this are out of scope for this project  -i.e., we won’t detail this step but put in as a placeholder)
- The application "prefetches" available appointments from the EHR.  
- Alternate workflows are not considered for the initial scope.

[Workflow Overview](Workflow-Overview)

[Interaction Diagram](Scenario-2-interaction-Diagram)


![](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/scenario2a.sequence.png)

#### Phase 2 (August) : Scenarios 3 and 4

1. Provider schedules an appointment with a provider on behalf of patient
   -  existing patient
   -  new patient 

1. Provider schedules  a procedure or service on behalf of patient 
   -  existing patient
   -  new patient    


