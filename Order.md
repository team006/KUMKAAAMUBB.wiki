## Order

**prefix :** ``` /products ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /   |
| Input  |    -    |
| Output |``` [{ productName : String, productBrand : String, productPrice : Int, productImage : Blob, shopName : String}] ```|

**prefix :** ``` /product ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /   |
| Input  |   Body : ``` { productName : String } ```   |
| Output |``` [{ productName : String, productBrand : String, productPrice : Int, productImage : Blob, shopName : String}] ```|


**prefix :** ``` /order ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /product  |
| Input  |    Body : ``` { productID : Long } ```  |
| Output |``` [{ productName : String, productBrand : String, productSize : String, productColor : String, orderAmount : Int, productPrice : Double, orderAmount : Double }] ```|

**prefix :** ``` /deleteOrder ```

| Label  |  Value  |
|--------|---------|
| Method |  DELETE  |
| Route  |    /   |
| Input  |    Body : ``` { productID : Long } ```    |
| Output |    ``` -  ```    |
