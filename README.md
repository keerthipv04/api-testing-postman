# API Testing – JSONPlaceholder (Postman)

Practice API testing project covering GET, POST, and DELETE requests against the JSONPlaceholder public REST API, with automated assertions written in Postman.

## What this project covers
- Sending GET, POST, and DELETE requests
- Validating status codes (200, 201)
- Validating response body data (e.g. userId, title)
- Validating response time (performance check)
- Writing test scripts using Postman's `pm.test` assertions

## Tools used
- Postman
- JSONPlaceholder (https://jsonplaceholder.typicode.com) – free fake REST API for testing

## How to run
1. Import `jsonplaceholder-api-tests.postman_collection.json` into Postman
2. Open each request (GET / POST / DELETE)
3. Click **Send** to run the request and see test results in the "Test Results" tab

## Requests included
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Fetch single post | GET | /posts/1 | Retrieve a single post and validate its data |
| Create new post | POST | /posts | Create a new post and validate the response |
| Delete a post | DELETE | /posts/1 | Delete a post and validate the response |

## Author
Keerthana – QA Engineer transitioning into automation testing