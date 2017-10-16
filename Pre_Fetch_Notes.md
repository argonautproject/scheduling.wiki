### Context

- Open-Scheduling using 3rd Party App where data for available appointments are gathered in advance of end user login

- Other Scenarios where Pre-Fetch is *not* in scope
   - “Patient-Portal”
   - Open-Scheduling using 3rd Party App where available appointments are determined in real-time.

### Issues

1. Is the sub hot (the client application will get current availability matching the sub) or cold (the sub will only send newly stuff to the client)?
   - FHIR Subscriptions are “cold” – the value is in publishing when things change...
   - This implies that the new subscribers will need to do a search operation to “backfill” availability... 
     - Need to weigh pub-sub against sticking to search and adding an `updatedSince` parameter to freshen up prior search results.

i.e.,:

|Step Number|Description|Part of pub-sub?|
|---|---|---|
|1.|Appt application queries Scheduler for existing availability|NO|
|2.|Appt application subscribes to Scheduler to hear about new availability|YES|
|3.|Scheduler publishes available appointments as they become available|YES|
|4.|Appt application consumes available appointments and present to End User|YES|

2. Event based vs Search based Criteria

  - See the [Sept Subscriptions Connectathon](http://wiki.hl7.org/index.php?title=201709_FHIR_Subscriptions) for details on event based triggering for pub-sub in FHIR
    - Search based - a FHIR search expression  ( e.g. `Slot?status=free`)
    - Event based - a real world event (e.g. a bunch of new slots opened up)
      - current approach is an extension referencing the draft [EventDefintion](http://build.fhir.org/eventdefinition.html) resource
      - can define own extension?
2. Slots v Appts?
   - Slots:

     Pros:

    1. Better to update since slots are simpler: a fixed definition and only the statuses needs to be updated.

       e.g., criteria = simple search for code status:

          <?xml version="1.0" encoding="UTF-8"?><Subscription xmlns="http://hl7.org/fhir">
           <status value="requested"/>
           <end value="2017-10-20T00:00:00Z"/>
           <reason value="Test out subscription for new slots"/>
           <criteria value="Slot?status=free"/>
           <channel>
             <type value="sms"/>
             <endpoint value="tel:+17072272608"/>
           </channel>
           <tag>
             <system value="http://example.org/fhir/cs/internal"/>
             <code value="new slots"/>
           </tag>
          </Subscription>
 
     1. The client in the pre-fetch model knows nothing about the patient and other considerations during the search transaction, so the server is unable to assemble slots into transient potential appointments (except in the simplest cases).

     Cons:

     1.  The client will need to assemble Appts from slots and therefore and the servers will need to provide as much server-side knowledge of the static slots and other business rules required to construct valid appointments.  - Currently this logic or how to share it is not in scope for this project.
1. How does the publisher revoke the subscriber?
   - See [Managing Subscriptions and Errors](https://www.hl7.org/fhir/subscription.html#errors)
   - how the subscriber is notified is TBD.
1. How does the publisher communicates availability changes:
   - updated status for Slot or Appointment?  ( see above Slot v Appts )
   - Expiration of data?
   - Discuss
1. Authentication?
   - The current spec supports optional payload in the notification
     - If only notification and no payload then the data could -  through the REST API -  consolidate authorization and authentication logic.
   - discuss which channels to support and options for each:
     - sms: no security
     - email: security by direct, or none. For direct, there's nothing to say in the subscription resource
     - message: what security applies depends on the delivery method. We describe a HTTP post method, but indicate that MLLP, MQ series etc could be used. All these have different tokens
     - Rest-hook:  use the OAuth access_token created either via an actual "front-end" SMART app integration and/or via the OAuth client credentials / SMART Backend Services flow.
1. Subscription mechanisms?
   - See [Channels](https://www.hl7.org/fhir/subscription.html#Channels)



