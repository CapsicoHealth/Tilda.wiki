<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

# Cloning
It is common to create multiple tables with essentially the same layout. One data warehouse design pattern is to create a single table with all codes jammed into it along with a type. For example:

|pk    |type      |code       |description  |
|------|----------|-----------|-------------|
|-1    |N/A       |N/A        |Not Available|
|1     |SEX       |M          |Male         |
|2     |SEX       |F          |Female       |
|3     |SEX       |O          |Other        |
|4     |MARITAL   |M          |Married      |
|5     |MARITAL   |S          |Single       |
|6     |MARITAL   |D          |Divorced     |
|7     |MARITAL   |W          |Widowed      |

This approach has one main inconvenient in that another table may mistakenly have a foreign key that is technically correct (i.e., points to the "CODES" table), but is semantically incorrect (e.g., a marital status field points to a sex value). With Tilda, we always encourage proper typing and constraint definitions at the model level.

If you then implement such a coding system but separate all code types into their own tables, you will have to create many such tables, and over time, maintaining and keeping the design consistent becomes complicated.

```js
   ,{ "name":"CodeMaritalStatus"
     ,"referenceUrl":"https://www.hl7.org/fhir/valueset-marital-status.html"
     ,"tag":"Marital Status"
     ,"description":"Codeset data for ${TAG}: ${REFERENCE_URL}."
     ,"cloneAs":[
         { "name":"CodeGender"                   , "fullName":true, "description":"?{}", "referenceUrl":"https://www.hl7.org/fhir/valueset-administrative-gender.html"               , "tag":"Gender" }
        ,{ "name":"CodeRace"                     , "fullName":true, "description":"?{}", "referenceUrl":"http://hl7.org/fhir/us/core/STU5/StructureDefinition-us-core-race.html"     , "tag":"Race" }
        ,{ "name":"CodeEthnicity"                , "fullName":true, "description":"?{}", "referenceUrl":"http://hl7.org/fhir/us/core/STU5/StructureDefinition-us-core-ethnicity.html", "tag":"Ethnicity" }
        ,{ "name":"CodeReligion"                 , "fullName":true, "description":"?{}", "referenceUrl":"https://terminology.hl7.org/3.1.0/ValueSet-v3-ReligiousAffiliation.html"    , "tag":"Religious affinity" }
        ,{ "name":"CodeLanguage"                 , "fullName":true, "description":"?{}", "referenceUrl":"http://www.hl7.org/fhir/valueset-languages.html"                            , "tag":"Language" }
        ,{ "name":"CodeAddressUse"               , "fullName":true, "description":"?{}", "referenceUrl":"https://terminology.hl7.org/3.1.0/CodeSystem-v3-AddressUse.html"            , "tag":"Address Use" }
        ,{ "name":"CodeOrganizationType"         , "fullName":true, "description":"?{}", "referenceUrl":"http://hl7.org/fhir/R4B/valueset-organization-type.html"                    , "tag":"Organization Type" }
        ,{ "name":"CodeLocationOperationalStatus", "fullName":true, "description":"?{}", "referenceUrl":"https://terminology.hl7.org/3.1.0/ValueSet-v2-0116.html"                    , "tag":"location Operational Status" }
        ,{ "name":"CodeLocationForm"             , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-location-form.html"                         , "tag":"location Physical Type" }
        ,{ "name":"CodeLocationCharacteristic"   , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-location-characteristic.html"               , "tag":"location Characteristic" }
        ,{ "name":"CodeServiceCategory"          , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-service-category.html"                      , "tag":"Service Category" }
        ,{ "name":"CodeServiceType"              , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-service-type.html"                          , "tag":"Service Type" }
        ,{ "name":"CodeSpecialty"                , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-c80-practice-codes.html"                    , "tag":"specialty Code" }
        ,{ "name":"CodeProgram"                  , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-program.html"                               , "tag":"Program Code" }
        ,{ "name":"CodeParticipationType"        , "fullName":true, "description":"?{}", "referenceUrl":"https://terminology.hl7.org/3.1.0/CodeSystem-v3-ParticipationType.html"     , "tag":"Participant Type" }
        ,{ "name":"CodeEncounterSubjectStatus"   , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-encounter-subject-status.html"              , "tag":"Subject status" }
        ,{ "name":"CodeEncounterReason"          , "fullName":true, "description":"?{}", "referenceUrl":"https://build.fhir.org/valueset-encounter-reason.html"                      , "tag":"Encounter reason" }
        ,{ "name":"CodeDegreeLicenseCertificate" , "fullName":true, "description":"?{}", "referenceUrl":"https://terminology.hl7.org/4.0.0/ValueSet-v2-0360.html"                    , "tag":"Degree/License/Certificate" }
       ]
     ,"columns":[
         { "name":"code"      , "type":"STRING", "nullable":false, "size":  40, "description":"The code for ${TAG} as per ${REFERENCE_URL}." }
        ,{ "name":"system"    , "type":"STRING", "nullable":false, "size":1024, "description":"The system for this code, typically a URI."       }
        ,{ "name":"display"   , "type":"STRING", "nullable":false, "size": 256, "description":"The display value for this code." }
        ,{ "name":"definition", "type":"STRING", "nullable":true , "size":2048, "description":"The definition/description for this code." }
       ]
     ,"primary": { "autogen": true }
     ,"indices":[
          { "name":"Code"         , "columns":["code","system"]                             , "db": true }
         ,{ "name":"System"       , "columns":["system"], "orderBy":["code"]                , "db": true }
       ]
    }
```

  * **name**: the name that will be appended to the main object's name, so that if a main object is called "Organization" and a clone is defined as "xxx", the new cloned object will be called "Organizations_xxx".
  * **description**: a mandatory description for the cloned object. The placer "?{}" can be used to copy the description of the main object, so that if the main object's description is "blah blah" and the clone defined "?{} - And re-blah", then the cloned object's description will be "blah blah - And re-blah". This is useful to reuse base descriptions, yet customize the final description that is relevant to the cloned object.


