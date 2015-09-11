The core parts of the OpenMRS data model that we use are:
  - Personal details of patients: `PersonService` (`Person`, `PersonName`, `PersonAttribute`) and `PatientService` (`Patient`, `PatientIdentifier`)
  - Rooms or buildings where patients are placed: `LocationService` (`Location`)
  - Medical observations, such as vital signs and symptoms: `EncounterService` (`Encounter`, `Obs`)
  - Forms, for entering observations and customizing the UI: `FormService` (`Form`, `Field`, `FormField`)
  - Orders, such as treatments, medications, tests, or other procedures: `OrderService` (`Order`)
  - Clinicians, to identify who made observations or gave orders: `ProviderService` (`Provider`)
  - Concepts, which represent the observed information: `ConceptService` (`Concept`, `ConceptName`)

There is much more to these services, but we primarily use just these parts, and also simplify and consolidate them to some extent in our UX to keep things easy for our users.

## Patients

The OpenMRS `Person` class is used to represent personal details of both patients and clinicians.  The `Patient` class just extends this a bit by adding a patient identifier.

Only a few basic properties reside in the `Person` class itself, such as birthdate and gender.  Names are conveyed in `PersonName` objects because OpenMRS allows each person to have an unlimited number of names, one of which is marked as "preferred".  All other aspects of personal details are stored using instances of `PersonAttribute`, which is a generalized way of storing anything about a person — you can define arbitrary properties using `PersonAttributeType`.  For example, you could create a `PersonAttributeType` that means "favourite colour" and then a `PersonAttribute` that indicates that a particular patient's favourite colour is green.  In other words, each `Person` can have extra information represented in key-value pairs with a `PersonAttributeType` as the key and a `PersonAttribute` as the value.

Each patient can have an arbitrary number of identifiers, as well, to accommodate the possibility of patient records moving between or being linked to various electronic systems.  Similarly, you define a `PatientIdentifierType` and then add a `PatientIdentifier` to the patient specifying a `PatientIdentifierType` and the patient's identifier (a string) in that ID system.

## Locations

OpenMRS locations can have other locations as their parents, so locations can be arranged in an arbitrary tree hierarchy.  To keep things simple and easy to configure, Buendia assumes that there are just two levels in the tree.  For an Ebola center this represents tents within zones; in a hospital setting it could represent rooms within wards.  The top level typically corresponds to some kind of difference in the type of care that a patient is getting (e.g. in the ICU or not).

## Observations

In OpenMRS, all observations must take place within an `Encounter`, which is a record of a specific time and place that a particular clinician met with a particular patient.  It is assumed that only during such an encounter can a clinician observe symptoms, take measurements, ask questions of the patient, and so on.  OpenMRS will not let you store the fact that a patient has a temperature of 38.5°C unless you first create an encounter, specify the provider and location, indicate the type of encounter from a predetermined set, then within the encounter create an observation with "temperature in degrees Celsius" as the concept and 38.5 as the numeric value.

Buendia largely hides encounters, instead focusing on observations.

## Forms

Buendia uses OpenMRS forms to define data entry forms for entering observations.  The Buendia app supports just 5 types of questions corresponding to 5 data types:
  - Numeric: type a number into a text field
  - Text: type text into a large text field (for long-form prose and notes)
  - Select one: tap one of a set of buttons showing the available choices
  - Select multiple: toggle on any number of buttons in a group of buttons showing the available choices
  - Yes or no: given "Yes" and "No" buttons, tap one

## Charts

