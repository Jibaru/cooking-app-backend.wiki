  _Get users._

* **URL**

  /users

* **Method:**
  
  `GET`

*  **Headers**

   none

*  **URL Params**

   **Required:**

   `token=[string]`

   **Optional:**
  
   `firstName=[string]`<br />
   `lastName=[string]`<br />
   `email=[string]`<br />
   `pasword=[string]`
   `role=[string]`<br /> 
   `limit=[integer]`<br />
   `first=[boolean]`<br />
   `query=[string]`<br />

* **Data Params**
  
   none

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `
    ```
    { 
      ok: true, 
      users: [
        { 
          firstName: "Ignacio", 
          lastName: "Rueda",
          email: "example@email.com", 
          role: "NORMAL",
          imageProfile: "https://www.imgur.com/img1234"
        },
        { 
          firstName: "Jose", 
          lastName: "Lopez",
          email: "example@email.com", 
          role: "NORMAL",
          imageProfile: null
        },
      ]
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
      error : "Invalid query." 
    }
    ```

* **Sample Call:**

  ```
  $.ajax({
      url: "/users?token=mytoken&limit=5",
      type : "GET",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  - The `query` param match with the users fields.