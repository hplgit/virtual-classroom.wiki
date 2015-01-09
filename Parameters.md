
[hpl: One needs a definition of terminology here, e.g., *team* with
pointer to GitHub classroom doc. *attendance file*, *feedback file*
are other terms that are not defined. Maybe the Workflow wiki should
define terms, and the text here is just more technical information.]

#### Default parameters

The file `default_parameters.txt` contains default values for

* university
* course
* max_students
* filepath

This makes it easier to switch between courses and to adapt
virtual-classroom to your needs. University and course are
self-explanatory, see Max students and Filepath to attendance under
for explanation [hpl: What does this mean?].
You can also set the four parameters above through command-line
options using the flags
`--u`, `--c`, `--m`, and `--f`.

#### Initialize class

To initialize a class without starting any groups you can add the
`--i` or `--initialize` option.  This will create a team `<full name>`
(i.e., the student's entire name) with admin permission to a
repository `<course>-<first name>` for each student.  The GitHub
username provided [hpl: Provided where? Will the teachers have access
to this repo?]  is then added to this team.  Information about the new
repo and short a intro to git is sent to each student, based on the
template in the file `message_new_student.rst`.

If you do not add the initialize flag and one or all of the student is
not "initialized" the virtual-classroom will still create a team and a
repository for the student. The only difference is that no groups will
be created. [hpl: This paragraph didn't make sense to me.]

#### End student group

Before you start a new group session you need to end the previous.
[hpl: Need more precise definition of what it means to end a group.]
If you want to end a group you can add
the option `--e` or `--end-group`.
This will remove all teams on the form `Team-<number>`.
[hpl: And set repos back to private?]

#### Maximum students

The default number of students per group is 3. If you want to change
this to 5 you simply add the option `--m 5`.
virtual-classroom will then create as
many teams as possible with 5 members, and the rest of the teams will
get 4 members.

*Note:* For now it is not possible to have groups with only 1 member.

*Note:* If the number of students in a team exceeds the number of students
in the class, one team with access to all repos is created.
(But this is not well tested!)

#### Filepath to attendance

The attendance file for the group may be located another place than in
the `Attendance` folder.  To specify the path of the attendance file
you can change the pathname in the `default_parameters.txt` file or
you can use the flag `--students_file path`.

#### Get all repos

[hpl: What does it mean to "get all the repos"?]
If you would like to get all repos and browse through the code, simply
add the `--r` option. This operation may take some time.
If you want to store the
repos in another file you use the flag `--get_repos_filepath`.
[hpl: Store repos in a file??]

#### Get all feedback

[hpl: The text here is the same as in Workflows so we don't need to
copy it.]

The `--F` flag collects information about the feedback files.
The script will prompt you for the name of the project and
what the feedback files are called.
This will give you a folder
`<course>_all_feedbacks/<project name>` under this it's four interesting files.

1. Folder with all students that passed.
2. Folder with all students that did not get approved.
3. A file with all students what have not gotten any feedback.
4. A file with all students that may have cheated.

If you want to store the files some other place you can use the flag --get_feedback_filepath to give an alternative path.

### Quick help

To see a list over the different options for the `start_group.py`
script you can run

```bash
python start_group.py -h
```

