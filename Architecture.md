# General
OpenContest is composed of two key components: a user-facing server and a submission execution system.

# Server
The server is composed of generated static HTML files and an API server called to retrieve and submit dynamic data.

## Static Files
The HTML that is served to the browser is generated ahead of time by a Python script. This script generates HTML files needed in the project, including a file for each problem, a file for the leaderboard, a file for each user's submissions and so on. When the server is first launched, this script also generates files that do not change, including the login page, pages for the admin to manage the contest, and others. The script uses a custom HTML generation technique discussed in the page on HTML generation.

## API Server
All dynamic communication to the server is done through AJAX, and these calls go to an API server running on the Node.js runtime.

## Docker Image
The entire server is packaged in a Docker image as specified in `src/main/Dockerfile`. This image packages all the code needed to run the app, and it provisions the following folders in the container environment:
* `/code`: This contains all the code for the static file generation and the API server.
* `/serve`: This contains the static files served to the user.
* `/db`: This is a file-based database composed of the following folders:
    - `/db/contests`: list of contests
    - `/db/problems`: list of problems and associated data, including problem statements and test data
    - `/db/users`: list of users with their ids, names, and passwords
    - `/db/submissions`: list of user submissions to problems and associated data, including code and output generated

# Submission Execution System
Each language supported by OpenContest has a runner, a Docker image designed to compile and run the code against the test data.