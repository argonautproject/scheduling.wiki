Appointment State Diagram based on the [status](http://hl7.org/fhir/STU3/appointment-definitions.html#Appointment.status) element values

![Appointment State Diagram](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Appt-state.png)

Typical flow of statuses for an appointment from appointment availability to booking including the [Slot](http://build.fhir.org/slot.html) resource from context of the scheduling service.  (modified from the [Appointment](http://build.fhir.org/appointment.html) resource notes)

|Diagram Key|Activity Description|Slot|Appointment|
|---|---|---|---|
||The schedule is created/published (Role: Scheduler)|freeBusyType = FREE||
|1.|An appointment availability request is created to locate available slots(Role: Requester)||status = proposed, participant.status = needs-action|
|2.|*Optional: An appointment is temporarily held for an available appointment (Role: Requester)*||status = pending, participant.status = needs-action|
||*Optional: The appointment hold request is processed and the slot status updated (Role: Scheduler)*|freeBusyType = BUSY-TENTATIVE||
|2.|An appointment is created for an available appointment (Role: Requester)||status = pending, participant.status = needs-action|
||The appointment request is processed and the slot status updated (Role: Scheduler)|freeBusyType = BUSY-TENTATIVE||
||The appointment is accepted as described – by all participants (Role: Participant(s))||participant.status = accepted|
||*Optional: The patient is registered within the system. I.e., create Patient resource for patient and appointment is accepted by patient (Role: ?)*||participant.status = accepted|
|3.|The appointment is confirmed as accepted by all participants (Role: Scheduler)|freeBusyType = BUSY|status = booked, participant.status = accepted|