# Courses

## Get All courses

Endpoint: `/courses`

To get all courses send a simple GET request to `/courses`

### Example

```javascript
GET "https://www.api-from-scratch.com/courses"

//----------response----------

[
  {
  id: 1,
  name: "hh-web-21-1",
  type: "Web Development"
  location: "Remote"
},

//----------more courses

{
  id: 5,
  name: "hh-web-21-5",
  type: "Web Development"
  location: "Hamburg"
},
]

```

## Get a single course

Endpoint: `/courses/:courseId`

A single course can be retrieved by sending the `courseId` as a parameter, i.e. `/courses/5`

### Example

```javascript
GET "https://www.api-from-scratch.com/courses/5"

//----------response----------

{
  id: 5,
  name: "hh-web-21-5",
  type: "Web Development"
  location: "Hamburg"
}

```

# Students

## Get all students in a course

Endpoint: `/courses/:courseId/students`

To get all students in a course send a GET request prividing the `courseId`, i.e. `/courses/5/students`

### Example

```javascript
GET "https://www.api-from-scratch.com/courses/:courseId/students"

//----------response----------

[
  {
  id: 1234,
  firstName: "Nicole",
  lastName: "Garza",
  course: 5
},

//----------more courses

{
  id: 3467,
  firstName: "Bernard",
  lastName: "Wright",
  course: 5
},
]

```

### Get a single student from a specific course

Endpoint: `/courses/:courseId/students/:studentId`

A single student on a specific course can be retrieved by sending the `courseId` and `studentId` as parameters, i.e. `/courses/5/students/1234`

```javascript
GET "https://www.api-from-scratch.com/courses/5"

//----------response----------

{
  id: 1234,
  firstName: "Nicole",
  lastName: "Garza",
  course: 5
}

```

## Get all students

Endpoint: `/students`

If you want to retrieve all our students, a simple GET to `/students` will do so.

```javascript
GET "https://www.api-from-scratch.com/students"

//----------response----------

[
  {
  id: 1234,
  firstName: "Nicole",
  lastName: "Garza",
  course: 5
},

//----------more courses

{
  id: 9671,
  firstName: "Gertrude",
  lastName: "Holt",
  course: 56
},
]
```
