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

[Summary of transaction](#)

[Interaction Diagram](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/scenario1a.sequence.png)

##### Scenario 2. **New Patient**  ( can be extended to existing patients too)

   - Schedules an appointment with a *provider*
   - Schedules a *procedure or service* with a new health system
   - uses 3rd party App
     - Prefetched appointments
   - open scheduling - no patient registration needed to search for availability


![](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/scenario2a.sequence.png)

#### Phase 2 (August) : Scenarios 3 and 4

1. Provider schedules an appointment with a provider on behalf of patient
   -  existing patient
   -  new patient 

1. Provider schedules  a procedure or service on behalf of patient 
   -  existing patient
   -  new patient    


