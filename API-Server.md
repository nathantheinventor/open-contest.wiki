# Introduction
All dynamic data on OpenContest is sent through AJAX to the API Server. The API server code is located in `src/main/web/`.

# How To Write an API


# List of Existing APIs
URL | Description | Parameters | Authorization
--- | --- | --- | ---
`/login` | Log the user in or reject for bad password | username: string,<br> password: string | Any
`/logout` | Log the user out | none | Any
`/` | Redirect to home page | none | Logged In
`/submissions` | Redirect to the submissions page for the user | none | Logged In
`/getMessages` | Return a list of messages for the user after a given date | timestamp: integer | Logged In
`/sendMessage` | Send a message | message: string,<br> to: string | Logged In
`/submit` | Submit a test run or full submission for a problem | problem: string,<br> language: string, . . . | Logged In
`/getContests` | Get a list of contests | none | Admin
`/getContest` | Get the details of a contest | id: string | Admin
`/deleteContest` | Delete a contest | id: string | Admin
`/editContest` | Create or edit a contest | id: string, <br> name: string, . . . | Admin
`/getProblems` | Get a list of problems | none | Admin
`/getProblem` | Get the details of a problem | id: string | Admin
`/deleteProblem` | Delete a problem | id: string | Admin
`/editProblem` | Create or edit a problem | id: string,<br> title: string, . . . | Admin
`/getUsers` | Get a list of users | none | Admin
`/createUser` | Create a new user | username: string,<br> type: string ("admin" or "participant") | Admin
`/deleteUser` | Delete a user | username: string | Admin