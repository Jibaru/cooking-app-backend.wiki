 _Create recipe._

* **URL**

  /recipes

* **Method:**
  
  `PATCH`

*  **Headers**

   `token=[string]`

*  **URL Params**

   none

* **Data Params**

  **Required:**
   
   none

  **Optional:**

   `name=[string]`<br />
   `description=[string]`<br />
   `ingredients=[array(name=[string])]`<br />
   `steps=[array(description=[string], index=[integer])]`<br />
   `tags=[array(name=[string])]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `
    ```
    { 
      ok: true, 
      recipe: {
       "id": 2,
       "name": "Receta 2",
       "description": "Receta OP2",
       "steps": [
         {
          "id": 1,
          "description": "Step 1",
          "index": 1
         },
         {
          "id": 2,
          "description": "Step 2",
          "index": 2
         }
       ],
       "scores": [
      ],
       "favoriteUsers": [
      ],
       "ingredients": [
        {
          "id": 3,
          "name": "Rice",
          "description": "As a cereal grain, it is the most widely consumed staple food for a large part of the world's human population",
          "image": null
        }
       ],
        "tags": [
       ]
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
      error : "Name | description | ingredients | steps are required" 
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

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "One or more step have a same unique field index with other step in this recipe" 
    }
    ```

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 
    ```
    { 
      ok: false,
      error : "One or more ingredient not exists" 
    }
    ```

* **Sample Call:**

  ```
  $.ajax({
      url: "/recipes",
      headers: {
        token: "mytoken"
      },
      data: {
        name: "Rice with Potato",
        description: "Cool recipe",
        steps: [
          {
            description: "First Step: ...",
            index: 1
          },
          {
            description: "Second Step: ...",
            index: 2 
          },
        ],
        ingredients: [
          "Potato", "Salt", "Onion", "Rice"
        ]
      },
      type : "PATCH",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**
  - The field `name` of the recipe is unique. Is exists in DB, the request return an error.
  - The field `steps` have a `index` different to id. This help to order the steps, so it is unique by steps in the recipe.
  - The field `ingredients` have a unique and created ingredients in DB.
