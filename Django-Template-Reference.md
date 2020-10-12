# Django Template Reference
Splitting a string

`                                {% with plan.details as list %}`<br/>
                                    `{% for i in list.split %}`<br/>
                                        `{{ i }}<br>`<br/>
                                    `{% endfor %}`<br/>
                                `{% endwith %}`<br/><br/>