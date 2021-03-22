- [1. Request/Response convention](#1-requestresponse-convention)
- [2. Enum](#2-enum)
- [3. Data Object](#3-data-object)
- [4. API](#4-api)
- [5. Database](#5-database)
  - [course_info_tab](#course_info_tab)
  - [class_info_tab](#class_info_tab)
  - [teacher_info_tab](#teacher_info_tab)
  - [review_tab](#review_tab)
  - [tuike_log_tab](#tuike_log_tab)

## 1. Request/Response convention

- All request to server should use `POST` method
- Request and response body in **json** format
- Request and response body must be json object
- Response body format:
```json
{
    "result": string,
    "reply": {
        "data": data
    }
}
```
## 2. Enum

## 3. Data Object

## 4. API

## 5. Database

**Note**: PostgreSQL

### course_info_tab
| name            | type        | note           |
| --------------- | ----------- | -------------- |
| id              | serial      | auto increment |
| course_no       | varchar[20] | 课程号         |
| course_name     | varchar[20] | 课名           |
| course_type     | smallint    | 课程类型       |
| school_id       | int         | 开课单位       |
| credit          | smallint    | 学分           |
| review_count    | int         | 测评数         |
| overall_score   | int         |                |
| recommend_score | real        | 平均推荐分     |
| content_score   | real        | 平均课程内容分 |
| exam_score      | real        | 平均考核分     |
| workload_score  | real        | 平均任务量分   |
| create_time     | timestamp   | 创建时间       |

| index_name      | index_data  | reason                |
| --------------- | ----------- | --------------------- |
| course_name_idx | course_name | search by course name |
| course_type_idx | course_type | search by course type |
| school_name_idx | school_name | search by school name |
| course_no_idx   | course_no   | search by course no   |

### class_info_tab
| name            | type        | note           |
| --------------- | ----------- | -------------- |
| id              | serial      | auto increment |
| course_id       | int         |                |
| teacher_id      | int         |                |
| semester        | varchar[20] |                |
| review_count    | int         |                |
| overall_score   | int         |
| recommend_score | real        | 平均推荐分     |
| teaching_score  | real        | 教学分         |
| content_score   | real        | 平均课程内容分 |
| exam_score      | real        | 平均考核分     |
| workload_score  | real        | 平均任务量分   |
| create_time     | timestamp   | 创建时间       |

### teacher_info_tab
| name            | type        | note           |
| --------------- | ----------- | -------------- |
| id              | serial      | auto increment |
| name            | varchar[20] | 老师姓名       |
| school_id       | int         | 工作单位       |
| overall_score   | real        |
| recommend_score | real        | 平均推荐分     |
| teaching_score  | real        | 平均教学分     |
| create_time     | timestamp   |                |

| index_name | index_data | reason              |
| ---------- | ---------- | ------------------- |
| name_idx   | name       | search teacher info |

### review_tab
| name            | type         | note             |
| --------------- | ------------ | ---------------- |
| id              | serial       | auto increment   |
| class_id        | int          |                  |
| title           | varchar[100] | 标题             |
| content         | text         | 内容             |
| overall_score   | real         |
| recommend_score | smallint     | 推荐分 [1-5]     |
| teaching_score  | smallint     | 教学分 [1-5]     |
| content_score   | smallint     | 课程内容分 [1-5] |
| exam_score      | smallint     | 考核分 [1-5]     |
| workload_score  | smallint     | 任务量分 [1-5]   |
| vote_score      | int          | 可靠性           |
| user_score      | smallint     | 用户的成绩       |
| user_ip         | varchar[20]  | 用户ip地址       |
| create_time     | timestamp    | 测评时间         |

| index_name   | index_data | reason             |
| ------------ | ---------- | ------------------ |
| class_id_idx | class_id   | search by class id |

### tuike_log_tab

| name      | type        | note           |
| --------- | ----------- | -------------- |
| id        | serial      | auto increment |
| action    | int         |                |
| object_id | int         |                |
| user_ip   | varchar[20] |                |

| index_name            | index_data           | reason                                |
| --------------------- | -------------------- | ------------------------------------- |
| user_ip_object_id_idx | (user_ip, object_id) | prevent one user do action many times |