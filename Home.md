# Welcome to the api-from-scratch wiki!

![cover image](./cover.png)

This is a documentation of an API, which doesn't exist yet. Yup, we're from the future 👽

_No, seriously:_ This is an exercise intended as a guide to create a ReST API from scratch using Node.js, Express.js, Mongoose.js & of course MongoDB. The goal is to use this wiki as guidelines for various endpoints, try to add as many endpoints as you can, but be aware the goal is to repeat content from this week.

## Limitations & Disclaimer

This wiki is not representative of an actual API documentation, it's first and foremost purpose is to give you guidance when programming your own ReSTful API.

This exercise is designed to make you revisit the concepts of the backend week, if you feel stuck ask your fellow students, consult your notes and the documentations of the frameworks we talked about.

We recommend to explore this wiki and add each endpoint step by step. Plan your approach, use the [GitHub Flow](https://guides.github.com/introduction/flow/).

⚠ IMPORTANT ⚠  
Examples for endpoints such as `/courses` are just to demonstrate what an endpoint would look like. Feel free to choose something similar.

Also, the `id` property will be an ID assigned by our database, `id`s in the example will differ. You could implement another method of retrieving data via the API (i.e. using something else than the `id`).

# CORS

This API uses CORS! That's right, we're sure you'll be excited to hear that we installed the `npm` package `cors`. Just as described [here](https://expressjs.com/en/resources/middleware/cors.html).

Here's proof:

```js
const cors = require("cors");
const app = express();

app.use(cors());
```

# Data Structure

## Course

| property   |   type   | notes |
| ---------- | :------: | :---: |
| `id`       |    id    |       |
| `name`     |  string  |       |
| `type`     |  string  |       |
| `location` | `string` |       |

## Student

| property    |  type  | notes |
| ----------- | :----: | :---: |
| `id`        |   id   |       |
| `firstName` | string |       |
| `lastName`  | string |       |
| `course`    | number |       |

# BONUS

Some extra challenges 👾

- A student can be assigned to more than one course
- Students can also be added via the endpiont `/students`, the course name can be specified to assign a student to a course, if the course name is not specified the backend takes note of that (e.g. a placeholder entry or a separate collection)
