  _Get recipes._

* **URL**

  /recipes

* **Method:** 
  
  `GET`

*  **Headers**

   none

*  **URL Params**

   **Required:**

   `token=[string]`

   **Optional:**
  
   `name=[string]`<br />
   `favoriteUsers=[string]`<br />
   `ingredients=[string]`<br />
   `tags=[string]`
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
                {
                    "id": 1,
                    "stars": 1,
                    "user": {
                        "id": 1,
                        "firstName": "John",
                        "lastName": "Doe",
                        "email": "email1@gmail.com",
                        "imageProfile": null
                    }
                }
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
        },
        {
            "id": 1,
            "name": "Receta 1",
            "description": "Receta OP1",
            "steps": [
                {
                    "id": 3,
                    "description": "Step 1",
                    "index": 1
                }
            ],
            "scores": [
                {
                    "id": 2,
                    "stars": 1,
                    "user": {
                        "id": 2,
                        "firstName": "Jose",
                        "lastName": "Gomez",
                        "email": "email2@gmail.com",
                        "imageProfile": null
                    }
                }
            ],
            "favoriteUsers": [
                {
                    "id": 2,
                    "firstName": "Jose",
                    "lastName": "Gomez",
                    "email": "email2@gmail.com",
                    "imageProfile": null
                },
                {
                    "id": 3,
                    "firstName": "Lia",
                    "lastName": "Salas",
                    "email": "email3@gmail.com",
                    "imageProfile": null
                }
            ],
            "ingredients": [
                {
                    "id": 1,
                    "name": "Potato",
                    "description": "A root vegetable native to the Americas, a starchy tuber of the plant Solanum tuberosum, and the plant itself, a perennial in the family Solanaceae",
                    "image": "https://qph.fs.quoracdn.net/main-qimg-047eaef5d6351787e3a9f258ede35ed1"
                },
                {
                    "id": 2,
                    "name": "Onion",
                    "description": "Is a vegetable that is the most widely cultivated species of the genus Allium",
                    "image": "https://gillsonions.com/sites/default/files/s3-images/homepage_onionslice_transparent.png"
                }
            ],
            "tags": [
                {
                    "id": 2,
                    "name": "Salad"
                },
                {
                    "id": 3,
                    "name": "Delicious"
                }
            ]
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
      url: "/recipes?token=mytoken&limit=5&tags=Delicious&ingredients=Rice,Potato",
      type : "GET",
      success : function(resp) {
        console.log(resp);
      }
    });
  ```

* **Notes:**

  - The `query` param match with the users fields.
  - The `ingredients` param will be separated by commas.
  - The `tags` param will be separated by commas.
  - The `favoriteUsers` param will be separated by commas and only accept email, firstName and lastName.