# Django Template Reference
## Splitting a string
`                                {% with plan.details as list %}`<br/>
                                    `{% for i in list.split %}`<br/>
                                        `{{ i }}<br>`<br/>
                                    `{% endfor %}`<br/>
                                `{% endwith %}`<br/><br/>
## Separating a comma separated list

`                                    {% for detail in plan.details_list %}`<br/>
                                        `<i class="far fa-check-circle"></i>`<br/>
                                        `{{ detail }}`<br/>
                                        `<br>`<br/>
                                    `{% endfor %}`<br/><br/>
Add this to models.py
`    def details_list(self):`<br/>
        `return self.details.split(',')`<br/><br/>