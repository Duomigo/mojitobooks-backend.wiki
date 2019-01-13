#  **Private function**
----
### 1. Return current & update profile

* **URL**

  /profile

* **Method:**

  `GET`, `POST`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{[{username, name, email, profile_image, bio}, ...]}`
  * **Code:** 205<br />
    **Content:** `{'msg': ['Account successfully updated']}`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
  * **Code:** 400 FORM VALIDATION WRONG <br />

* **Sample Call:**

   /profile

* **Notes:**

  Remember to append the access token to the header of the request. When updating user profile, send a form in the request.
