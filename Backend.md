This the backend page for `core`. You like the backend now.

## General Structure
If you want to create a new app for the `core` component (which is also an app) you need to ...
### Env

### Endpoints

#### Authentication
- auth/login
- auth/register
- auth/refresh

#### User
- user

#### Files
- files

#### Tags
- tags

### Django-Rest framework
`serizalizers.py`
## Admin Panel
We chose to have one `admin.py` file which controls all apps of the `core` component

## User Model
In General there are four ways to extend the existing User model. You could use a proxy model, One-to-One Link or extend the `AbstractUser` or `AbstractBaseUser` (more details, see [here](https://docs.djangoproject.com/en/4.0/topics/auth/customizing/#extending-the-existing-user-model)). 
We chose to extend the `AbstractBaseUser` because it is an entirely new user model and the only good way to customize the authentication process to use the email adress instead of the username for validation. This was a mandatory requirement.
To overwrite the default user model, reference the new user model in `AUTH_USER_MODEL` in `settings.py`. 
When working with the new model, always ensure that **you do not import** the default User from *django.contrib.auth.models* to avoid problems. We also created a new manager class for the user which extends `BaseUserManager` to control the creation of a new user, staffuser or superuser.

### Forms.py
The `forms.py` in `backend/core/user` is only for overwriting the existings forms which are used by default in the admin panel.
We can't use the existings forms because they all require an user attribute `username` which we don't have.

### Viewsets.py
This holds the view `ActivateUserViewSet` which is accessd when a inactive user tries to activate the account by clicking on the link in the received activation email.


# Tokens
We use cryptographically signed values to create unique tokens, for example in the *user activation process*. 
In `backend/core/auth/tokens.py` you can find two classes. `encode_user_to_token` encodes a given user to an urlsafe String and the other methods reverts this. The two methods use the [Django built in signing API](https://docs.djangoproject.com/en/4.0/topics/signing/) and uses the `SECRET_KEY` from `settings.py`.

# File Upload
Handle upload and passing of e.g. tags.

# Transpiler
Transpiler for : 
 - XML to JSON
 - JSON to G6
 - Old: JSON to Graphology
 - ... 


# Third Party Libs
Other third party libs used:

## Simple JWT
Handling of JWT access and refresh tokens with REST. You can find more details, here: [Django-Rest-Framework-SimpleJWT.](https://django-rest-framework-simplejwt.readthedocs.io/en/latest/index.html)

## Django-Extension
Since performing jobs on hourly/daily/weekly/... basis is not build-in in django, we
use [Django-Extension](https://django-extensions.readthedocs.io/en/latest/#) for job scheduling in python.

**Jobs do not run automatically!** You must either run a job manually specifying the exact time on which the command is to be run, or use [crontab](https://www.linuxwiki.de/crontab)


# Tests
What is tested ?and whats not?

