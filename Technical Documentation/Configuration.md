## Installation

### Create a virtualenv

```
virtualenv env
source env/bin/activate
deactivate
```

### Installation of requirements

`pip install -r requirements.txt`

### Apply migrations

`python src/manage.py migrate`

### Run server

`python src/manage.py runserver`

## Email configuration

The configuration of the mail server can be found in the file `src/Dashboard/settings.py`

```
# Emails Settings

DEFAULT_FROM_EMAIL = 'dev@dashboard.com'
DEFAULT_SEND_EMAIL = 'dev@dashboard.com'
EMAIL_USE_TLS = True
EMAIL_PORT = 587
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = 'dev@dashboard.com'
EMAIL_HOST_PASSWORD = 'fakepassword'
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
```

# Applications

Several applications have been created to organize this project. We can find them in the file `src/Dashboard/settings.py`

```
INSTALLED_APPS = [
    'HomePage',
    'DashboardPage',
    'SupportPage',
    'Accounts',
    'Widgets',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'widget_tweaks',
]
```

# Tests

This web application can be tested via unit tests.

`cd src && python manage.py test [SPECIFIC APP]`

```
python manage.py test
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
......
----------------------------------------------------------------------
Ran 6 tests in 0.037s

OK
Destroying test database for alias 'default'...
```

The test files are located in each application folder in the `tests_views.py` and `tests_models.py` files.
