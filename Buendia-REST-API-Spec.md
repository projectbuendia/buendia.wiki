# Out of date
**Note**: this is out of date as a result of recent sync changes. Tracking issue: [#32](https://github.com/projectbuendia/buendia/issues/32)

# Summary
This document contains the Buendia REST API specification. Throughout the document a specific syntax is used to compactly describe a family of possible URLs. This syntax is defined as follows:

| Syntax | Meaning                     |
| ------ | :-------------------------- |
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
    <td>/charts[?v=full]
    <td>Returns the existing chart definitions (stored as OpenMRS Forms on the server).  Without `?v=full`, just returns the name and version number of each chart; with `?v=full`, returns the complete definition of each chart.
<tr valign="top">
    <td>GET
    <td>/charts/{UUID}[?v=full]
    <td>Returns the chart definition with the given UUID.  Without `?v=full`, just returns the name and version number of the chart; with `?v=full`, returns the complete definition of the chart.
<tr></tr>

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/ConceptResource.java">
ConceptResource</a>
<tr valign="top">
    <td>GET
    <td>/concepts[?locales={en,...}]
    <td>Returns every concept that is present in at least one form.
<tr valign="top">
    <td>GET
    <td>/concepts/{UUID}[?locales={en,...}]
    <td>Returns the concept with the given UUID.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/LocationResource.java">
LocationResource</a>
<tr valign="top">
    <td>GET
    <td>/locations
    <td>Returns all locations.
<tr valign="top">
    <td>GET
    <td>/locations/{UUID}
    <td>Returns the location with the given UUID.
<tr valign="top">
    <td>POST
    <td>/locations
    <td>Creates a new location. Warning: This endpoint is not well tested.
<tr valign="top">
    <td>POST
    <td>/locations/{UUID} 
    <td>Updates the location with the given UUID. Warning: This endpoint is not well tested.
<tr valign="top">
    <td>DELETE
    <td>/locations/{UUID} 
    <td>Deletes the location with the given UUID. Warning: This endpoint is not well tested.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/PatientEncountersResource.java">
PatientEncountersResource</a>
<tr valign="top">
    <td>GET
    <td>/encounters[/{UUID}]
    <td>Returns all patient encounters, or the patient encounter with the given UUID.
<tr valign="top">
    <td>POST
    <td>/encounters
    <td>Creates a new patient encounter. Ideally, patient encounters should be created by XForm submissions, but this endpoint allows clients to circumvent using XForms.  WARNING: the data format for posting observations is different from the data format in which observations are returned.  (This needs to be fixed; see the source code for more details.)

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/PatientResource.java">
PatientResource</a>
<tr valign="top">
    <td>GET
    <td>/patients[?q={query}]
    <td>Returns all patients, optionally filtering by a search term. If a search term is provided, the server performs a substring search on the patient's full name.
<tr valign="top">
    <td>GET
    <td>/patients[?id={ID}]
    <td>Returns the patient with the given ID, if there is such a patient.
<tr valign="top">
    <td>GET
    <td>/patients/{UUID}
    <td>Returns the patient with the given UUID.
<tr valign="top">
    <td>POST
    <td>/patients
    <td>Creates a new patient.
<tr valign="top">
    <td>POST
    <td>/patients/{UUID} 
    <td>Updates the patient with the given UUID.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/UserResource.java">
UserResource</a>
<tr valign="top">
    <td>GET
    <td>/users[?q={query}] 
    <td>Returns all users, optionally filtered by a query term. If a query term is provided, the server will perform a substring search on the user's full name.
<tr valign="top">
    <td>GET
    <td>/users/{UUID}
    <td>Returns the user with the given UUID.
<tr valign="top">
    <td>POST
    <td>/users
    <td>Creates a new user.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/XformInstanceResource.java">
XformInstanceResource</a>
<tr valign="top">
    <td>POST
    <td>/xforminstances
    <td>Submits a filled-in XForm.

<tr><td colspan=3>&nbsp;
<tr><td colspan=3><a href="https://github.com/projectbuendia/buendia/tree/dev/projectbuendia.openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices/rest/XformResource.java">
XformResource</a>
<tr valign="top">
    <td>GET
    <td>/xforms[/{UUID}][?v=full]
    <td>Returns all forms, or the form with the given UUID.

</table>


# Possible outcomes
| HTTP Code | Used in situation where
| :-------- | :----------------------
| 200 OK | the request was correct and successful
| 201 Created | a POST request to create a resource was successful
| 400 Bad Request | the request contained unknown parameters or illegitimate values
| 401 Unauthorized | user could not be authenticated
| 403 Forbidden | user was authenticated but the server will not authorize the request
| 404 Not Found | the request referred to an unknown entity
| 405 Method Not Allowed | the HTTP method used is not supported by the requested endpoint
| 500 Server Error | the request caused an unexpected error