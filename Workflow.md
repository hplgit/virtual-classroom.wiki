Below is a suggested workflow for using virtual-classroom.

### Set up 

To make it easy to change between courses and store your prefered settings you only need to alter the `default_parameters.txt` file. You can set:

- university:\<university\>
- course:\<course\>
- max_students:\<(int) max number of student in each group\>
- filepath:\<filepath to where the list of students are located, for example Attendance/INF5620-%s-%s-%s.txt will be Attendance/INF5620-YYYY-MM-DD.txt\>
- smtp:\<google, uio\>
- rank:\<True, False\>
- mail:\<True, False\>

The \<university\> and \<course\> name are related to the name of your repo, see [naming convensions](https://github.com/hplgit/virtual-classroom/wiki/Naming-convention) 
for more information. For more information about each parameter see [parameters](https://github.com/hplgit/virtual-classroom/wiki/Parameters).


### Get info about students

First step is to get a list of the students with their emails and github usernames. You can provide this as you like, but for an effective workflow the following is suggested.
If you use [this google form](https://docs.google.com/forms/d/1fbPXMzw9-HKkqS_0IkGPkONsSg0C0wqtTiRSbP_mpGI/viewform) (important that the order of the questions stays the same!)
and rename the spread sheet where responses are stored, on google drive, to be called the same as your `course` name in the file `default_parameters.txt`. Then you can just run

```bash
./scripts/get-info-google-spreadsheet.py
```

to get all the information about students in the correct format in the folder `Attendance`.
Now you only need to maintain the response spread sheet on google disk and you can update the
list of students by rerunning the command.

The expected format of the attendance file is

present (X / anything else) // Name // email // GitHub username // rank (optional)

### Register pressens


### Initialize repositories

Each student in the course must have her/his own repository.
This can be automatically created.
Running

```bash
./scripts/copy-attendance-file.py
```

gives you a file `Attendance/<course>-YYYY-MM-DD.txt` (or `filepath` from `default_parameters.txt`).
Open this file and check that all students in the course are featured in the file. Then run

```bash
python start_group.py --i True
```

This script will only create repositories for those how do not
already have it.

*Note: Running this script will send out an email to each student,
based on the template in the file `message_new_student.rst`. Make
sure this template contains the messages you want to send out. No 
email will be sendt if email is set to false*


### Start assessment groups

When students have accomplished their exercises and pushed files
to their repositories, it is time for creating groups to assess
the work. To this end, run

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
