# General
OpenContest is composed of two key components: a user-facing server and a submission execution system.

# Server
The server is composed of generated static HTML files and an API server that serves up dynamic data.

## Static Files
The HTML that is served to the browser is generated ahead of time by a Python script. This script generates all the HTML files needed in the project, including a file for each problem, a file for the leaderboard, a file for each user's submissions and other files as needed. When the server is first launched, this script also generates files that do not change for the duration of the contest, including the login page, pages for the admin to manage the contest, and others. The script uses a custom HTML generation technique discussed under [HTML generation](https://github.com/nathantheinventor/open-contest/wiki/HTML-Generation).

## API Server
All dynamic data is loaded through AJAX calls to the API server. Written in Python, the API Server defines a handler function for each endpoint.

## Docker Image
The entire server is packaged in a Docker image as specified in `src/main/Dockerfile`. This image packages all the code needed to run the app, and it provisions the following folders inside the container:
* `/code`: This contains all the code for the static file generation and the API server.
* `/code/serve`: This contains the static files served to the user.
* `/db`: This is a file-based database composed of the following folders:
    - `/db/contests`: list of contests
    - `/db/problems`: list of problems and associated data, including problem statements and test data
    - `/db/submissions`: list of user submissions to problems and associated data, including code and output generated

# Submission Execution System
Each language supported by OpenContest has a *runner*, a Docker image designed to compile and run the code against the test data.