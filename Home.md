# Welcome to the [Argonaut](http://argonautwiki.hl7.org/index.php?title=Main_Page) Scheduling Wiki!

Project Lead: [Micky Tripathi](mtripathi@maehc.org)

Project Coordinator: [Jennifer Monahan](jmonahan@maehc.org)

FHIR SME and Facilitator: [Eric Haas](ehaas@healthedatainc.com)

FHIR SME and Facilitator: [Brett Marquard](brett@riverrockassociates.com)


## Scope of Work

Support basic patient and provider access to a provider's calendar and appointment requests including APIs and guidance.

-  Based on [FHIR R3 Standard](http://hl7.org/fhir/STU3/index.html)

-  "Base"  patient scope:
   - For existing patients *and* new patients support basic patient access to a provider's calendar and appointment requests. APIs and guidance for:
     - Retrieving existing patient appointments
     - Searching a *provider/specialty* schedule for an open appointment
       -for both primary and specialty care
     - Searching for a *service or procedure* open appointment
       -for both primary and specialty care
     - Requesting an appointment
     - Amending an appointment 
     - Canceling or rescheduling an appointment 

-  "Base"  provider scope: (provider  =  individual, organization, healthcare service)
   - Support basic provider access to a provider's calendar and appointment requests. APIs and guidance for 
     - Same functionality as patient appointments
     - Scheduling on behalf of patient
     - Retrieving their existing appointments for all patients

-  Future Scope
   - Prior approvals
   - Estimated out of pocket patient costs
   - Scheduling  physical (rooms, modalities, etc.) resources
   - Initiating Transitions of Care
   - Language support
   - Scheduling surgery room in one organization with an external provider



## Timeline

![timeline](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Screen%20Shot%202017-07-15%20at%201.16.59%20PM.png)

## [Workflow Overview](WorkFlow-Overview)

## [Use Cases and Interaction Diagrams](Use-Cases)

## [Appointment State Diagram](State-Diagram)

## [Operations](Operations)

## [Meeting Notes](Meeting-Notes)

## Issues

Issues will be listed and tracked on this Github repository site [here](https://github.com/argonautproject/scheduling/issues).





