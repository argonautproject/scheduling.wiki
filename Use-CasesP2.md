## Provider Based Scheduling: Scenarios(1-3)

Provider schedules an appointment with a provider on behalf of patient 

#### Scenario 1 (Dermatology referral):

Patient Y sees Doctor Z his PCP for a rash. After examining the patient, Doctor Z wants to Patient Y to see a Dermatologist.  The clinic staff schedule Patient Y to see Doctor D for a derm consult. (alternative: Hospital schedules discharge follow-up with PCP)

- Assumption A: External system knows patient
- Assumption B: new patient to to external system
- IG scope: negotiating slot with patient and provider

#### WorkFlow steps

A = Patient
B = Doctor Z's = 3rd Party Client
C = Doctor D's = FHIR Server

step 1: Availability search

- same as Patient $find Operation ?

step 2: Select Appt

- same Patient $hold and $book ?
- who is decider? Patient vs Provider based on context (Is patient at front desk when making appt)

step 3: exchange patient information

- ccda exchange
- registration
- coverage
- how is this different than existing WF

What is missing?




