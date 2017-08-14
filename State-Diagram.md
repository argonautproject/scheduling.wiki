Appointment State Diagram based on the [status](http://hl7.org/fhir/STU3/appointment-definitions.html#Appointment.status) element values

![Appointment State Diagram](https://github.com/argonautproject/scheduling/blob/master/meeting-notes/Appt-state.png)

Typical flow of statuses for an appointment from appointment availability to booking including the [Slot](http://build.fhir.org/slot.html) resource from context of the scheduling service.  (modified from the [Appointment](http://build.fhir.org/appointment.html) resource notes)

|Step|Activity Description (Role: Scheduler)|Slot|Appointment|
|---|---|---|---|
|1|The schedule is created/published |status = free||
|2|An appointment availability request is processed to locate available slots for all participants |status = free||
|3|An appointment availability request is processed and available appointments created ||status = proposed, participant.status = needs-action|
|4|*Optional: The hold request for an available appointment is processed and the slot status updated*|status = busy-tentative||
|5|*Optional: An appointment hold request is processed and the appointment updated* ||status = pending, participant.status = needs-action|
|6|*Optional: The appointment hold is accepted as described – by all participants*||participant.status = tentative|
|7|*Optional: An appointment hold request is processed and the appointment updated.*||status = pending, participant.status = tentative|
|8|The appointment request is processed and the slot status updated |status = busy-tentative||
|9|An appointment request is processed and the appointment updated ||status = pending, participant.status = needs-action/tentative|
|10|The appointment is accepted as described – by all participants ||participant.status = accepted|
|11|*Optional: The patient is registered within the system. I.e., create Patient resource for patient and appointment is accepted by patient*||patient participant.status = accepted|
|12|The appointment is confirmed as accepted by all participants |status = busy|status = booked, participant.status = accepted|

Flow for the rejection of an appointment request by scheduler beginning from steps 4 or 8.

|Step|Activity Description (Role: Scheduler)|Slot|Appointment|
|---|---|---|---|
|5 or 9|An appointment request is processed and the appointment updated ||status = pending, participant.status = needs-action|
|9c|Participant declines the Appointment||participant.status = declined|
|10c|The appointment is cancelled|status = free|status = cancelled, participant.status = declined||

Flow for the rejection of an appointment request by scheduler beginning from steps 5 or 9.

|Step|Activity Description (Role: Scheduler)|Slot|Appointment|
|---|---|---|---|
|5 or 9|An appointment request is processed and the appointment updated ||status = pending, participant.status = needs-action|
|9c|Participant declines the Appointment||participant.status = declined|
|10c|The appointment is cancelled|status = free|status = cancelled, participant.status = declined||


Flow for the cancellation of an appointment by patient beginning from step 12.

|Step|Activity Description (Role: Scheduler)|Slot|Appointment|
|---|---|---|---|
|12|The appointment is confirmed as accepted by all participants |status = busy|status = booked, participant.status = accepted|
|13c|An appointment cancel request is processed. The appointment is declined by patient||patient participant.status = declined|
|14c|The appointment is cancelled|status = free|status = cancelled, participant.status = declined||

