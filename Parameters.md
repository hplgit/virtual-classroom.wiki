This document assumes a basic understanding of GitHub, for a short
intro to teams, classrooms and repositories see the [GitHub classroom
info
page](https://github.com/hplgit/virtual-classroom/wiki/GitHub). It is
also recommended to read about the
[workflow](https://github.com/hplgit/virtual-classroom/wiki/Workflow)
first. Some of the following parameters can also be set in
the file `default_parameters.txt` see [set
up](https://github.com/hplgit/virtual-classroom/wiki/Workflow#set-up).

The following text describes the various parameters used in the
`start_group.py` script.

#### Initialize class

To initialize a class without starting any groups you can add the
`--i` or `--initialize` option.  This will create a team `<full name>`
(i.e., the student's entire name) with admin permission to a
repository `<course>-<first name>` for each student. The GitHub
username provided (see [get info about students](https://github.com/hplgit/virtual-classroom/wiki/Workflow#get-info-about-students)) is then added as a member of this team. Information about the new
repository and a short intro to git is sent to each student, based on the
template in the file `message_new_student.rst`. Remember that all admins users of the classroom
will have full access to all teams and repositories in the classroom.

If you do not add the initialize flag and one, or all, of the students are
not "initialized" (e.g. do not have a repository in the classroom)
the virtual-classroom will still create a team and a
repository for the student. The only difference is that no groups (collaboration for assessment of
other students) will be created.


#### End student group

Before you start a new group session you need to end the previous, (e.g. delete
the old teams with access to other students repositories).
If you want to end a group you can add
the option `--e` or `--end-group`.
This will remove all teams on the form `Team-<number>`.
[hpl: And set repos back to private? awb:The repos where never set to public, only added to a team where other students have access]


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


### Email

It you do not want to send emails to the students when you have
created new groups or created repositories for the student then set
`--email False`. This is not recommanded, but sometimes github
provides enough information to new users of a repo
with the notification email.

*Note: Some students may have turned off notifications from GitHub.*


### Rank

It is possible to spread "good" and "bad" students on each group. The rank is from 1 to 3
where 1 is a top student and 3 is a weak student. You have to manually enter this in the `<course>-student_base.txt` or on the [spread sheet on google drive](https://github.com/hplgit/virtual-classroom/wiki/Workflow#get-info-about-students). If rank is set to True then one top student and one weak student is put on each team and then the mediocre students fill up the rest of the group as far this is possible. This is set with the flag `--rank True` or `False`.

#### Filepath to the attendance file

The attendance file for the group may be located another place than in
the `Attendance` folder. To specify the path of the attendance file
you can change the pathname in the `default_parameters.txt` file or
you can use the flag `--students_file path`.

#### Clone all repos

If you would like to clone all repos and browse through the code, simply
add the `--r` option. This operation may take some time.
If you want to store the repos in another file you can use the flag
`--get_repos_filepath path`. The default value is to clone all repos in
`<course>_all_repos` in the folder from where you invoke the progam. The new
path is also relative from where you execute the program.


#### Get all feedbacks

Read about [get all feedbacks](https://github.com/hplgit/virtual-classroom/wiki/Workflow#examine-the-feedback-files).

If you want to store the files some other place can use the flag `--get_feedback_filepath` to give an alternative path.

### Quick help

To see a list over the different options for the `start_group.py`
script you can run

```bash
python start_group.py -h
```