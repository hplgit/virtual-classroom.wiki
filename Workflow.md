Below is a suggested workflow for using virtual-classroom. This assumes a basic understanding of GitHub. For a short intro to teams, classrooms and repositories see the [GitHub](https://github.com/hplgit/virtual-classroom/wiki/GitHub) document.

### Configuration

To make it easy to change between different courses and store your preferred settings, there is a configuration file `default_parameters.txt` for each course. In this file you can set the following parameters.

- university:\<university\>
- course:\<course\>
- max_students:\<(int) max number of student in each group\>
- smtp:\<google, uio\>
- rank:\<True, False\>

The \<university\> and \<course\> name are related to the name of your classroom, see the [Naming convensions](https://github.com/hplgit/virtual-classroom/wiki/Naming-convention) wiki
for more information. For more information about each parameter see the [Parameters](https://github.com/hplgit/virtual-classroom/wiki/Parameters) wiki.


### Get info about students

The first step is to get a list of students with their emails, university usernames and Github usernames.
University usernames can also be replaced by any unique identifier containing
no special characters. You can provide the data as you like, but for an effective workflow the following is suggested.
If you create a Google form where the students can fill out their name, university username, Github username and email,
in that order, then you can easily download the responses and convert them to the students file format for virtual classroom.

Simply save the responses to Google Drive and export as a csv file. Then running an interactive python interpreter you can do
```
>>> from virtual_classroom.utils import create_students_file_from_csv
>>> create_students_file_from_csv(csv_filename="exportedCsvFile.csv")
```
The students file will be saved to `students_base.txt` in your current directory. If you do not want this default filename you
may supply the `output_filename` argument to the `create_students_file_from_csv` function.

The expected format of the attendance file is a tabular format with
`//` as delimiter between columns:

```
Attendance (X / anything else) // Name // GitHub username // email // rank (optional)
```

### Register presence

Given the list of students, you can tick off who is
present in the classroom and ready for participating in a mutual
assessment session. First, copy the student base file.

Open this file and change the dash "-" at the beginning of a line to an "X" if the person is present.
If you are starting a mandatory assignment or it does not matter who
is present, simply set X on all the students (a regex might be smart to do this fast). Then store the file, and you are ready to start the assessment session.


### Create student repositories

Each student in the course must have her/his own private repository.
This can be automatically created by

```
>>> from virtual_classroom.classroom import Classroom
>>> classroom = Classroom("students_base.txt")
```

Replace `students_base.txt` with the name of your students file. This will create a private repository for every
student marked as present (with an "X" in the students file). If you wish to do this or anything else for every student
in the students file regardless of them being present, then do

```
>>> from virtual_classroom.classroom import Classroom
>>> classroom = Classroom("students_base.txt", ignore_present=True)
```

This script will only create repositories for those who do not
already have one.

From now on, whenever you need to do anything with the classroom students in the classroom, simply
copy the students file and mark the students you want. Then initialize with

```
>>> from virtual_classroom.classroom import Classroom
>>> classroom = Classroom("current_students.txt")
```

For the rest of this page it is assumed that you have assigned `classroom` in one of the ways above.


### Sending out emails

You can send emails to all present students by running

```
>>> classroom.email_students("new_student_template.rst", subject="Welcome to the course")
```

Replace `new_student_template.rst` with whichever email template you want. 
Virtual classroom uses the template rendering engine [jinja2](http://jinja.pocoo.org/docs/2.9/).

The parameters available by default to the template is the classroom and student. 
Take a look at `examples/old_flow/message_new_student.rst` and `examples/old_flow/message_collaboration.rst` for two
examples. To preview the email formatting run

```
>>> classroom.preview_email("template.rst")
```

Using the `webbrowser` package a browser window will open with a preview of how the email will render for one student.


### Start assessment groups

When students have accomplished their exercises and pushed files
to their repositories, it is time for creating groups to assess
the students' work. To this end, run

```
>>> classroom.start_peer_review()
```

If you wish to send an email to the groups, then use

```
>>> classroom.email_review_groups("new_group.rst", subject="You have been assigned a group.")
```

*Note: The `start_peer_review` and `email_review_groups` calls must be run in the same session,
because the group information is not persistent and will be lost after the session.* 

After the students are done with the assessments (e.g., by pushing
files with feedback back to the repository or having given appropriate
oral feedback),
the teacher can set repositories back to the private state again by
running

```
>>> classroom.end_peer_review()
```
