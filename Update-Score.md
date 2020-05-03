 _Update score for recipe._

* **URL**

  /scores

* **Method:**
  
  `PUT`

*  **Headers**

   `token=[string]`

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   `recipe=[string|integer]`<br />
   `stars=[integer]`

  **Optional:**
  
   none

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `
    ```
    { 
        ok: true, 
        score: {
            id: 2,
            stars: 3,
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
      error : "Stars and recipe is required." 
    }
    ```


* **Sample Call:**

  ```
  $.ajax({
      url: "/scores",
      headers: {
        token: "mytoken"
      },
      data: {
        recipe: "Delicious",
        stars: 3
      },
      type : "PUT",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**
  
  none
