  _Update an user._

* **URL**

  /users

* **Method:**
  
  `PUT`

*  **Headers**

   `token=[string]`

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   `firstName=[string]`<br />
   `lastName=[string]`<br />
   `email=[string]`<br />
   `pasword=[string]`

  **Optional:**
  
  `role=[string] values=['NORMAL', 'ADMINISTRATOR', 'SUPERADMINISTRATOR']`<br /> 
  `imageProfile=[string]`<br />

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `
    ```
    { 
      ok: true, 
      user: { 
        firstName: "Ignacio", 
        lastName: "Rueda",
        email: "example@email.com", 
        role: "NORMAL",
        imageProfile: "https://www.imgur.com/img1234"
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "Server error has ocurred. Retry in few moments." 
    }
    ```

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "Email Invalid" 
    }
    ```

* **Sample Call:**

  ```
  $.ajax({
      url: "/users",
      headers: {
        token: "mytoken"
      },
      data: {
        firstName: "Ignacio",
        lastName: "Rueda",
        email: "example@email.com",
        role: "NORMAL",
        password: "password"
      },
      type : "PUT",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  - Can only use the users with administrator or superadministrator role.
  - Update user entirely. 
