#  **Public functions**
----
### 1. Find all posts or search for a particular post

* **URL**

  /search

* **Method:**

  `GET`, `POST`

* **Success Response:**
  
  * **Code:** 200<br />
    **Content:** `{[{title, description, id, likes, data_posted, picture, author}, ...]}`

* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />

* **Sample Call:**

   /search

* **Notes:**

  Put the search term in json as {'term': ...}

### 2. Find a user by the username

* **URL**

  /users/<username>

* **Method:**

  `GET`

* **Success Response:**
  
  * **Code:** 200<br />
    **Content:** `{[{username, name, email, profile_image, bio}, ...]}`

* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
  * **Code:** 404 {'msg': ['Could not find user']} <br />

* **Sample Call:**

   /users/andycole123

* **Notes:**

  The return error message is as an array

