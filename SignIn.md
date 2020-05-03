  _Register user._

* **URL**

  /signin

* **Method:**
  
  `POST`

*  **Headers**

   none

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   `firstName=[string]`<br />
   `lastName=[string]`<br />
   `email=[string]`<br />
   `pasword=[string]`

  **Optional:**
  
   none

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
        imageProfile: null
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
      url: "/signin",
      data: {
        firstName: "Ignacio",
        lastName: "Rueda",
        email: "example@email.com",
        password: "password"
      },
      type : "POST",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  The user returned always have `NORMAL` role.
