### Provider facing Search for Patient's Appointments

(same as for Patient)

[Draft Search requirements for appointment profile](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-appt-output.html#search)

A Provider data access search for all of a patients appointments:

required to support the:
- patient
- status
- date (+ modifiers supported in us core)
- practitioner ( discuss )
search parameters

Syntax: 

`GET [base]\Appointment?patient=[id]{&status=[status]&date=[date]}`

For example, fetch all appointments (all statuses):

`GET [base]\Appointment?patient=[id]`

fetch all booked appointments:

`GET [base]\Appointment?patient=[id]&status=booked`

fetch all completed appointments since January:

`GET [base]\Appointment?patient=[id]&status=fulfilled&date=ge2017-01-01`

### Provider facing Search for all her Appointments


[Draft Search requirements for appointment profile](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-appt-output.html#search)

A Provider data access search for all of her appointments:

required to support the:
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


