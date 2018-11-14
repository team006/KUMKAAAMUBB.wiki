## Order

**prefix :** ``` /products ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /   |
| Input  |    -    |
| Output |``` [{ productName : String, productBrand : String, productPrice : Int, productImage : Blob}] ```|

**prefix :** ``` /product ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /   |
| Input  |   Body : ``` { productName : String } ```   |
| Output |``` [{ productName : String, productBrand : String, productPrice : Int, productImage : Blob }] ```|


**prefix :** ``` /order ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /  |
| Input  |    Body : ``` { productName : String } ```  |
| Output |``` [{ userID : Long, shopID : Long, shopName : String, shopDescription : String, shopRating : Double, shopReview : String,  created_at : String, updated_at : String }] ```|

**prefix :** ``` /shop ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /{userID}   |
| Input  |    Body : ``` { userID : Long } ```    |
| Output |    ```[{ name : String, surname : String, shopName : String, shopDescription : String, shopRating : Double, shopReview : String,  created_at : String, updated_at : String }] ```    |
