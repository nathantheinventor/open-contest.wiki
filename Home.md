Welcome to the OpenContest wiki! OpenContest is an open-source programming contest management system designed to support small to medium programming contests.

# Key Terms
* **Container/Image**: A Docker container is a virtual machine running without the overhead of traditional hypervisor technology. You can find out more about Docker containers from [Docker](https://www.docker.com/resources/what-container).
* **OpenContest Server**: The main server in OpenContest. This includes both the static file server and the API server.
* **Runner**: When a user submits code, OpenContest creates a new Docker container called a runner that compiles and runs the code for the user. The runner is chosen based on the language of the submission.