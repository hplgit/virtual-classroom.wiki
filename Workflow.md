Below is a suggested workflow for using virtual-classroom. This assumes a basic understanding of GitHub. For a short intro to teams, classrooms and repositories see the [GitHub](https://github.com/hplgit/virtual-classroom/wiki/GitHub) document.

### Configuration

To make it easy to change between different courses and store your prefered settings, there is a configuration file `default_parameters.txt` for each course. In this file you can set the following parameters.

- university:\<university\>
- course:\<course\>
- max_students:\<(int) max number of student in each group\>
- filepath:\<filepath to where the list of students are located, for example Attendance/INF5620-%s-%s-%s.txt will be Attendance/INF5620-YYYY-MM-DD.txt\>
- smtp:\<google, uio\>
- rank:\<True, False\>
- mail:\<True, False\>

The \<university\> and \<course\> name are related to the name of your classroom, see the [Naming convensions](https://github.com/hplgit/virtual-classroom/wiki/Naming-convention) wiki
for more information. For more information about each parameter see the [Parameters](https://github.com/hplgit/virtual-classroom/wiki/Parameters) wiki.


### Get info about students

The first step is to get a list of the students with their emails and
GitHub usernames. You can provide this as you like, but for an
effective workflow the following is suggested.  If you use [this
google
form](https://docs.google.com/forms/d/1fbPXMzw9-HKkqS_0IkGPkONsSg0C0wqtTiRSbP_mpGI/viewform)
(important that the order of the questions stays the same!)  and
rename the spread sheet file where responses are stored (on Google
Drive) to be called the same as your `course` name in the file
`default_parameters.txt`, then you can just run

```bash
./scripts/get-info-google-spreadsheet.py
```

to get all the information about students in the correct format in the
file `Attendance/<course>-student_base.txt`. This file is now refered
to as the student base.  Hereafter, you only need to maintain the response
spread sheet on the Google Drive disk and you can update the list of students by
rerunning the command.

The expected format of the attendance file is a tabular format with
`//` as delimiter between columns:

```
present (X / anything else) // Name // GitHub username // email // rank (optional)
```

### Register presence

Given the list of students, you can tick off who is
present in the classroom and ready for participating in a mutual
assessment session. First, copy the student base file by running

```bash
./scripts/copy-attendance-file.py
```
This command gives you a new file whose name is specified by `filepath` in `default_parameters.txt`. Open this file and change the
dash "-" at the beginning of a line to an "X" if the person is present.
If you are starting a mandatory assignment or it does not matter who
is present, simply set X on all the students (a regex might be smart to do this fast). Then store the file, and you are ready to start the assessment session.


### Create student repositories

Each student in the course must have her/his own private repository.
This can be automatically created by

```bash
python start_group.py --i True
```

This script will only create repositories for those how do not
already have one.

*Note: Running this script will send out an email to each student,
based on the template in the file `message_new_student.rst`. Make
sure this template contains the messages you want to send out. No
email will be sendt if email is set to false* (`--email False` option).


### Start assessment groups

When students have accomplished their exercises and pushed files
to their repositories, it is time for creating groups to assess
the students' work. To this end, run

```bash
python start_group.py
```
(This script also creates the student repos that are not initialized, but then their repositories
will be empty for the assessment.)

*Note: Running this script will send out an email to each student
based on the template file `message_collaboration.rst`.
Examine this template first such that it has the right information.*

After the students are done with the assessments (e.g., by pushing
files with feedback back to the repository or having given appropriate
oral feedback),
the teacher can set repositories back to the private state again by
running

```bash
python start_group.py --e True
```

### Examine the feedback files

If student groups write their feedback in files, you can examine
these files to check the quality of the feedback by running

```bash
python start_group.py --F True
```

This script prompts you for the name of the project and what the feedback
files are called (make sure you demand the students to follow some
naming convention for the feedback files).
The script gives give you a folder
`<course>_all_feedbacks/<project name>`
with the following contents:

1. folder with all students that passed (got their work approved)
2. folder with all students that failed
3. a file with all students that have not received any feedback

In folder 1 and 2 all the feedback files are stored as
`<full_name_of_the_student>.txt`. The third folder contains a list of
the repos that did not contain a feedback file. This could be due to
students not following the naming convention or students actually not
giving a feedback.