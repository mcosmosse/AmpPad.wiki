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
* `POST /api/chapters` -creates a new chapter within a story
* `PATCH /api/chapters/:id` -edits a chapter
* `DELETE /api/chapters/:id` -deletes a chapter

### **`collections`**
* `GET /api/collections/:id` -returns the collection and its stories
* `POST /api/collections` -creates a new collection
* `PATCH /api/collections/:id` -edit a collection's title and remove stories within it
* `DELETE /api/collections/:id` -deletes the collection

### **`comments`**
* `POST /api/comments` -creates a comment
* `PATCH /api/comments/:id` -edits a comment
* `DELETE /api/comments/:id` -deletes a comment

### **`votes`**
* `POST /api/votes` -vote on a chapter
* `DELETE /api/votes` -unvote a chapter

### **`session`**
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### **`story_collections`**
* `POST /api/story_collections` - adds an entry of a story being added to the collection
* `DELETE /api/story_collections` - removes a story from a collection