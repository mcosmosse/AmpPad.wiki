# HTML

* `GET /` `StaticPagesController#root`

# API Endpoints

### **`users`**
* `GET /api/users/:id` -returns the user's stories and collections
* `POST /api/users` -signs up a new user

### **`stories`**
* `GET /api/stories/:id` -returns the story
* `POST /api/stories` -creates a new story
* `PATCH /api/stories/:id` -edits a story
* `DELETE /api/stories/:id` -deletes a story and all its chapters

### **`chapters`**
* `GET /api/chapters/:id` -returns the story's chapter

### **`collections`**


### **`story_collections`**


### **`comments`**


### **`votes`**


### **`session`**
* `POST /api/session` -log in
* `DELETE /api/session` -log out