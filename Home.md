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

![timeline](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Screen%20Shot%202017-04-03%20at%2011.08.16%20AM.png)

## [Use Cases](Use-Cases)

## Meetings Notes

Meeting agenda and notes are archived [here](https://github.com/argonautproject/scheduling/tree/master/meeting-notes)


Also slides available for comment here:

- [20170426Meeting](https://docs.google.com/presentation/d/1DytL8LkKqt25i5SerqbWgPOh1oQxDPYQB-cDc31qNos/edit?usp=sharing)
- [20170503Meeting](https://docs.google.com/presentation/d/1AdF8TqRGN9q_PK8eob5bmtRgcbXetw-XU0_fFaahgdA/edit?usp=sharing)
- [20170518Meeting](https://docs.google.com/presentation/d/1Y5elD8PTK9sRRcRuroliyfFDOfowOoWyHOOcOv_yyx0/edit?usp=sharing)
- [20170531Meeting](https://docs.google.com/presentation/d/1LMOHpw4mDaECP0J4E7HLbCZuSbFDbdYc6KFKBTNc3UM/edit#slide=id.g21b4ec07d8_0_0)

## Other projects/Standards

- [HSSP Medical Scheduling Project](http://hssp.wikispaces.com/scheduling)
- [iCalendar]( http://www.ietf.org/rfc/rfc2445.txt)
- [NHS GP Connect](https://nhsconnect.github.io/gpconnect/appointments_use_case_book_an_appointment.html)
   - [Design Decisions](https://nhsconnect.github.io/gpconnect/tag_design.html)

## Interaction Diagram

(Courtesy [Cooper Thompson](cooper@epic.com) Epic Systems Corporation)
![Interaction Diagram](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Screen%20Shot%202017-04-18%20at%2011.33.20%20AM.png)
 
## Roughed out Appointment.$find operation
(Courtesy [Cooper Thompson](cooper@epic.com) Epic Systems Corporation)

[Appointment.$find operation](https://simplifier.net/Scheduling/Appointment-find)



## Issues

Issues will be listed and tracked on this Github repository site [here](https://github.com/argonautproject/scheduling/issues).





