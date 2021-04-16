# Courses

## Deleting a course

Endpoint: `/courses/:courseId`

A single course can be deleted by sending the `courseId` as a parameter, i.e. `/courses/5`

A sucessful operation returns the entry that was deleted from the database

### Example

```javascript
DELETE "https://www.api-from-scratch.com/courses/5"

//----------response----------

{
  id: 5,
  name: "hh-web-22-1",
  type: "Data Science"
  location: "Remote"
}

```
