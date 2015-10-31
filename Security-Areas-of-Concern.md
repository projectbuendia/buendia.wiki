Areas of concern and potential vulnerabilities:

## Server security

* openmrs_setup script chmod’s a directory to 777 and puts a `utils.sh` file there
* use of strong root passwords and control of who has access to them (especially for servers with real patient data on them)
* use of shared and weak OpenMRS log-in credentials and who has access to them (especially for servers with real patient data on them)
* profile loading includes javascript that is run in a webview on the client
* no client input validation (@rodrigo - where are you referring to? the ODK forms? or somewhere else?)
* is data encrypted in server at database or filesystem level?

## Network security

* is data secure in the air? do tablets talk to server via SSL?

## Tablet security

* is SQL Lite database encrypted on tablets at database or filesystem level?
* PIN to unlock tablets? (at Android OS level)
* PIN within app to log in as a user?
* Automatic log out after a period of inactivity?