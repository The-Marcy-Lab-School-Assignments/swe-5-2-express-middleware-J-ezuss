# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

---

When Express wraps `node:http` it means it builds on top of it to make creating servers easier
with `node:http` you have to manually check the request method and URL using a lot of if statements
Express lets you create routes like `app.get`(`/api/users` controller) which handles that for you.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

---

Controllers are functions that run when a request matches a route and they send the response back
middleware runs before the controller and can modify the request or response they work together so middleware processes the request and the controller sends the final result.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

---

Both query strings and route parameters pass data through the URL route parameters are part of the path like `/api/users/5` while query strings come after a `?` like `/api/users?role=admin`
Route parameters usually identify a specific item and query strings are often used for filtering

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
Relative paths like `/api/quotes` send requests to the same server that served the page
full URLs like `https://dog.ceo/api/breeds/image/random` request data from another server
we avoid using `http://localhost:8080` because it would break if the app is deployed somewhere else
