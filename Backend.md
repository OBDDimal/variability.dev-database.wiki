# General
Important thrid party lib: Django-Rest for communication with frontend.

## User Model
Custom user model ...

## Tokens
Describe how a token for e.g. account activation is created.

## FileUpload
Handle upload and passing of e.g. tags.

## Transpiler
Transpiler for : 
 - XML to JSON
 - JSON to G6
 - Old: JSON to Graphology
 - ... 


## Third Party Libs
Other third party libs used:

### Simple JWT
Handling of JWT access and refresh tokens with REST. You can find more details, here: [Django-Rest-Framework-SimpleJWT.](https://django-rest-framework-simplejwt.readthedocs.io/en/latest/index.html)

### Django-Extension
Since performing jobs on hourly/daily/weekly/... basis is not build-in in django, we
use [Django-Extension](https://django-extensions.readthedocs.io/en/latest/#) for job scheduling in python.

**Jobs do not run automatically!** You must either run a job manually specifying the exact time on which the command is to be run, or use [crontab](https://www.linuxwiki.de/crontab)


## Tests
What is tested ?and whats not?
