
#### A JSON example:

Target Appointment:

    {
      "resourceType" : "Appointment",
      "id" : "proposed-appt1",
      "meta" : {
        "profile" : [
          "http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"
        ]
      },
      "text" : {
      ...snip...
      },
      "status" : "booked",
      "serviceType" : [
      ...snip...

*Cancel using PATCH*

`PATCH [Base]/Appointment/[id]`

         **payload**
         
         [
         { "op": "replace", "path": "Appointment/status", "value": "cancelled" },
         { "op": "add", "path": "Appointment/comment", "value": "cancelled because I'm feeling better" }
         ]
         
Resulting cancelled Appointment:

    {
      "resourceType" : "Appointment",
      "id" : "proposed-appt1",
      "meta" : {
        "profile" : [
          "http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"
        ]
      },
      "text" : {
      ...snip...
      },
      "status" : "cancelled",
      "comment" : "cancelled because I'm feeling better"
      "serviceType" : [
      ...snip...


#### An XML example:

Target Appointment:

     <?xml version="1.0" encoding="UTF-8"?>
     <Appointment xmlns="http://hl7.org/fhir">
       <id value="proposed-appt1"/>
       <meta>
         <profile
                  value="http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"/>
       </meta>
       <text>
      ...snip   
       </text>
       <status value="booked"/>
       <serviceType>
        ...snip...

*Cancel using PATCH*

`PATCH [Base]/Appointment/[id]`

     **payload**
     
     <?xml version="1.0" encoding="UTF-8"?>
     <diff xmlns="http://hl7.org/fhir">
       <replace sel="Appointment/status/@value">cancelled</replace>
       <add sel="Appointment/participant[0]" pos="before"><comment value="cancelled because I'm feeling 
       better"/></add>
     </diff>

Resulting cancelled Appointment:

     <?xml version="1.0" encoding="UTF-8"?>
     <Appointment xmlns="http://hl7.org/fhir">
       <id value="proposed-appt1"/>
       <meta>
         <profile
                  value="http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"/>
       </meta>
       <text>
      ...snip   
       </text>
       <status value="cancelled"/>
       <serviceType>
      ...snip...
      <comment value="cancelled because I'm feeling better"/>
      "serviceType."/>
      ...snip...

#### A [FHIRPath](http://hl7.org/fhirpath/) example:

Target Appointment:

    {
      "resourceType" : "Appointment",
      "id" : "proposed-appt1",
      "meta" : {
        "profile" : [
          "http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"
        ]
      },
      "text" : {
      ...snip...
      },
      "status" : "booked",
      "serviceType" : [
      ...snip...

*Cancel using PATCH*

`PATCH [Base]/Appointment/[id]`

         **payload**
         <?xml version="1.0" encoding="UTF-8"?>
         <Parameters xmlns="http://hl7.org/fhir">
           <parameter>
             <name value="operation"/>
             <part>
               <name value="type"/>
               <valueCode value="replace"/>
             </part>
             <part>
               <name value="path"/>
               <valueString value="status"/>
             </part>
             <part>
               <name value="value"/>
               <valueCode value="cancelled"/>
             </part>
           </parameter>
           <parameter>
             <name value="operation"/>
             <part>
               <name value="type"/>
               <valueCode value="add"/>
             </part>
             <part>
               <name value="path"/>
               <valueString value="Appointment"/>
             </part>
             <part>
               <name value="name"/>
               <valueCode value="comment"/>
             </part>
             <part>
               <name value="value"/>
               <valueCode value="cancelled because I'm feeling better"/>
             </part>
           </parameter>           
         </Parameters>

                  
Resulting cancelled Appointment:

    {
      "resourceType" : "Appointment",
      "id" : "proposed-appt1",
      "meta" : {
        "profile" : [
          "http://fhir.org/guides/argonaut-scheduling/StructureDefinition/appt-output"
        ]
      },
      "text" : {
      ...snip...
      },
      "status" : "cancelled",
      "comment" : "cancelled because I'm feeling better"
      "serviceType" : [
      ...snip...

