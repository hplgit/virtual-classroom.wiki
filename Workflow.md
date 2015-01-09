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

### Initialize repositories

Each student in the course must have her/his own repository.
This can be automatically created.
Running

```bash
./scripts/copy-attendance-file.py
```

gives you a file `Attendance/<course>-YYYY-MM-DD.txt`.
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

### Start assessment groups

When students have accomplished their exercises and pushed files
to their repositories, it is time for creating groups to assess
the exercises. To this end, run

```bash
./scripts/copy-attendance-file.py
```

Register the students that are present [hpl: How? What does the
script above do?] and run

```bash
python start_group.py
```

*Note: Running this script will send out an email to each student
based on the template file `message_collaboration.rst first`.
Examine this template first such that it has the right information.*

After the students are done with the assessments (e.g., by pushing
files with feedback back to the repository),
you can set repositories back to the private state again by
running

```bash
python start_group.py --e True
```

### Examine the feedback files

If student groups write their feedback in files, you can examine
these files to assess the quality of the feedback by running

```bash
python start_group.py --F True
```

This scripts prompts you for the name of the project and what the feedback
files are called (make sure you demand the students to follow some
naming convention for the feedback files).
The script gives give you a folder
`<course>_all_feedbacks/<project name>`
with the following contents:

1. folder with all students that passed (got their work approved)
2. folder with all students that failed
3. a file with all students what have not received any feedback
4. a file with all students that may have cheated

[hpl: What are in the folders with passed or failed?]
[hpl: What does 4 mean?]
