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

The model classes and services all follow this basic pattern.  Handy places to look for information:
  - Descriptions of all the service interfaces: [JavaDoc for org.openmrs.api](http://resources.openmrs.org/doc/org/openmrs/api/package-summary.html)
  - Service implementations: [org.openmrs.api.impl.* on GitHub](https://github.com/openmrs/openmrs-core/tree/master/api/src/main/java/org/openmrs/api/impl)
  - Validation rules: [org.openmrs.validator.* on GitHub](https://github.com/openmrs/openmrs-core/tree/master/api/src/main/java/org/openmrs/validator)
  - [OpenMRS Talk](https://talk.openmrs.org/), where you can ask technical questions and search previous discussions

See [[OpenMRS and Buendia]] for more on how we make use of the OpenMRS data model in this project.