 _Remove favorite user on recipe._

* **URL**

  /favorites

* **Method:**
  
  `DELETE`

*  **Headers**

   `token=[string]`

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   `recipe=[string|integer]`

  **Optional:**
  
   none

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `
    ```
    { 
        ok: true, 
        favorite: {
            id: 2,
            recipe: {
                id: 1,
                name: "Fried Chicken"
            },
            user: {
                id: 3,
                firstName: "Ignacio",
                lastName: "Rueda",
            }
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
      error : "Name or id recipe is required" 
    }
    ```

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "Recipe doesn't exists." 
    }
    ```


* **Sample Call:**

  ```
  $.ajax({
      url: "/favorites",
      headers: {
        token: "mytoken"
      },
      data: {
        recipe: "Delicious"
      },
      type : "DELETE",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**
  none