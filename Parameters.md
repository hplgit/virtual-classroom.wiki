To see a list over arguments you can run

`python start_group.py -h`

####Default parameters
In the file default_parameters.txt it is stored the default values for

* university
* course
* max_students
* filepath

This makes it easier to switch between courses and to adapt it to your needs. University and course are 
self-explanatory, see Max students and Filepath to attendance under for explanation. You can also
change these by adding the flag --u, --c, --m or --f.

####Initialize class
To initialize a class without starting any groups you can add --i or --initialize behind.
This will create a team \<full name\> with admin permission to a repository
\<course\>-\<first name\> for each student. The GitHub username provided is then added to this team. 
Information about the new repo and short a intro to git is sent to each student. 

If you do not add the initialize flag and one or all of the student is not "initialized" the virtual-classroom will still create a team and a repository for the student. The only difference is that no groups will be created.

####End group
If you want to end a group you can add --e or --end-group. This will remove all teams on the form Team-\<number\>. Before you start a new group session you need to end the previous.

####Maximum students
The default number of students per group is 3. If you want to change this to 5 you simply add --m 5. virtual-classroom will then create as many teams as possible with 5, and the rest of the teams with 4. 

*Note:* For now it's not possible to have groups of 1.
*Note:* If the number of max students is lager than the number of students then one team with access to all students is created. But this is not well tested!

####Filepath to attendance
The attendance file for the group may be located another place than Attendance. To give this path you can do that by change it in default_parameters.txt or by the flag --students_file.

####Get all repos
If you would like to get all repos and browse through the code, simply add --r as a flag. This could take some time. If you want to store the repos in another file you use the flag --get_repos_filepath.

####Get all feedback
Obtain the feedback by adding the flagg --F. During this program you will be asked to give the name of the project and what the feedbackfiles are called. This will give you a folder \<course\>_all_feedbacks/\<project name\>/ under this it's four interesting files.

1. Folder with all students that passed.
2. Folder with all students that did not get approved.
3. A file with all students what have not gotten any feedback.
4. A file with all students that may have cheated.

If you want to store the files some other place you can use the flag --get_feedback_filepath to give an alternative path.