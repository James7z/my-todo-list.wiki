## Database Schema

![Database Schema](https://github.com/James7z/my-todo-list/blob/main/my-todo-list-wireframe/Database%20Schema.png)


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Tasks
`GET /api/tasks/`
* Returns the information for all tasks

`PUT /api/tasks/:id/check`
* Check the task

`PUT /api/tasks/:id`
* Update the information of task



`POST /api/tasks/`
* Creates a new task

`GET /api/tasks/:id`
* Returns the information for one task

`DELETE /api/tasks/:id`
* Deletes a task

### Comments
`PUT /api/comments/:id`
* Edits a comment

`DELETE /api/comments/:id`
* Deletes a comment
