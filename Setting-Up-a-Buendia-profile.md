The buendia profile is used to load the chart's fields customized on a spreadsheet (**TODO** - Improve profile description)     

# Setting it up

## The Server

  * Log in the OpenMRS server and go into Administration section
  * Select **Manage Buendia Profiles** item under *Project Buendia* menu

On profile page, if no error message is been showing, the openmrs server configuration folder is correctly set up. Otherwise, if you got this message: `The Profile Manager directory does not exist. It must reside on /usr/share/buendia/profiles or on a directory specified in openmrs-runtime.properties file under profile_manager.profile_dir directive.`, please run the `tools/openmrs_setup` script to create the configuration folder (see more informations how to build the server [here](https://github.com/projectbuendia/buendia/blob/dev/openmrs/README.md#building-and-running-the-server)).

## Uploading and applying a profile

You can get a valid profile on the [profile project repository](https://github.com/projectbuendia/profiles). 

  * To upload a profile, please click on **Upload a CSV file** button and select the profile file you want to upload. The uploaded file will be validated:
 - If the file is valid, you'll see the `Success adding profile: XXX.csv` message and the uploaded profile on the profile grid. Then, select the uploaded profile and click on **apply**. This will load the profile changes into the server. If the file is not valid, please check the validation message error, fix the erros and upload it again. 

# Troubleshooting

If the server is not properly set up, here are some known message errors and how to tackle them:

 - The message `Cannot run program "XXX"`, such as XXX is `buendia-settings`, `buendia-profile-validate` or `buendia-profile-apply`, means that `tools/openmrs_setup` script did not execute successfully. Please run it again so that the missing script will be copied properly (see more informations how to build the server [here](https://github.com/projectbuendia/buendia/blob/dev/openmrs/README.md#building-and-running-the-server)).
 
 - The message `No module named MySQLdb` means that the Python driver for communication with MySQL server is not properly installed. Please, check [this site](https://dev.mysql.com/doc/connector-python/en/connector-python-installation.html) out to see how to install it.
 
 - If you got a message similar to this:
 
  ```
  Traceback (most recent call last):
    File "/usr/local/bin/buendia-profile-apply", line 5, in <module>
      import MySQLdb
    File "build/bdist.macosx-10.11-intel/egg/MySQLdb/__init__.py", line 19, in <module>
    File "build/bdist.macosx-10.11-intel/egg/_mysql.py", line 7, in <module>
    File "build/bdist.macosx-10.11-intel/egg/_mysql.py", line 6, in __bootstrap__
  ImportError: dlopen(~/.python-eggs/MySQL_python-1.2.3-py2.7-macosx-10.11-intel.egg-tmp/_mysql.so, 2): Library not loaded: libmysqlclient.18.dylib
    Referenced from: ~/.python-eggs/MySQL_python-1.2.3-py2.7-macosx-10.11-intel.egg-tmp/_mysql.so
    Reason: unsafe use of relative rpath libmysqlclient.18.dylib in ~/.python-eggs/MySQL_python-1.2.3-py2.7-macosx-10.11-intel.egg-tmp/_mysql.so with restricted binary
  ```
  
  and the server is running on Apple OS X El Capitan (10.11), the error is due Apple's System Integrity Protection.  This prevents programs in protected locations like `/usr` from calling a shared library that uses a relative reference to another shared library. Please, [this page on Stackoverflow](http://stackoverflow.com/questions/7375199/python-brew-and-mysqldb) and [this another page](http://stackoverflow.com/questions/31343299/mysql-improperly-configured-reason-unsafe-use-of-relative-path) give a good guess in how to solve it.
  
 - The error message `ImportError: No module named pkg_resources` means that the python module is not properly installed. This module is provided by [setuptools](https://pypi.python.org/pypi/setuptools/). Please, refer to its instructions to see how to install it.