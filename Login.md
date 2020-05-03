  _Basic login for authenticate users._

* **URL**

  /login

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `email=[string]`<br />
   `pasword=[string]`

* **Data Params**

  none

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `
    ```
    { 
      ok: true,
      token: "1234"  
      user: { 
        fullname: "Ignacio Rueda", 
        email: "example@email.com", 
        role: "NORMAL" 
      }, 
    }
    ```
 
* **Error Response:**

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ ok: false, error : "Email Invalid" }`

* **Sample Call:**

  ```
  $.ajax({
      url: "/login",
      data: {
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

  Send first for get the token to access other services.