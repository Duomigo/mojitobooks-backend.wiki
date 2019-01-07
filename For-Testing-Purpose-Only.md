#  **Testing function**
----
### 1. Get infomation about all users in the system

* **URL**

  /testuser

* **Method:**

  `GET`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{[{username, name, email, profile_image, bio}, ...]}`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />

* **Sample Call:**

   /testuser

* **Notes:**

  In the real application, please remove and do not use this route (function)