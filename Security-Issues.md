OpenContest has a number of inherent security issues designed to make small contest management much easier. However, these issues make OpenContest unsuitable for larger contests.
* *HTTP Server*: The server does not use SSL.
* *Plain-Text Password Storage*: Passwords are stored in plain text in the database and are displayed in plain text to admins.
* *Session Management*: OpenContest uses a very simplistic mechanism for session management: a cookie with the user's id. If a user found another user's id, he could log in as the other user.