OpenMRS provides a large and quite complex data model for medical records.  The data is stored (using Hibernate) in a SQL database; Buendia deployments configure OpenMRS to use MySQL.

## Services and models

The OpenMRS API consists mainly of **service interfaces**, each of which provides access to instances of related **model classes**.  For example, there is a `Person` model class, and among other properties it has a birthdate accessed via `getBirthdate()` and `setBirthDate(Date)`.  There is a corresponding `PersonService` interface for getting `Person` objects from the database and storing them into the database, and the implementation of this interface is obtainable from the global `Context` object.  Thus, setting the birthdate of an existing `Person` looks like this:

```
PersonService service = Context.getPersonService();

// Get a person by integer ID.  PersonService provides various
// methods for retrieving or searching by other criteria.
Person person = service.getPerson(123);

// Make changes in memory, not yet committed to the database.
person.setBirthdate(new Date(2000, 1, 1));

// The service will now validate the data, then store it.
service.savePerson(person);
```

The model classes and services all follow this basic pattern.  Useful places to look for information:
  - Descriptions of all the service interfaces: [JavaDoc for org.openmrs.api](http://resources.openmrs.org/doc/org/openmrs/api/package-summary.html)
  - Service implementations: [GitHub in org.openmrs.api.impl](https://github.com/openmrs/openmrs-core/tree/master/api/src/main/java/org/openmrs/api/impl)
  - Validation rules: [GitHub in org.openmrs.validator](https://github.com/openmrs/openmrs-core/tree/master/api/src/main/java/org/openmrs/validator)

## 

The core parts of the OpenMRS data model that we use are:
  - Personal details of patients: `PersonService` (`Person`, `PersonName`, `PersonAttribute`) and `PatientService` (`Patient`, `PatientIdentifier`)
  - Rooms or buildings where patients are placed: `LocationService` (`Location`)
  - Medical observations, such as vital signs and symptoms: `EncounterService` (`Encounter`, `Obs`)
  - Forms, for entering observations and customizing the UI: `FormService` (`Form`, `Field`, `FormField`)
  - Orders, such as treatments, medications, tests, or other procedures: `OrderService` (`Order`)
  - Clinicians, to identify who made observations or gave orders: `ProviderService` (`Provider`)
  - Concepts, which represent the observed information: `ConceptService` (`Concept`, `ConceptName`)

There is much more to these services, but we primarily use just these parts, and also simplify and consolidate them to some extent in our UX to keep things easy for our users.