# Summary
This document gives a high-level overview of the Buendia software architecture and its individual components.

# Overview
The system consists of these software components, described in detail in later sections:
* **OpenMRS Server** - an open-source medical records system running on Tomcat that is designed for extensibility, data uniformity, and ease of data collection
* **Buendia Server Module** - an OpenMRS module used to provide a custom REST interface to OpenMRS data
* **Buendia Android Client** - Android application for recording and viewing patient records

There may be more than one client, but there should be only one server.  Clients communicate with the Buendia module via REST API calls (see the [[Buendia REST API Spec]] for details).

# OpenMRS Server
## Overview
[OpenMRS](http://openmrs.org/) is an open-source medical records system written in Java. It is designed to be modular, allowing developers to deploy and manage "modules" that add additional functionality. It runs in a Java servlet container (this project uses Tomcat) and stores its data in a relational database (this project uses MySQL).

In the database, there is a SQL table for patients, a table for providers (i.e. clinicians), and so on.  Patient health data of all different types is primarily kept one big table of **observations**.  For example, "the patient's temperature was 37.3 degrees C at 10:00 am today" is stored as an observation with "temperature" as the **concept**, 37.3 as the value, and 10:00 am as the timestamp.  All concepts are numerically coded and generally come from a standard **concept dictionary** (for example, [MVP/CIEL](https://wiki.openmrs.org/display/docs/Getting+and+Using+the+MVP-CIEL+Concept+Dictionary), which is the basis of the Buendia concept dictionary).  In MVP/CIEL, "patient's temperature in degrees Celsius" is represented by the code 5088, which would be consistent across all systems using MVP/CIEL even if "temperature" is displayed in different ways or different languages.  Each concept has a unique id (UUID), a datatype (in this case, numeric), and can have relationships to other concepts (e.g. "nosebleed" might be a specialization of a "bleeding" concept).

## Rationale for Use in Buendia
Using OpenMRS means that Buendia is built on top of a community standard and provides the benefits of standard concept dictionaries, extensibility, and built-in ODK integration for ease of data entry.

## Buendia Customizations
The project has intentionally avoided modifying the OpenMRS core code; instead it provides the necessary custom functionality by adding the [[server module|Architecture#Buendia-Server-Module]], some new concepts in the database (that have mostly been added back to the standard concept dictionaries), and some custom ODK forms in the database, described below.

## Custom Forms
To support Buendia, the following custom ODK forms are installed in OpenMRS when the database is first initialized:
* Chart Display Order (defines the set and order of concepts to display in the patient's chart)
* Chart Top Section (defines the set of "vitals" displayed for a patient in the patient's chart)
* Clinical Observation (defines the "encounter form" used when recording observations for a patient)
* Test Results (defines the [PCR](http://en.wikipedia.org/wiki/Polymerase_chain_reaction) form used when recording test results for an Ebola patient)

Note that all of these forms are Ebola-specific, but the use of OpenMRS means that they can be easily replaced with forms that suit other use cases.

# Buendia Server Module
The Buendia server module (denoted in some places throughout the project as an "omod") can be found in buendia/projectbuendia.openmrs/omod. The module defines [[a custom REST API|Buendia REST API Spec]] that provides a layer of abstraction between OpenMRS and clients. Although OpenMRS already has a REST API, we designed a custom REST API for this project with the following motivations:
* The existing OpenMRS REST API operates on data objects at the level of OpenMRS's data model, whereas we sometimes need to perform several of these smaller operations in a single transaction.  For example, adding a new clinician to the system consists of adding a Person, a PersonName, a User, and a Provider at the OpenMRS level.
* The backend could potentially be moved from OpenMRS to another system, maintaining the same or a similar API.
* Using a custom API allows us to work around bugs in OpenMRS and perform additional handling such as custom preprocessing of submitted ODK forms.
* Using a custom API reduces our sensitivity to OpenMRS updates (the API can remain stable while OpenMRS changes).

# Android Client
The Buendia Android client is an Android app (in the [client](https://github.com/projectbuendia/client) repository) that provides a human interface to view and edit patient records. The human interface is designed with Ebola treatment centers in mind, so it contains large touch targets, large text, and a limited need to type in information, which makes the app usable while wearing PPE (personal protective equipment).

The Android client complements the extensibility of the Buendia server by embedding a customized, library version of [ODK](https://opendatakit.org/), which is normally standalone. This gives the client the capability to load ODK forms defined on the OpenMRS server and display forms with customizations we have made to improve visibility and usability.

See the [[Client Overview]] for more about the Android client.

# Client/Server Model
For proper operation, the client needs to be configured with a server URL as well as username and password to authenticate REST API calls.

The server is considered the single source of truth for data, and clients [[periodically sync with the server|Client Sync]] to retrieve data. When, for example, a patient is added on a single client:
* The client makes a REST API call to the patient creation endpoint in the Buendia Server module
* The server accepts or rejects the new patient
 * If the request was successful, the client updates its local database
 * If the request was unsuccessful, the client does not add the patient locally
* If the patient was added, clients will download the patient from the server during their next sync (within 5 minutes)

This general procedure applies for all communication between the clients and the server: clients always wait on the server to return successful responses (200 or 201 HTTP response codes) before updating local data, and data is never directly transferred from client to client.

# Offline/Online Operation
Buendia is designed for potentially low-power, low-connectivity environments. If the server is unavailable, the client app is mostly functional--users can log in, search or filter through patients, and view patient charts. Notably, however, users cannot add data, whether it be users, patients, or most crucially, observations. With [[some effort|Full Offline Support]], these operations may be possible in the future.