[Main Page](https://github.com/Jadeosull93/FitForLife/wiki)
# Django Forms Reference    
## Contact Form
* [Contact Form Example](https://learndjango.com/tutorials/django-email-contact-form)
* [Debugging Email Issues](https://stackoverflow.com/questions/31987569/django-not-sending-error-emails-how-can-i-debug)
* Enable allow less secure apps in https://myaccount.google.com/security
* It also needs to be set here: https://www.google.com/settings/security/lesssecureapps
* Use https://accounts.google.com/b/0/DisplayUnlockCaptcha to unblock captcha
* Using gmail to send emails: [Here](export EMAIL_HOST_NAME="osullivanccuserjade@gmail.com")

## Hiding a form element
* If we wish to hide a field, for example the plans field in the workout page then we hide it with.
* [Reference](https://stackoverflow.com/questions/6862250/change-a-django-form-field-to-a-hidden-field)<br/>
`def __init__(self, *args, **kwargs):`
        `super().__init__(*args, **kwargs)`
        `self.fields['plans'].widget = forms.HiddenInput()`<br/>

## Debugging a Post Request
`    # Debug Code`<br/>
    `for key in request.POST:`<br/>
        `     print(key)`<br/>
        `     value = request.POST[key]`<br/>
        `     print(value)`<br/>
