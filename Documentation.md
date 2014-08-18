virtual-classrom is a tool for working using GitHub classrooms in group sessions at the university. 
It creates teams such that the students can correct each others exercises.

The program is used through start_group.py which has some standard parameters. These should be altered to
fit the class you are teaching. Then if you just want to start a group and set up some collaboration you simply write

`python start_group.py`

But first you need to register attendance.

##Attendance
In the first group session you should create a list over all students on the form

`- // <full-name> // <username GitHub> // <email>` 

Then you can simply copy it and create a new file with todays date. If the student is present
you just change - to X.

The program expects to find a file "Attendance/YYYY-MM-DD.txt" relative 
to where you invoke the program. If you want to specify another file you can do that by 

`python start_group.py --f your_path_to_file/YYYY-MM-DD.txt`

The program will push the file used to start the group to a repository in the classroom 
called Attendance. This is later used for statistics. You should store the list over students there
as well.

*Note:* This will properly be changed.

##Parameters
To see a list over arguments you can run

`python start_group.py -h`

####Initialize class
To initialize a class without starting any groups you can add --i or --initialize behind.
This will create a team <full name> with admin permission to a repository
<course>-<first name> for each student. The github username provided is then added to this team. 
Information about the new repo and short a intro to git is sent to each student. 

If you do not add the initialize flag and a student is not "initialized" the virtual-classroom will
still create a team and a repository for the student. The only difference is that no groups will
be set up.

####End group
If you want to end a group you can add --e or --end-group

##