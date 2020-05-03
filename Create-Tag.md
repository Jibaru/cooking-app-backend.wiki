 _Create tag recipe._

* **URL**

  /tags

* **Method:**
  
  `POST`

*  **Headers**

   `token=[string]`

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   `name=[string]`

  **Optional:**
  
   none

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `
    ```
    { 
        ok: true, 
        tag: {
            id: 2,
            name: "Delicious"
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
      error : "Name is required" 
    }
    ```

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "Name already exists" 
    }
    ```


* **Sample Call:**

  ```
  $.ajax({
      url: "/tags",
      headers: {
        token: "mytoken"
      },
      data: {
        name: "Delicious"
      },
      type : "POST",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**
  - The field `name` is unique. Is exists in DB, the request return an error.
