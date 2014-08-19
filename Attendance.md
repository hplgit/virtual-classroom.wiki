##Attendance
In the first group session you should create a list over all students on the form

`- // <full-name> // <username GitHub> // <email>` 

Then you can simply copy it and create a new file with todays date. If the student is present
you just change - to X.

The program expects to find a file "Attendance/YYYY-MM-DD.txt" relative 
to where you invoke the program. If you want to specify another file you can do that by 

`python start_group.py -f your_path_to_file/YYYY-MM-DD.txt`

The program will push the file used to start the group to a repository in the classroom 
called Attendance. This is later used for statistics. You should store the list over students there
as well.

*Note:* This will properly be changed.