  _Get tags recipe._

* **URL**

  /tags

* **Method:**
  
  `GET`

*  **Headers**

   none

*  **URL Params**

   **Required:**

   `token=[string]`

   **Optional:**
  
   `names=[string]`<br />
   `recipes=[string]`<br />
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
      tags: [
        { 
          id: 1,
          name: "Delicious"
        },
        { 
          id: 3,
          name: "Hamburguers"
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
      url: "/tags?token=mytoken&limit=5&recipes=FriedChicken,Pastel",
      type : "GET",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  - The `query` param match with the users fields.
  - The `names` param will be separated by commas.
  - The `recipes` param will be separated by commas.