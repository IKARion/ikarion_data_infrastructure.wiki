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
```json
{
    "uid": "user_id",
    "groupid": "group_id",
    "course": "course_id",
    "updated_at": "last_update_timestamp",
    "active_days": [1, 2],
    "artifacts": {
        "videos": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }]
        },
        "literature": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }]
        },
        "forum_posts": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10,
                "forum": "forum_id"
            }],
            "created": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        },
        "quizzes": {
            "taken": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        },
        "wiki_articles": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }],
            "updated": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        }
    }
}
```

All activity concerning the artifacts are stored under the artifact key.
Distinct artifact types each have their own key (Ex.: videos, quizzes). Keys for the actions performed by users in regards
to the artifacts are present if they are possible for the specific artefact type. The structure of the
example is one possible scenario for the given information. It will be updated with more fields as appropriate.

## Group Statistics
<a name="group_statistics"></a>
The group model contains aggregated log information about each group of users in a course. These information can, for example, be made available to other apps for activity overview and monitoring of the activity of groups of learners in a certain course.
```json
{
    "groupid": "group_id",
    "course": "course_id",
    "group_members": ["user_id1", "user_id2", "..."],
    "updated_at": "last_update_timestamp",
    "concepts_used":"list of used concepts",
    "concept_coverage":"proportion covered to overall concepts",
    "text_length":"length of produced text",
    "answer_latency_forum":123,
    "artifacts": {
        "videos": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }]
        },
        "literature": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }]
        },
        "forum_posts": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10,
                "forum": "forum_id"
            }],
            "created": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        },
        "quizzes": {
            "taken": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        },
        "wiki_articles": {
            "viewed": [{
                "id": "xapi_id",
                "name": "opt_name",
                "#views": 10
            }],
            "updated": [{
                "id": "xapi_id",
                "name": "opt_name"
            }]
        }
    }
}
```

## Advanced Models
<a name="advanced_models"></a>
The advanced models contain the results of the analysis performed periodically by the analytics component. One example is a group sequence, which contains basic group information such as group and course ID and all activities that the group performed during one group task. The activities can be pre-processed to contain classification information for each activity:
```json
{
  "group_id": "group identifier",
  "group_members": "all members of the group",
  "course_id": "course identifier",
  "context_id": "reference to context object",
  "updated_at": "timestamp for latest update (unix time)",
  "cluster": "cluster affiliation",
  "action_sequence": [{
      "user": "user identifier",
      "type": "place of activity (e.g. forum / etherpad/ ...)",
      "start": "timestamp for start of activity",
      "end": "timestamp for end of activity",
      "period": "day of activity counted from start of task",
      "duration": "duration of activity",
      "produced_content": "produced text",
      "content_measure": "i.e. bytes, #characters, #words, ...",
      "content": "text content for activity",
      "class": "corresponding activity classification"
    }]
} 
```
"action_sequence" is a list that contains all activities by the group members. 