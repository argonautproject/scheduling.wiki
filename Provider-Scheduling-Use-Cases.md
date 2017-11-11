## Provider Based Scheduling: Scenarios(1-3)


#### Scenario 1 (Dermatology referral):

Summary: Provider schedules an appointment with a provider on behalf of patient

Patient Y sees Doctor Z his PCP for a rash. After examining the patient, Doctor Z wants to Patient Y to see a Dermatologist.  The clinic staff schedule Patient Y to see Doctor D for a derm consult. (alternative: Hospital schedules discharge follow-up with PCP)

#### Scenario 2 (Imaging referral):

Summary: Provider schedules a procedure or service on behalf of patient.  Note that we have separate services and referral scenarios since operations will require different things (like what?)

Patient Y see Doctor X for a sore back. After examining the patient Doctor X recommends an MRI for Patient Y.  The clinic staff schedule the MRI for Patient Y

#### Scenario 3 (follow-up appointment):

Summary: Provider schedules an follow-up appointment with same provider on behalf of patient.  This is a low priority use case since its is typically done by in-practice software and therefore of limited use for an interoperability specification.

Patient Y sees Doctor Z for a rash. After examining and prescribing the appropriate treatment plan, Doctor Z wants to see Patient Y in two weeks for a follow-up visit to evaluate the response to treatment.  The clinic staff schedule Patient Y for a follow-up office call.

##### Assumptions:

- For scenarios 1 and 2 need to consider both:
  1. External system knows patient
  1. New patient to to external system
- For scenarios 3 same patient, provider, service, insurance - etc
- IG scope: negotiating slot with patient and provider
- Provider schedules outside of health system on behalf of patient when existing agreement exist between systems.

   E.g., Out of network providers privileges/Hospital system

- Work flow for clinic staff vs a call center to make appointment (in person vs over phone) is same
- Pre-auth is future scope. 
  - Who has the authority to get pre-auth?
    - call center ( third party )
    - referring
    - referred-to Organization.
  - Not needed in all scenarios
- Exchange of Medical History is partially in scope
  - typically exchanged after booking appointment
  -  Need to Document this interaction
     1. Existing non FHIR (CCDA exchange)
     1. FHIR DocumentReference as possibility (See [Argonaut](http://www.fhir.org/guides/argonaut/r2/StructureDefinition-argo-documentreference.html))
  
Todo :Clarify if there is a difference between EHR to EHR vs Third Party App to EHR - Git Issue[#47](../issues/47)





#### WorkFlow steps

A = Patient
B = Doctor Z's = 3rd Party Client
C = Doctor D's = FHIR Server

1. Patient Match

   - Optional Step
   - Fetch Patient ID(s) from other systems
   - Prevent overlapping appointments since Scheduler may not be aware

   Use $match operation as described in the [FHIR Specification](http://build.fhir.org/patient-operations.html#8.1.18.1)

1. End user searches for available appointments

   -  Use the [Appointment Availability Search Operation](http://build.fhir.org/ig/argonautproject/scheduling/operations.html)
   - Same operation used for patient scheduling

1. End user selects from available appointments

   - Provider selects on behalf of patient
   - Patient instruct provider which appointment they want.
   - $hold and $book operations same as used for patient scheduling

1. exchange patient information

   -  medical information
      - ccda exchange
         - document this 
         - transactions out of scope - future
   -  patient registration
       - existing patient see patient match step
       - new patient registration prior to booking
   - coverage - optional







