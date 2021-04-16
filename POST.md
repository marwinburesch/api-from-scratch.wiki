# Courses

## Post a single course

Endpoint: `/courses`

Courses can be added one by one. Just send a POST request holding the approriate data in stringified `JSON` to the endpoint `/courses`. The sent data should have the following properties:

A sucessful operation returns the entry that was added to the database

### Request structure

| property   |   type   | required | notes                                    |
| ---------- | :------: | :------: | :--------------------------------------- |
| `name`     |  string  |    ✔     |                                          |
| `type`     |  string  |    ✔     |                                          |
| `location` | `string` |    ✖     | if not specified will be set to `Remote` |

### Example

```javascript
POST "https://www.api-from-scratch.com/courses"
content-type: application/json

{
  name: "hh-web-22-1",
  type: "Web Development"
}

//----------response----------

{
  id: 5,
  name: "hh-web-22-1",
  type: "Web Development"
  location: "Remote"
}

```

# Students

## Add a single student to a specific course

Endpoint: `/courses/:courseId/students`

In order to add a student send a POST request to the endpoint including a `courseId`. The sent data should have the following properties:

A sucessful operation returns the entry that was added to the database

### Request structure

| property    |  type  | required | notes |
| ----------- | :----: | :------: | :---- |
| `firstName` | string |    ✔     |       |
| `lastName`  | string |    ✔     |       |

### Example

```javascript
POST "https://www.api-from-scratch.com/courses/5/students"
content-type: application/json

{
  firstName: "Howard",
  lastName: "Ford"
}

//----------response----------

{
  id: 9778,
  firstName: "Howard",
  lastName: "Ford",
  course: 5
},

```
