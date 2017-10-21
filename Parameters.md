The following text describes the various parameters used in the
`default_parameters.txt` file.


#### Maximum students

The `max_students` parameter defines the maximum amount of students
on each peer review group. If the parameter is 3 then 
virtual classroom will create as
many teams as possible with 3 members, and the rest of the teams will
get 2 members.


#### SMTP

The `smtp` parameter defines the smtp server to connect to.
Currently virtual classroom only supports Google and UiO SMTP server.
You will be prompted for login information when you try to send emails
with virtual classroom.


#### Rank

It is possible to spread "good" and "bad" students on each peer review group. The rank is from 1 to 3
where 1 is a top student and 3 is a weak student. You have to manually enter this in the `students_base.txt` file,
or provide it with the [csv file](/Workflow#get-info-about-students).
If rank is set to True then one top student and one weak student is put on each team 
and then the mediocre students fill up the rest of the group as far as this is possible.


#### Extending

You may also add extra parameters you want to be global.
Just add one to `default_parameters.txt` and it will be accessible through parameters.

For example we may add a parameter `send_email:<True, False>` as
```
send_email:True
```

and then access it through
```python
from virtual_classroom.parameters import get_parameters

parameters = get_parameters()
send_email = parameters["send_email"]
```

The variable `send_email` will then contain the text "True" which should evaluate as a boolean
to `True`. Note that if any parameter has the values (case insensitive) `false`, `no` or `nei`
they will evaluate to boolean `False` directly.
