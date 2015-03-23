# Summary
This document contains the Buendia REST API specification. Throughout the document a specific syntax is used to compactly describe a family of possible URLs. This syntax is defined as follows:

| Syntax | Meaning                     |
| ------ | --------------------------- |
| {x}    | x is a variable             |
| [x]    | x is optional               |
| x,...  | x is a comma-separated list |

# Endpoints
Basic information about each endpoint supported by the Buendia server are listed below; for more details about each one, consult the Javadoc for the corresponding Resource class.

* **Resource**: the class responsible for handling the request; all resource classes are contained in the org.openmrs.projectbuendia.webservices.rest package
* **Method**: the HTTP method
* **Endpoint**: the URL path; prefix this with `http://server:9000/openmrs/ws/rest/v1/projectbuendia` to form the complete URL
* **Description**: the operation performed

<table>
<tr><th align="left" colspan=3 style="background: #ff0000">Resource
<tr><th align="left">Method
    <th align="left">Endpoint
    <th align="left">Description

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/ChartResource.java">
ChartResource</a>
<tr valign="top">
    <td>GET
    <td>/chart[?v=full]
    <td>Returns the forms deemed relevant for the client (currently hardcoded on the server).
<tr valign="top">
    <td>GET
    <td>/chart/{UUID}[?v=full]
    <td>Returns the form with the given UUID.
<tr></tr>

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/ConceptResource.java">
ConceptResource</a>
<tr valign="top">
    <td>GET
    <td>/concept[?locales={en,...}]
    <td>Returns every concept present in at least one form.
<tr valign="top">
    <td>GET
    <td>/concept/{UUID}[?locales={en,...}]
    <td>Returns the concept with the given UUID.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/LocationResource.java">
LocationResource</a>
<tr valign="top">
    <td>GET
    <td>/location
    <td>Returns all locations.
<tr valign="top">
    <td>GET
    <td>/location/{UUID}
    <td>Returns the location with the given UUID.
<tr valign="top">
    <td>POST
    <td>/location
    <td>Creates a new location. Warning: This endpoint is not well tested.
<tr valign="top">
    <td>POST
    <td>/location/{UUID} 
    <td>Updates the location with the given UUID. Warning: This endpoint is not well tested.
<tr valign="top">
    <td>DELETE
    <td>/location/{UUID} 
    <td>Deletes the location with the given UUID. Warning: This endpoint is not well tested.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/PatientEncountersResource.java">
PatientEncountersResource</a>
<tr valign="top">
    <td>GET
    <td>/patientencounters[/{UUID}]
    <td>Returns all patient encounters, or the patient encounter with the given UUID.
<tr valign="top">
    <td>POST
    <td>/patientencounters
    <td>Creates a new patient encounter. Ideally, patient encounters should be created by XForm submissions, but this endpoint allows clients to circumvent using XForms.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/PatientResource.java">
PatientResource</a>
<tr valign="top">
    <td>GET
    <td>/patient[?q={query}] 
    <td>Returns all patients, optionally filtering by a search term. If a search term is provided, the server perform a substring search by family name, given name, and identifier.
<tr valign="top">
    <td>GET
    <td>/patient/{UUID}
    <td>Returns the patient with the given UUID.
<tr valign="top">
    <td>POST
    <td>/patient
    <td>Creates a new patient.
<tr valign="top">
    <td>POST
    <td>/patient/{UUID} 
    <td>Updates the patient with the given UUID.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/UserResource.java">
UserResource</a>
<tr valign="top">
    <td>GET
    <td>/user[?q={query}] 
    <td>Returns all users, optionally filtered by a query term. If a query term is provided, the server will perform a substring search on the user's full name.
<tr valign="top">
    <td>GET
    <td>/user/{UUID}
    <td>Returns the user with the given UUID.
<tr valign="top">
    <td>POST
    <td>/user
    <td>Creates a new user.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/XformInstanceResource.java">
XformInstanceResource</a>
<tr valign="top">
    <td>POST
    <td>/xforminstance
    <td>Submits a filled-in XForm.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/XformResource.java">
XformResource</a>
<tr valign="top">
    <td>GET
    <td>/xform[/{UUID}][?v=full]
    <td>Returns all forms, or the form with the given UUID.

</table>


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