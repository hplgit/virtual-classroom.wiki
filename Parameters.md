To see a list over arguments you can run

`python start_group.py -h`

####Initialize class
To initialize a class without starting any groups you can add -i or --initialize behind.
This will create a team \<full name\> with admin permission to a repository
\<course\>-\<first name\> for each student. The GitHub username provided is then added to this team. 
Information about the new repo and short a intro to git is sent to each student. 

If you do not add the initialize flag and one or all of the student is not "initialized" the virtual-classroom will still create a team and a repository for the student. The only difference is that no groups will be created.

####End group
If you want to end a group you can add -e or --end-group. This will remove all teams on the form Team-\<number\>. Before you start a new group session you need to end the previous.

####Maximum students
The default number of students per group is 3. If you want to change this to 5 you simply add -m 5. virtual-classroom will then create as many teams as possible with 5, and the rest of the teams with 4. 

*Note:* For now it's not possible to have groups of 1
*Note:* If the number of max students is lager than the number of students then one team with access to all students is created. But this is not well tested!

####Naming convention
The classroom is assumed to be named \<university\>-\<course\>, the team for each student is called \<full name\>, the repository for each student is called \<course\>-\<first name\> and the teams for collaboration are called Team-\<number\>. All of this is created automatically by virtual-classrom except for the name of the classroom on GitHub.

To specify the university and the course you can add the falgs -u 'UiO' -c 'INF5650'. You can also use --university and --course.