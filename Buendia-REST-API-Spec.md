# Summary
This document contains the Buendia REST API specification. Throughout the document a specific syntax is used to compactly describe a family of possible URLs. This syntax is defined as follows:

| Syntax | Meaning                     |
| ------ | --------------------------- |
| {x}    | x is a variable             |
| [x]    | x is optional               |
| x,...  | x is a comma-separated list |

# Endpoints
Basic details about every endpoint supported by the Buendia server are listed below. For each endpoint, you can find more information about the expected input and output in the class-level comments for each resource by referring to class- and method-level comments of the Resource classes (this ensures that this document stays relatively up-to-date with the code).

* **Resource** - the class responsible for handling the request, which also maps to the return type; all resources are contained in the org.openmrs.projectbuendia.webservices.rest package
* **Method** - the HTTP method
* **Endpoint** - the URL, prefixed with root: http://server:9000/openmrs/ws/rest/v1/projectbuendia
* **Description** - the operation performed

| Resource | Method | Endpoint | Description
| -------- | ------ | -------- | -----------
| ChartResource | GET | /chart[?v=full] | Returns the forms deemed relevant for the client (currently hardcoded on the server).
| ChartResource | GET | /chart/{UUID}[?v=full] | Returns the form with the given UUID.
| ConceptResource | GET | /concept[?locales={en,...}] | Returns every concept present in at least one form.
| ConceptResource | GET | /concept/{UUID}[?locales={en,...}] | Returns the concept with the given UUID.
| LocationResource | GET | /location | Returns all locations.
| LocationResource | GET | /location/{UUID} | Returns the location with the given UUID.
| LocationResource | POST | /location | Creates a new location. Warning: This endpoint is relatively untested.
| LocationResource | POST | /location/{UUID} | Updates the location with the given UUID. Warning: This endpoint is relatively untested.
| LocationResource | DELETE | /location/{UUID} | Deletes the location with the given UUID. Warning: This endpoint is relatively untested.
| PatientEncountersResource | GET | /patientencounters[/{UUID}] | Returns all patient encounters, or the patient encounter with the given UUID.
| PatientEncountersResource | POST | /patientencounters | Creates a new patient encounter. Ideally, patient encounters should be created by XForm submissions, but this endpoint allows clients to circumvent using XForms.
| PatientResource | GET | /patient[?q={query}] | Returns all patients, optionally filtering by a search term. If search term is provided, server perform a substring search by family name, given name, and identifier.
| PatientResource | GET | /patient/{UUID} | Returns the patient with the given UUID.
| PatientResource | POST | /patient | Creates a new patient.
| PatientResource | POST | /patient/{UUID} | Updates the patient with the given UUID.
| UserResource | GET | /user[?q={query}] | Returns all users, optionally filtered by a query term. If query term is provided, the server will perform a substring search on the user's full name.
| UserResource | GET | /user/{UUID} | Returns the user with the given UUID.
| UserResource | POST | /user | Creates a new user.
| XformInstanceResource | POST | /xforminstance | Submits a filled-in XForm.
| XformResource | GET | /xform[/{UUID}][?v=full] | Returns all forms, or the form with the given UUID.

# Possible outcomes
| HTTP Code | Used in situation where
| --------- | -----------------------
| 200 OK | the request was correct and successful
| 201 Created | a POST request to create a resource was successful
| 400 Bad Request | the request contained unknown parameters or illegitimate values
| 401 Unauthorized | user could not be authenticated
| 403 Forbidden | user was authenticated but the server will not authorize the request
| 404 Not Found | the request referred to an unknown entity
| 405 Method Not Allowed | the HTTP method used is not supported by the requested endpoint
| 500 Server Error | the request caused an unexpected error