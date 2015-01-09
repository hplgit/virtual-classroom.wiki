## Workflow

Below is a suggested workflow for using virtual-classroom.

### Get info about students

First step is to get a list of the students with
their emails and github usernames.
If you use [this google form](https://docs.google.com/forms/d/1fbPXMzw9-HKkqS_0IkGPkONsSg0C0wqtTiRSbP_mpGI/viewform) (important that the order of the questions stays the same!)
and rename the resulting spreadsheet with responses
to be called the same as your `course` name in the file
`default_parameters.txt`, you can just run

```bash
./scripts/get-info-google-spreadsheet.py
```

to get all the information about students
in the correct format in the folder `Attendance`. Now you only
need to maintain the database on Google drive.
[hpl: What does this mean? What files on Google drive?]

### Initialize

Each student in the course must have her/his own repository.
This can be automatically created.
Running

```bash
./scripts/copy-attendance-file.py
```

gives you a file `Attendance/\<course\>-YYYY-MM-DD.txt`.
Open this file and check
that all students in the course are featured
in the file. Then run

```bash
python start_group.py --i True
```

This script will only create repositories for those how do not
already have it.

*Note: Running this script will send out an email to each student,
based on the template in the file `message_new_student.rst`. Make
sure this template contains the messages you want to send out.*

### Start a group

When students have accomplished their exercises and pushed files
to their repositories, it is time for creating groups to assess
the exercises. To this end, run

```bash
./scripts/copy-attendance-file.py
```

Register the students that are present and run

`python start_group.py`

*Note: Running this script will send out an email to each student, you should have a
look at message_collaboration.rst first.*

After the students have pushed some feedback or are done you can revoke the access by
running

`python start_group.py --e True`

###Getting the feedback
The groups session is over and you want to read through the feedbacks:

`python start_group.py --F True`

During this program you will be asked to give the name of the project and what the feedbackfiles are called. This will give you a folder \<course\>_all_feedbacks/\<project name\>/ under this it's four interesting files.

1. Folder with all students that passed.
2. Folder with all students that did not get approved.
3. A file with all students what have not gotten any feedback.
4. A file with all students that may have cheated.