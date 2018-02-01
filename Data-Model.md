Logs are aggregated and models are created in the context of each Moodle course and each assignment. 
Information about assignment and course context are extracted from the xAPI statements stored in the LRS component.

| Type | Description | Doc |
| ------------- |:-------------:| -----:|
| User Model      | A record is maintained for each combination of a user and a course / assignment. E.g. number of logins, number of resources used, ... | [User Statistics](#user_tatistics)|
| Group Model     | A record is maintained for each learning group in each course / assignment. E.g. number of active days, amount of content produced, ...     |   [Group Statistics](#group_statistics) |
| Advanced Models | Special data models such as group activity sequences. Each model types requires an own data format description      |   [Advanced Models](#advanced_models) |

***

## User Model
<a name="user_statistics"></a>
The user model contains aggregated log information about each user in a course. These information can, for example, be made available to other apps for activity overview and monitoring of the activity of learners in a certain course.

**Example document**
`
{
   _mandatory_
   uid: 'the identifier of a user'
   course: 'the identifier of a course'
   updated_at: 'date of the last update'
   active_days: 'number of days with at least one course activity'
   resources_viewed: [{'resource 1':'#views'}, {'resource 2':'#views'}, ..., ... }]
   literature_viewed: [{'lit_resource 1':'#views'}, {'lit_resource 2':'#views'}, ..., ... }]
   forum_posts: [{'forum 1': #posts}, {'forum 2': #posts}, ...}]
   ...
   _experimental:_
   _estimated time spend with the course_
   _lines of code changed (only if the course is integrated with a source code repository)_
   _number of file changed ''_
`


## Group Statistics
<a name="group_statistics"></a>
...

## Advanced Models
<a name="advanced_models"></a>
...