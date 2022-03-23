# "/login"

- This page displays the login form
    - GET /login
    - POST /login

# "/signup"

- This page displays the signup form
    - GET /signup
    - POST /signup

# "/"

- This page displays the option to view all recent notes and a scratch pad. This will also be the splash page and unauthorized users will be redirected to /login
    - GET /:username

# "/notes"
-This page displays all notes and has the ability to create, update or delete them
   - GET /note
   - PUT /note
   - DELETE /note
# "/notebooks"
- This page displays all notebooks and has the ability to create, update, and delete them
   - GET /notebook
   - PUT /notenook
   - DELETE /notebook


