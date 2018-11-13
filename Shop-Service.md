## Shop Service

**prefix :** ``` /shops ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ userID : Long, shopID : Long, shopName : String, shopDescription : String, shopRating : Double, shopReview : String,  created_at : String, updated_at : String }] ```|

**prefix :** ``` /shop ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /{userID}   |
| Input  |    Body : ``` { userID : Long } ```    |
| Output |    ```[{ name : String, surname : String, shopName : String, shopDescription : String, shopRating : Double, shopReview : String,  created_at : String, updated_at : String }] ```    |
