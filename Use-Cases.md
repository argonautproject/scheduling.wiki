### Summary
#### Phase 1 (now) : Scenarios 1 and 2

Assumption: 
 - Only those specialties/services based on the simple inputs will be available in our initial scope
   - Simple inputs = available times, location, specialty
 -Focus for July Sprint


##### Scenario 1a: **Existing Patient** schedules directly with their provider

This simple scenario serves as an effective means to scale up the complexity toward subsequent scenarios

'''
Patient: Hal has some severe back pain and wants to see his PCP as soon as possible (today, or tomorrow at the latest).
Circumstances: Hal has been with his PCP for several years
'''
**Assumptions:** 
- Patient has relationship to health system
- May use existing portal or 3rd party apps*
- [Login and trust](#)


![](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/scenario1a.sequence.png)

##### Scenario 2. **New Patient**  ( can be extended to existing patients too)

   - Schedules an appointment with a *provider*
   - Schedules a *procedure or service* with a new health system
   - uses 3rd party App
     - Prefetched appointments
   - open scheduling - no patient registration needed to search for availability


![](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/scenario2a.sequence.png)

#### Phase 2 (July) : Scenarios 3 and 4

1. Provider schedules an appointment with a provider on behalf of patient
   -  existing patient
   -  new patient 

1. Provider schedules  a procedure or service on behalf of patient 
   -  existing patient
   -  new patient    


