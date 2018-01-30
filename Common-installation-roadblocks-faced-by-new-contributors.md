Here is a list of common installation roadblocks faced by new contributors on GraphSpace and how they can solved. Hope it helps. 

**Note:** Try to include information about the OS used if possible.

### Bower Not Found!

If you get an error log which ends in `install.sh: 5: install.sh: bower: not found`, please install [bower](https://bower.io/) and then run `sudo bower install`. 

```
Using /home/lohani/open-source/GraphSpace_Venv/lib/python2.7/site-packages
Finished processing dependencies for GraphSpace-Server==1.2.0
System check identified some issues:

WARNINGS:
?: (1_8.W001) The standalone TEMPLATE_* settings were deprecated in Django 1.8 and the TEMPLATES dictionary takes precedence. You must put the values of the following settings into your default TEMPLATES dict: TEMPLATE_DEBUG.
Operations to perform:
  Apply all migrations: admin, contenttypes, auth, sessions
Running migrations:
  No migrations to apply.
install.sh: 5: install.sh: bower: not found

```