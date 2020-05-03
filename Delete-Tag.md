  _Delete tag recipe._

* **URL**

  /tags

* **Method:**
  
  `DELETE`

*  **Headers**

   `token=[string]`e

*  **URL Params**

   none

* **Data Params**
  
   **Required:**

   `name=[string]` 

   OR

   `id=[integer]`

   **Optional:**

   none

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `
    ```
    { 
      ok: true, 
      tag: {
        id: 1,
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
      error : "Invalid name or id." 
    }
    ```

* **Sample Call:**

  ```
  $.ajax({
      url: "/tags",
      type : "DELETE",
      data: {
        id: 4
      },
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  - This method delete permanently the resource.