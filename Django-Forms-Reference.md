[Main Page](https://github.com/Jadeosull93/FitForLife/wiki)
# Django Forms Reference    


## Hiding a form element
* If we wish to hide a field, for example the plans field in the workout page then we hide it with.
* [Reference](https://stackoverflow.com/questions/6862250/change-a-django-form-field-to-a-hidden-field)<br/>
`def __init__(self, *args, **kwargs):`
        `super().__init__(*args, **kwargs)`
        `self.fields['plans'].widget = forms.HiddenInput()`<br/>
