# Courses

## Edit a specific course

Endpoint: `/courses/:courseId`

In order to edit an existing course, a PATCH request can be sent to `/courses/:courseId`. It should have the same structure as a request on [this]() endpoint. Any property not defined or not present in the database, will be ignored.

After a successful operation the API returns the changed entry

### Request structure

| property |  type  | required | notes                    |
| -------- | :----: | :------: | :----------------------- |
| `name`   | string |    ✖     | ignored if not specified |
| `type`   | string |    ✖     | ignored if not specified |

### Example

```javascript
POST "https://www.api-from-scratch.com/courses/5"
content-type: application/json

{
  name: "hh-web-23-3",
  type: "Java"
}

//----------response----------

{
  id: 5,
  name: "hh-web-23-3",
  type: "Java"
  location: "Frankfurt"
}

```

# Students

## Edit a specific student

Endpoint: `/students/:studentId`

In order to edit an existing student, a PATCH request can be sent to `/students/:studentId`. Any property not defined or not present in the database, will be ignored.

After a successful operation the API returns the changed entry

### Request structure

| property    |  type  | required | notes                    |
| ----------- | :----: | :------: | :----------------------- |
| `firstName` | string |    ✖     | ignored if not specified |
| `lastName`  | string |    ✖     | ignored if not specified |
| `course`    | number |    ✖     | ignored if not specified |

### Example

```javascript
POST "https://www.api-from-scratch.com/students/9778"
content-type: application/json

{
  course: 7
}

//----------response----------

{
  id: 9778,
  firstName: "Howard",
  lastName: "Ford",
  course: 7
},

```
