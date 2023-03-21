## Database Schema

![Database Schema](https://github.com/James7z/my-todo-list/blob/main/my-todo-list-wireframe/Database%20Schema.png)


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:user_id`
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

`PUT /api/tasks/:task_id/check`
* Check the task

`PUT /api/tasks/:task_id`
* Update the information of task

`POST /api/tasks/`
* Creates a new task

`GET /api/tasks/:task_id`
* Returns the information for one task

`DELETE /api/tasks/:task_id`
* Deletes a task

### Projects
`GET /api/projects/`
* Returns the information for all projects

`POST /api/projects/`
* Creates a new project

`DELETE /api/projects/:project_id`
* Deletes a project

`PUT /api/tasks/:task_id/project/:project_id`
* Assign a task to a project

### Comments
`GET /api/tasks/:task_id/comments`
* Returns the comments for one task

`POST /api/tasks/:task_id/comments`
* Create a comment for one task

`PUT /api/comments/:comment_id`
* Edits a comment

`DELETE /api/comments/:comment_id`
* Deletes a comment

### Labels
`POST /api/labels`
* Create a label

`PUT /api/labels/:label_id`
* Edits a label

`DELETE /api/comments/:label_id`
* Deletes a label

`PUT /api/tasks/:task_id/label/:label_id`
* Assign a label to a task
