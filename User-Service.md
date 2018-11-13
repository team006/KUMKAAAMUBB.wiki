## User Service

**prefix :** ``` /users ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ userID : Long, username : String, password : String, name : String, surname : String, email : String, telno : Long, sellerID : Long, created_at : String, updated_at : String }] ```|

**prefix :** ``` /user ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /login    |
| Input  |    Body : ``` { id : Long, password : String } ```    |
| Output |    ``` Boolean ```    |
