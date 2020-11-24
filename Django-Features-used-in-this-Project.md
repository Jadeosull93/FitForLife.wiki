# Required Packages

## Installing pillow
* pip install pillow

## Crispy Forms
* pip3 install django-crispy-forms

## Setting up django-allauth
* pip install django-allauth
* We now modify the settings.py file
* allauth requires these for backend authentication,we are just following the allauth documentation here<br/>
`AUTHENTICATION_BACKENDS = [`<br/> 
    `# Needed to login by username in Django admin, regardless of `allauth``<br/>
    `'django.contrib.auth.backends.ModelBackend',`<br/>
    `# `allauth` specific authentication methods, such as login by e-mail`<br/>
    `'allauth.account.auth_backends.AuthenticationBackend',`<br/>
    `]`<br/>
* We now add a few apps that allauth can use into the apps section of settings.py<br/>
`    'django.contrib.sites',`<br/>
    `'allauth',`<br/>
    `'allauth.account',`<br/>
    `'allauth.socialaccount',`<br/>
* We then add a Site ID:<br/>
`SITE_ID = 1`<br/>
* we add a path to the urls files urls.py for **allauth.urls** as this contains the headers for allauth functionality <br/>
`urlpatterns = [`<br/>
    `path('products/', include('products.urls')),`<br/>
    `path('admin/', admin.site.urls),`<br/>
    `path('accounts/', include('allauth.urls')),`<br/>
`]`<br/>



# Creating the Plans App
* python manage.py startapp plans # this is an application which will display available Fit For Life Plans.
* This creates a new plans directory

# Creating the Workout App
* python manage.py startapp workouts # this is an application that holds the workout routines used by the various plans.
* This creates a new plans directory


# Context Processors
* The context processor is responsible for making the contents of the cart available to all application apps
* A context processor has a simple interface:
* it’s a Python function that takes one argument,
* An HttpRequest object, and returns a dictionary that gets added to the template context.
* Each context processor must return a dictionary.
* In the FFL project I use a context processor to make the contents of the cart available to all apps in the application.

## Adding our context processor to the settings file<br/>
`'context_processors': [`<br/>
`'django.template.context_processors.debug',`<br/>
`'django.template.context_processors.request',`<br/>
`'django.contrib.auth.context_processors.auth',`<br/>
`'django.contrib.messages.context_processors.messages',`<br/>
`'django.template.context_processors.media',`<br/>
`'cart.contexts.cart_contents',`<br/>
`]`<br/><br/>


# Setting up the Admin Environment
## Super User
* python manage.py createsuperuser
* adminuser/django_149

# Date and Time
How to get a week number for a give date: datetime.date(2010, 6, 16).isocalendar()[1]. [See](https://docs.python.org/3/library/datetime.html#datetime.date.isocalendar)


# Webhooks
* [Webhooks](https://medium.com/@raiderrobert/how-to-make-a-webhook-receiver-in-django-1ce260f4efff)
