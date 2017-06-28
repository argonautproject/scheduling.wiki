This wiki page tracks the status of the Argonaut Scheduling Appointment Availability Sprint participants. Steps are listed for both Client and EHR platforms to prepare their systems. Once a system is ready, clients may test with a partner using the following Test Script and update the testing matrix.

(What is a ["Sprint"](What's-a-Sprint%3F))

### Appointment Availability Sprint Instructions

#### What we need from you up front!

**Every server shares** in the [Google Spreadsheet](#)

 * Organization name and contact
 * FHIR endpoint URL - assuming open endpoints for this first sprint
 <!--
* Authorization token(s), which are simple fixed values for now (Note: some servers, including Argonaut's reference server, may need to issue different tokens to different clients for policy reasons)
-->

#### **Every client shares** in the [Google Spreadsheet](#)

 * Organization name and contact
 * Public demo URL if available

### Prerequisite Test Data *(Discuss)*
- Sample Schedules for N providers with Y Specialties at Z locations and N dependent assets (todo: decide how many and how deep)
  - Context for availability search

### Overview: Appointment Availability Operation

We'll focus on the basics, beginning with 3 scenarios using the FHIR Appointment Availability Operation that every participating server should expose. Participating clients may invoke any of the one scenario depending on their use case.

1. Patient Portal Scenario 1a provider based appointment availability search for an existing patient [Scenario 1](Use-Cases#scenario-1-existing-patient).

   **`GET /Appointment/$find[parameters]`** Retrieve a set of proposed appointments based on the input parameters.

     The following parameters must be supported ([definition of "Must Support"](http://hl7.org/fhir/us/core/guidance.html#must-support)):
     - available period
     - requested provider
     - patient identifier?
     - Reason - Type?
     - Reason - Chief Complaint?
     - Comments
     - _count search parameter
 
1.  Patient Portal Scenario 1a service or specialty based appointment availability search for an existing patient [Scenario 1](Use-Cases#scenario-1-existing-patient).

     **`GET /Appointment/$find[parameters]`** Retrieve a set of proposed appointments based on the input parameters.

     - available period
     - requested service
     - requested specialty
     - requested HealthcareService
     - patient identifier?
     - Reason - Type?
     - Reason - Chief Complaint?
     - Comments
     - _count search parameter

1.  Prefetch Scenario 2 based appointment availability for new or existing patient using open scheduling approach.  [Scenario 2](Use-Cases#scenario-2-new-patient)

     **`GET /Appointment/$find[parameters]`** Retrieve a set of proposed appointments based on the input parameters.

     The following parameters must be supported at a minimum:
     - available period
     - requested service
     - requested specialty
     - requested HealthcareService
     - Comments
     - _count search parameter
     - filter by location string

For full details, and examples see *The Argonaut Scheduling IG OperationDefinition* [Appointment Availability](http://build.fhir.org/ig/argonautproject/scheduling/operations.html)

#### Notes

<!--
 ### Overview: Authorization see the [SMART App Authorization Guide](http://docs.smarthealthit.org/authorization/)
-->

### Success Criteria for Clients

 - [ ] A client developer has published client details (see above) to the [spreadsheet].

 - [ ] A client developer has viewed the spreadsheet to obtain configuration details for all servers.

 <!-- - [ ] A client is configured to query to a server using a pre-specified authorization token. -->

 - [ ] A client has connected to a server and fetched available appointments via `GET /Appointment/$find`.


### Success Criteria for Servers


 - [ ] A server developer has published server details (see above) to the [spreadsheet].

 - [ ] A server has returned valid FHIR Appointment resources via `GET /Appointment/$find`. These resources should be valid according to the [Argonaut Profile appt-output](http://build.fhir.org/ig/argonautproject/scheduling/StructureDefinition-appt-output.html)

 - [ ] A server has exposed an Appointment search endpoint  via `GET /Appointment/$find``, supporting at least the following operation parameters: (todo list)

 <!-- 
- [ ] A server has ensured that every API request includes a valid Authorization token, supplied via:

          Authorization: Bearer {server-specific-token-here} 

 - [ ] A server has rejected any unauthorized requests by returning an HTTP `401 Unauthorized` response code.
-->
##  Client Appointment Availability operation Readiness
This matrix tracks the steps a client must complete prior prior to testing the Appointment$find operation with a EHR:

| Steps/<br>Client | Implement the Appointment$find operation | Unit Test/Validate | step | step | step | step |
| --- | ---- |  ---- |  ---- | ---- | ---- | ---- |
| Apple | | | | | | 
| Client 2 | | | | | |

## EHR Appointment Availability operation Readiness
This matrix tracks the steps an EHR platform must complete prior to testing the Appointment$find operation with a client:

| Steps/<br>EHR platform | Implement the Appointment$find operation| Unit Test | step | Exposed non-secured FHIR server | step | step | step |
| --- | ---- |  ---- |  ---- | ---- | ---- | ---- | ---- |
| MEDITECH | | | | | |
| AthenaHealth | | | | | |
| Cerner | | | | | |
| Epic | | | | | |


## Testing Matrix
This matrix tracks which systems have tested the Appointment$find operation:

| Scheduling Client | Apple | Client 2 | Client 3 | Client 4 |
| --- | ---- | ----- | ------ | ---- |
| MEDITECH | | | | | |
| AthenaHealth | | | | | |
| Cerner | | | | | |
| Epic | | | | | |
| EHR 4 | | | | | |