### Provider facing Search for Appointments


[Draft Search requirements for appointment profile](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-appt-output.html#search)

A Provider data access search for all of her appointments and all of a patient's appointments:


required to support the:
- patient
- status
- date (+ modifiers supported in us core)
- practitioner
search parameters

Syntax: 

`GET [base]\Appointment?practitioner=[id]{&status=[status]&date=[date]}`

For example, fetch all of a practitioner's appointments (all statuses):

`GET [base]\Appointment?practitioner=[id]`

fetch all open appointments:

`GET [base]\Appointment?practitioner=[id]&status=free`

fetch all completed appointments since October:

`GET [base]\Appointment?practitioner=[id]&status=fulfilled&date=ge2017-10-01`

fetch all completed appointments for a patient since October:

`GET [base]\Appointment?practitioner=[id]&patient=[id]&status=fulfilled&date=ge2017-10-01`

(see the patient facing search for additional examples)

Questions:

Support for multiple patients and practitioners (e.g. [id1, id2, id3])

More Useful to search provider Schedule?


