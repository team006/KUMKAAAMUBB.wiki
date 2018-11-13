## Shop Service

**prefix :** ``` /shops ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ userID : Long, shopID : Long, shopName : String, shopDescription : String, shopRating : Double, shopReview : String,  created_at : String, updated_at : String }] ```|

**prefix :** ``` /user ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /login    |
| Input  |    Body : ``` { id : Long, password : String } ```    |
| Output |    ```Boolean ```    |
