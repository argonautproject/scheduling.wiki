Appointment State Diagram based on the [status](http://hl7.org/fhir/STU3/appointment-definitions.html#Appointment.status) element values

![Appointment State Diagram](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Appt-state.png)

Typical flow of statuses for an appointment from appointment availability to booking including the [Slot](http://build.fhir.org/slot.html) resource from context of the scheduling service.  (modified from the [Appointment](http://build.fhir.org/appointment.html) resource notes)

|Diagram Key|Activity Description (Role: Scheduler)|Slot|Appointment|
|---|---|---|---|
||The schedule is created/published |status = free||
||An appointment availability request is processed to locate available slots for all participants |status = free||
|1.|An appointment availability request is processed and available appointments created ||status = proposed, participant.status = needs-action|
||*Optional: The hold request for an available appointment is processed and the slot status updated *|status = busy-tentative||
||*Optional: The appointment hold is accepted as described – by all participants*||participant.status = tentative|
|2.|*Optional: An appointment hold request is processed and the appointment updated. *||status = pending, participant.status = tentative|
||The appointment request is processed and the slot status updated |status = busy-tentative||
|2.|An appointment request is processed and the appointment updated ||status = pending, participant.status = needs-action/tentative|
||The appointment is accepted as described – by all participants ||participant.status = accepted|
||*Optional: The patient is registered within the system. I.e., create Patient resource for patient and appointment is accepted by patient*||patient participant.status = accepted|
|3.|The appointment is confirmed as accepted by all participants |status = busy|status = booked, participant.status = accepted|
