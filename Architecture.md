# Architecture Overview
## Summary
This document gives a high-level overview of the Buendia software architecture and its individual components.
## Table of Contents

* Architecture
* OpenMRS Server
 * Overview
 * Rationale for Use in Buendia
 * Buendia Customizations
 * Custom Forms
* Buendia Server Module
* Android Client
* Client/Server Model
* Offline/Online Operation

## Overview
The system is comprised of the following components, described in detail in later sections:
* **OpenMRS Server** - an open-source medical records system running on Tomcat that is designed for extensibility, data uniformity, and ease of data collection
* **Buendia Server Module** - an OpenMRS module used to provide a custom interface to OpenMRS data
* **Buendia Android Client** - Android application for recording and viewing patient records; there may be more than one client, but (currently) there should be only one server

Clients communicate with the Buendia module via REST API calls. A full specification for client/server communication is available [[here|Buendia REST API Spec]].

## OpenMRS Server
### Overview
[OpenMRS](http://openmrs.org/) is an open-source medical records system that runs on Tomcat. It is designed to be modular, allowing developers to deploy and manage "modules" which add additional functionality. 

Medical records in OpenMRS are stored primarily in the form of [ODK](https://opendatakit.org/) forms populated with "concepts." A concept is simply an input field with surrounding metadata that provides context and relates the field to other fields. For example, consider a concept "nosebleed". This concept would have a unique id (UUID), a datatype (likely Boolean), and possible relationships to other concepts (in this case, it might be a specialization of a "bleeding" concept). Concepts are generally taken from standard medical dictionaries, to ensure uniformity of data collection (for example, [MVP/CIEL](https://wiki.openmrs.org/display/docs/Getting+and+Using+the+MVP-CIEL+Concept+Dictionary), which is the basis of the Buendia concept dictionary).

### Rationale for Use in Buendia
Using OpenMRS means that Buendia is built on top of a community standard and provides the benefits of standard concept dictionaries, extensibility, and built-in ODK integration for ease of data entry.

### Buendia Customizations
Unlike other Buendia components, the OpenMRS code was not customized as part of the project. The only customizations provided are the [[server module|Buendia Server Module]], some new concepts (that have mostly been added back to the standard concept dictionaries), and some custom ODK forms, described below.

### Custom Forms
To support Buendia, the following custom ODK forms are installed in OpenMRS when the database is first initialized:
* Chart Display Order (defines the set and order of concepts to display in the patient's chart)
* Chart Top Section (defines the set of "vitals" displayed for a patient in the patient's chart)
* Clinical Observation (defines the "encounter form" used when recording observations for a patient)
* Test Results (defines the [PCR](http://en.wikipedia.org/wiki/Polymerase_chain_reaction) form used when recording test results for an Ebola patient)

Note that all of these forms are Ebola-specific, but the use of OpenMRS means that they can be easily replaced with forms that match other use cases (e.g. Lhasa Fever, MDR-TB).

## Buendia Server Module
The Buendia server module (denoted in some places throughout the project as an "omod") can be found in buendia/projectbuendia.openmrs/omod. The module defines [[a REST API|Buendia REST API Spec]], built on top of OpenMRS' existing REST API, that provides a layer of abstraction between OpenMRS and clients. This has a few advantages:
* The backend could potentially be moved from OpenMRS to another system, maintaining the same or a similar API
* Using a custom REST API gives us the freedom to perform some handling OpenMRS ordinarily wouldn't, such as custom preprocessing of submitted ODK forms
* Less sensitivity to OpenMRS updates (the API can remain stable while OpenMRS changes)

## Android Client
The Buendia Android client is a standard Android app (in the [client](https://github.com/projectbuendia/client) repository) which provides an interface to the Buendia server data. The interface is designed with Ebola treatment centers in mind, so it contains large touch targets, large text, and a limited need to type in information, which is crucial for operating the app while in full protective gear (PPE).

The Android client complements the extensibility of the Buendia server by embedding a customized, library version of [ODK](https://opendatakit.org/), which is normally standalone. This gives the client the capability to load ODK forms defined on the OpenMRS server, and, since we have provided a number of customizations, we were able to provide custom visualizations of ODK components, which can continue to be expanded in the future to provide even more functional forms.

Additional details about the Android client are available [[here|Client Overview]].

## Client/Server Model
Each client defines a server URL as well as username and password to authenticate REST API calls, which must be configured correctly for proper operation.

Currently, the server is considered the single source of truth for data, and clients [[periodically sync with the server|Android Client Sync]] to retrieve data. When, for example, a patient is added on a single client:
* The client makes a REST API call to the patient creation endpoint in the Buendia Server module
* The server accepts or rejects the new patient
 * If the request was successful, the client updates its local database
 * If the request was unsuccessful, the client does not add the patient locally
* If the patient was added, clients will download the patient from the server during their next sync (within 5 minutes)

This general procedure applies for all communication between the clients and the server: clients always wait on the server to return successful responses (200 or 201 HTTP response codes) before updating local data, and data is never directly transferred from client to client.

## Offline/Online Operation
Buendia is designed for potentially low-power, low-connectivity environments. If the server is unavailable, the client app is mostly functional--users can log in, search or filter through patients, and view patient charts. Notably, however, users cannot add data, whether it be users, patients, or most crucially, observations. With [[some effort|Full Offline Support]], these operations may be possible in the future.